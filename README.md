<div align="center">

```
 _____ _         _   _      _     _   _____ _____ 
/  ___| |       | \ | |    | |   / \ |_   _/  __ \
\ `--.| | ___   |  \| | ___| |_ / _ \  | | | /  \/
 `--. \ |/ / | | | . ` |/ _ \ __/ ___ \ | | | |    
/\__/ /   <| |_| | |\  |  __/ |_/ /   \| |_| \__/\
\____/|_|\_\\__, \_| \_/\___|\__\_/   \_/\_/ \____/
             __/ |                                  
            |___/   Air Traffic Control Simulator   
```

**A full-stack DSA project — every core data structure built from scratch, wired into a live radar GUI**

[![C++](https://img.shields.io/badge/C++-11-blue?logo=cplusplus)](https://isocpp.org/)
[![Qt](https://img.shields.io/badge/Qt-6-green?logo=qt)](https://www.qt.io/)
[![Build](https://img.shields.io/badge/build-qmake-orange)]()
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)]()
[![License](https://img.shields.io/badge/license-Academic-purple)]()

</div>

---

## What Is This?

SkyNet ATC is a real-time air traffic control simulator where every core system — aircraft lookup, landing prioritization, route-finding, collision detection, and flight history — is driven by data structures written entirely from scratch. No `std::unordered_map`. No `std::priority_queue`. No `std::map`. Every bucket, every node rotation, every heap swap is hand-rolled C++.

The simulation runs on a **25×25 radar grid** rendered via a custom Qt `QWidget`. Aircraft follow Dijkstra-computed shortest paths between airports, step by step, while a min-heap keeps the landing queue sorted by urgency. Declare an emergency mid-flight and watch the aircraft jump to the front of the queue in real time. The entire system state can be saved to disk and reloaded.

This project was built for a Data Structures and Algorithms course, with the goal of understanding *why* these structures work — not just how to call them.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Data Structures — Deep Dive](#data-structures--deep-dive)
  - [Hash Table (Aircraft Registry)](#1-hash-table--aircraft-registry)
  - [Min-Heap (Landing Priority Queue)](#2-min-heap--landing-priority-queue)
  - [AVL Tree (Flight Log)](#3-avl-tree--flight-log)
  - [Graph + Dijkstra (Airspace & Routing)](#4-graph--dijkstras-algorithm)
- [Radar & GUI](#radar--gui)
- [Feature Walkthrough](#feature-walkthrough)
- [Project Structure](#project-structure)
- [How to Build & Run](#how-to-build--run)
- [Complexity Reference](#complexity-reference)
- [Known Design Decisions](#known-design-decisions)
- [Collaborators](#collaborators)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        MainWindow (Qt GUI)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ RadarWidget  │  │ QTableWidget │  │   QTextEdit (Log)      │ │
│  │ paintEvent() │  │ Landing Queue│  │   System Messages      │ │
│  │ 25×25 Grid   │  │ Active Planes│  │                        │ │
│  └──────┬───────┘  └──────┬───────┘  └────────────────────────┘ │
│         │                 │                                       │
│  ┌──────▼─────────────────▼──────────────────────────────────┐  │
│  │                   Core Simulation Layer                    │  │
│  │                                                            │  │
│  │  ┌──────────────┐   ┌──────────────┐   ┌───────────────┐  │  │
│  │  │  HashTable   │   │   MinHeap    │   │    AVLTree    │  │  │
│  │  │  (Registry)  │   │  (Landing Q) │   │  (FlightLog)  │  │  │
│  │  │  O(1) lookup │   │  O(log n)    │   │  O(log n)     │  │  │
│  │  └──────────────┘   └──────────────┘   └───────────────┘  │  │
│  │                                                            │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │         Graph (Adjacency List) + Dijkstra            │  │  │
│  │  │    5 Airports · 4 Waypoints · Weighted Edges         │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │          Aircraft (flight path, position, fuel, status)      │ │
│  └──────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

The data layer is completely decoupled from the UI. `MainWindow` holds pointers to the four core data structures and calls their methods — the structures themselves know nothing about Qt.

---

## Data Structures — Deep Dive

### 1. Hash Table — Aircraft Registry

**File:** `HashTable.h / HashTable.cpp`

The hash table is the spine of the system. Every active aircraft is keyed by its flight ID string (e.g., `"PK-786"`). Any operation that needs to touch a specific flight — emergency declaration, search, update, removal — goes through the hash table first.

**Implementation details:**
- **Collision resolution:** Separate chaining via singly-linked `HashNode` lists at each bucket
- **Hash function:** Sum of ASCII values of all characters in the flight ID, modulo table capacity
- **Default capacity:** 100 buckets
- **Load behavior:** Chained, so no resize is triggered by load factor

```
Table[0] → null
Table[1] → [PK-786 | Aircraft*] → null
Table[2] → null
Table[3] → [UA-212 | Aircraft*] → [EK-101 | Aircraft*] → null  ← collision, chained
...
Table[99]→ null
```

**Supported operations:**

| Operation | Method | Complexity |
|-----------|--------|-----------|
| Insert / Update | `insert(flightID, aircraft)` | O(1) avg |
| Lookup | `search(flightID)` | O(1) avg |
| Delete | `remove(flightID)` | O(1) avg |
| In-place update | `update(flightID, newData)` | O(1) avg |
| Enumerate all | `getAllAircraft(array, count)` | O(n) |
| Persist to disk | `saveToFile(filename)` | O(n) |
| Restore from disk | `loadFromFile(filename)` | O(n) |

**Why not `std::unordered_map`?** Because this forces you to confront what separate chaining actually costs when multiple flights hash to the same bucket. With `std::unordered_map` you never see that.

---

### 2. Min-Heap — Landing Priority Queue

**File:** `MinHeap.h / MinHeap.cpp`

The landing queue is a classic binary min-heap stored as a flat array. The heap property ensures the most urgent aircraft (lowest priority enum value = CRITICAL) is always at index 0 and can be extracted in O(log n).

**Priority levels (enum values):**

```
CRITICAL = 1  →  Medical emergency, engine failure, hijack
HIGH     = 2  →  Fuel < 10%
MEDIUM   = 3  →  Standard commercial passenger flight
LOW      = 4  →  Cargo, private jets
```

Lower enum value = higher urgency = closer to the top of the heap.

**Heap layout (example with 5 aircraft):**

```
Index:   0         1         2         3         4
      [CRITICAL] [HIGH]   [MEDIUM] [MEDIUM] [LOW]
      
Parent of i  = (i - 1) / 2
Left child   = 2i + 1
Right child  = 2i + 2
```

**Key operations:**

| Operation | Method | Complexity |
|-----------|--------|-----------|
| Enqueue | `insert(aircraft)` | O(log n) via `heapifyUp` |
| Dequeue most urgent | `extractMin()` | O(log n) via `heapifyDown` |
| Peek next landing | `peek()` | O(1) |
| Emergency override | `updatePriority(flightID, CRITICAL)` | O(n) scan + O(log n) fix |
| Dynamic resize | `resize()` (capacity × 2) | O(n) |

**Emergency override (decrease-key):** When an emergency is declared, the system calls `updatePriority()`. This scans the heap for the aircraft by flight ID (O(n)), updates its priority, then calls `heapifyUp` if priority increased in urgency (or `heapifyDown` if decreased) to restore the heap property. This is the classic *decrease-key* operation.

```
Before emergency on UA-212:
[CRITICAL/EK-101] [MEDIUM/UA-212] [LOW/PK-786]

After updatePriority("UA-212", CRITICAL):
heapifyUp kicks in → UA-212 bubbles up
[CRITICAL/UA-212] [CRITICAL/EK-101] [LOW/PK-786]
```

---

### 3. AVL Tree — Flight Log

**File:** `AVLTree.h / AVLTree.cpp`

Once an aircraft lands, it is removed from the hash table and landing queue and inserted into the AVL tree as a `LogRecord`, keyed by Unix timestamp. The AVL tree keeps the full flight history in chronological order (in-order traversal = sorted by landing time) and self-balances on every insert to guarantee O(log n) operations regardless of insertion order.

**Balance enforcement — all four rotation cases:**

```
Case 1 — Left-Left (right rotate):
       z                y
      / \              / \
     y   T4    →      x   z
    / \               |   |
   x   T3             T1  T3+T4

Case 2 — Right-Right (left rotate):
     z                  y
    / \                / \
   T1   y     →       z   x
       / \            |   |
      T2   x          T1+T2 T4

Case 3 — Left-Right (left rotate on left child, then right rotate):
       z              z             x
      / \            / \           / \
     y   T4  →      x   T4  →    y   z
    / \            / \           |   |
   T1   x         y   T3         T1  T3+T4
       / \       / \
      T2   T3   T1  T2

Case 4 — Right-Left (right rotate on right child, then left rotate):
     z                z              x
    / \              / \            / \
   T1   y    →      T1   x  →     z   y
       / \              / \       |   |
      x   T4           T2   y    T1+T2 T4
     / \                   / \
    T2   T3               T3  T4
```

Height of each node is cached and updated during rotation. Balance factor = `height(left) - height(right)`. Any node with `|balance| > 1` triggers a rotation.

**Operations:**

| Operation | Method | Complexity |
|-----------|--------|-----------|
| Insert log entry | `insertLog(aircraft)` | O(log n) |
| Print chronological log | `printLog()` | O(n) in-order traversal |
| Count records | `countNodes(root)` | O(n) |
| Save to file | `saveToFile(filename)` | O(n) |
| Load from file | `loadFromFile(filename)` | O(n log n) |

---

### 4. Graph + Dijkstra's Algorithm

**File:** `Graph.h / Graph.cpp`

The airspace is modeled as a **weighted directed graph** using adjacency lists. Nodes are either airports or waypoints, each with a grid coordinate for rendering. Edges carry weights (distance in km).

**Default airspace topology:**

```
JFK (2,2) ──150── WP1 (7,7) ──200── CDG (12,12) ──150── WP4 (17,17) ──250── HND (22,22)
                   │                   │
                  300                 220
                   │                   │
                  LHR (22,2)    WP3 (7,17) ──180── DXB (2,22)
                   │
                  150
                   │
                  WP2 (17,7) ──400── HND (22,22)
```

**Dijkstra implementation:** Standard O(V²) greedy selection (no binary heap for the frontier — intentional, keeping the focus on the application-layer data structures). At each step:
1. Pick unvisited node with minimum `distances[v]`
2. Relax all outgoing edges
3. Record predecessor in `previous[]` array
4. Reconstruct path by backtracking through `previous[]`

**Graph operations:**

| Operation | Method | Complexity |
|-----------|--------|-----------|
| Add node | `addNode(name, x, y, isAirport)` | O(1) |
| Add edge | `addEdge(src, dst, weight)` | O(1) |
| Shortest path | `calculatePath(start, end, length)` | O(V²) |
| Nearest airport | `findNearestAirport(node)` | O(V²) |
| Node lookup by name | `findNodeByName(name)` | O(V) |
| Get all airports | `getAllAirports(ids, count)` | O(V) |

---

## Radar & GUI

The radar is a custom `RadarWidget : QWidget` that overrides `paintEvent(QPaintEvent*)`. Every redraw cycle:

1. `clearGrid()` — fills the 25×25 `char grid[25][25]` with `'.'`
2. `placeAirports()` — iterates graph nodes, marks airports as `'A'`
3. `placeAircraft()` — iterates hash table, places in-flight aircraft as `'P'`, marks `'X'` if two occupy the same cell (collision warning)
4. `paintEvent` renders each cell as a colored rectangle:

```
'A' → Green  (Airport)
'P' → Yellow (Aircraft in flight)
'X' → Red    (Collision / proximity warning)
'.' → Dark   (Empty airspace)
```

**Path visualization:** When a flight is added, its Dijkstra path is stored as a `FlightPath` struct (array of node IDs + length + flight ID string). During `paintEvent`, all active paths are drawn as green lines connecting consecutive waypoint grid coordinates. Each flight's path is stored independently and cleared when the flight lands or completes its route.

**Multi-path support:** `plannedPaths` is a dynamically-resizing array of `FlightPath` structs, doubling capacity when full. Each path is indexed by flight ID, so adding a route for the same flight ID overwrites the old one cleanly.

**Live collision detection:** `hasCollisions()` returns true if any `'X'` cell exists in the grid. The main update timer (1 second interval) checks this after every refresh and logs a warning to the system log panel.

---

## Feature Walkthrough

### Adding a Flight
1. Enter Flight ID, aircraft model, fuel level (0–100%), and priority
2. Select origin and destination airport from dropdowns
3. Set initial grid position (X, Y)
4. Click **Add Flight**

The system runs Dijkstra between origin and destination, stores the path in the `Aircraft` object, draws the green route on the radar, inserts the aircraft into the hash table (O(1)), and enqueues it in the min-heap (O(log n)).

### Step-by-Step Movement
Enter a flight ID and click **Move One Step**. The aircraft advances one waypoint along its pre-computed path:
- `currentNode` updates to the next node ID in `flightPath[]`
- `gridX / gridY` sync to that node's grid coordinates
- `fuelLevel` decreases by 0.5% per step
- If fuel drops below 10%, priority auto-escalates to `HIGH` and the heap re-sorts
- When the last waypoint is reached, status transitions to `LANDING`

### Declaring an Emergency
Prompts for a flight ID, sets `status = EMERGENCY`, `priority = CRITICAL`, and calls `updatePriority()` on the min-heap — the decrease-key operation that bubbles the aircraft to the front of the landing queue in O(log n).

### Landing an Aircraft
`extractMin()` pulls the highest-priority aircraft from the heap (O(log n)). The aircraft is:
- Marked `LANDED` with a Unix timestamp
- Inserted into the AVL tree as a `LogRecord` (O(log n))
- Removed from the hash table (O(1))
- Its path is cleared from the radar

### Finding a Safe Route
For a given flight ID, the system finds the aircraft's current node and calls `findNearestAirport()` (Dijkstra from current position) to locate the closest reachable airport, then displays the path in the log.

### Save / Load
- **Save:** Serializes the hash table (all active aircraft fields) and AVL tree (all log records) to `aircraft_registry.txt` and `flight_logs.txt`
- **Load:** Reconstructs both structures from disk and re-populates the landing queue by re-inserting any aircraft with `IN_FLIGHT` or `EMERGENCY` status

---

## Project Structure

```
SkyNetATC/
│
├── main.cpp               # Qt application entry point, dark theme setup
│
├── Aircraft.h/cpp         # Aircraft class: flight path, movement, fuel, status/priority enums
│
├── HashTable.h/cpp        # Custom hash table with separate chaining (aircraft registry)
├── MinHeap.h/cpp          # Custom binary min-heap with decrease-key (landing queue)
├── AVLTree.h/cpp          # Custom self-balancing BST with all 4 rotations (flight log)
├── Graph.h/cpp            # Custom adjacency-list graph + Dijkstra's algorithm (routing)
│
├── Radar.h/cpp            # Console-mode radar (25×25 char grid, ANSI colors)
│
├── mainwindow.h/cpp       # Qt MainWindow: UI layout, event handlers, RadarWidget
├── mainwindow.ui          # Qt Designer UI file
│
└── SkyNetATC.pro          # qmake project file
```

**Separation of concerns:**
- `HashTable`, `MinHeap`, `AVLTree`, `Graph` — pure data structure implementations, zero Qt dependency
- `Aircraft` — pure domain model, zero Qt dependency
- `Radar` — console rendering layer (used for debugging), zero Qt dependency
- `MainWindow` / `RadarWidget` — all Qt logic lives here, calls into data structures via pointers

---

## How to Build & Run

### Requirements

- Qt 6 (Widgets module) — [download Qt](https://www.qt.io/download)
- C++11-compatible compiler:
  - Windows: MinGW 64-bit (bundled with Qt) or MSVC
  - Linux/macOS: GCC or Clang
- Qt Creator **or** `qmake` on the command line

### Option 1 — Qt Creator (recommended)

```
1. Open Qt Creator
2. File → Open File or Project → select SkyNetATC.pro
3. Configure the project with a Desktop kit (Qt 6.x MinGW 64-bit recommended)
4. Build → Run  (or Ctrl+R)
```

### Option 2 — Command Line (Linux / macOS)

```bash
git clone <repo-url>
cd SkyNetATC
qmake SkyNetATC.pro
make -j$(nproc)
./SkyNetATC
```

### Option 3 — Command Line (Windows, MinGW)

```cmd
qmake SkyNetATC.pro
mingw32-make
SkyNetATC.exe
```

### Option 4 — Command Line (Windows, MSVC)

```cmd
qmake SkyNetATC.pro -spec win32-msvc
nmake
SkyNetATC.exe
```

> **Tip:** If `qmake` is not in your PATH, add `<Qt install dir>\6.x.x\<kit>\bin` to your system PATH environment variable.

---

## Complexity Reference

| Operation | Structure | Time Complexity | Space |
|-----------|-----------|----------------|-------|
| Add aircraft | Hash Table | O(1) average | O(1) |
| Lookup aircraft by ID | Hash Table | O(1) average | O(1) |
| Remove aircraft | Hash Table | O(1) average | O(1) |
| Enqueue for landing | Min-Heap | O(log n) | O(1) |
| Land next aircraft (dequeue) | Min-Heap | O(log n) | O(1) |
| Declare emergency (decrease-key) | Min-Heap | O(n) scan + O(log n) fix | O(1) |
| Log completed flight | AVL Tree | O(log n) | O(1) |
| Print flight log (all records) | AVL Tree | O(n) | O(h) stack |
| Calculate route | Graph + Dijkstra | O(V²) | O(V) |
| Find nearest airport | Graph + Dijkstra | O(V²) | O(V) |
| Radar refresh | RadarWidget | O(n + V) | O(V²) grid |

*n = number of aircraft, V = number of nodes in graph (airports + waypoints)*

---

## Known Design Decisions

**Hash function simplicity:** The hash function sums ASCII values of the flight ID string. This works well for the expected input set (flight IDs like `PK-786`, `EK-101`) but would produce poor distribution for inputs with the same character sum. A polynomial rolling hash (Horner's method) would be an improvement.

**Dijkstra without a priority queue:** The Dijkstra implementation uses a linear scan to find the minimum-distance unvisited node (O(V²) total). Given the small graph (< 50 nodes), this is negligible. Using the project's own min-heap as the Dijkstra frontier would bring it down to O((V + E) log V).

**Decrease-key is O(n):** The `updatePriority` method on the min-heap scans the array linearly to find the aircraft. A proper indexed heap or a Fibonacci heap would make this O(log n) or O(1), but the linear scan is explicit and easy to follow for learning purposes.

**Graph is directed, not bidirectional:** `addEdge` adds a one-way connection. Bidirectional routes require two calls. This is intentional — it makes asymmetric airways possible (one-way flight corridors are real).

**No thread safety:** The update timer fires every second on the GUI thread. All data structure access is single-threaded. Adding aircraft in a background thread would require mutex guards around the hash table and heap.

---

## Collaborators

| Student | ID |
|---------|-----|
| Junaid Haider | 24F-3122 |
| Muhammad Abdullah | 24F-3097 |

---

## What We Learned

Building this project meant implementing every data structure from first principles and then watching it break in real, visible ways when wired to a live GUI — a corrupted heap after a bad decrease-key, an AVL tree that prints flights out of order because a rotation was off, a radar that marks `'X'` collision warnings because two aircraft ended up at the same grid coordinate due to a path index bug.

The key insight was that **the GUI made the bugs undeniable**. With a unit test you can write an assertion that masks the problem. With a radar that shows `X` where there should be `P`, or a landing queue that surfaces a LOW-priority cargo flight before a CRITICAL emergency, the failure is immediate and obvious. That feedback loop — implementation → visualization → broken → fix → working — made the tradeoffs each structure makes far more concrete than studying them abstractly ever could.

The separation of concerns discipline — keeping the data structures completely clean of Qt — also paid off: every structure could be tested in isolation in `main.cpp` before plugging it into the UI, and `mainwindow.cpp` stayed readable because it was only orchestrating calls rather than mixing allocation logic with widget layout.
