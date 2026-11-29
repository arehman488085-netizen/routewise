# RouteWise – Smart Delivery and Route Optimization System

A console-based C++ delivery and route-optimization system built for the **CL2001 – Data Structures Lab** semester project (FAST-NUCES).

RouteWise manages customers, parcels, normal and urgent delivery requests, delivery history with undo, fast tracking-ID lookup, and a weighted city road network with traversal, shortest-route and minimum-cost network planning. Every data structure used for assessment is implemented by the team — **no STL containers** (`vector`, `list`, `stack`, `queue`, `map`, `priority_queue`, …) are used.

---

## 1. Problem Statement

A growing courier company receives routine and urgent delivery requests throughout the day. The manual workflow makes it hard to prioritise urgent parcels, track completed deliveries, find parcel records quickly, check whether a destination is reachable, and choose efficient routes. RouteWise solves this in one integrated application where each data structure solves a real part of the problem.

## 2. Features

| # | Menu option | What it does | Main structure |
|---|---|---|---|
| 1 | Register Customer | Adds a customer (ID, name, phone, address) | Singly linked list |
| 2 | Register Parcel | Adds a parcel and indexes it everywhere | Hash table, BST, AVL |
| 3 | Search Parcel | Tracking-ID lookup, shows slot and probe count | Hash table (quadratic probing) |
| 4 | Add Normal Delivery Request | FIFO request | Queue |
| 5 | Add Urgent Delivery Request | Priority request (ties → arrival order) | Binary heap |
| 6 | Process Next Delivery | Urgent heap first, then normal queue; prints the route | Heap, Queue, Dijkstra |
| 7 | Mark Parcel as Delivered | Status change, logged in history | Doubly linked list |
| 8 | Undo Last Operation | Reverses the latest status-changing operation | Stack |
| 9 | Display Pending Deliveries | Urgent order, normal order, recent history | Heap, Queue, DLL |
| 10 | Display Parcel Records | Sorted by tracking ID | AVL in-order traversal |
| 11 | Display City Network | Adjacency list / matrix, add locations and roads | Graph |
| 12 | BFS Network Traversal | Visit order, hop levels, reachability | Graph + Queue |
| 13 | DFS Network Traversal | Visit order, reachability | Graph + Stack |
| 14 | Find Shortest Delivery Route | Best route and total distance | Dijkstra + min-heap |
| 15 | Generate Minimum Delivery Network | Selected roads and total cost | Prim + min-heap |
| 16 | Compare BST and AVL Performance | Heights, comparisons, rotations, BST traversals, tree drawings | BST, AVL |
| 17 | Display System Statistics | Counts, load factor, collisions, hash layout | All |
| 18 | Exit | Exports delivery history to `delivery_history.txt` | DLL |

Extra: built-in self-test suite (`--test`, **715 / 715 checks pass**) and sample data loaded from text files.

## 3. Data Structures Used

| Data structure | File | Used for |
|---|---|---|
| Dynamic array | `DynamicArray.h` | Storage inside Stack, Heap, Graph; algorithm arrays (dist, parent, visited) |
| Singly linked list | `SinglyLinkedList.h` | Customer and parcel master lists, adjacency lists, base of the Queue |
| Doubly linked list | `DoublyLinkedList.h` | Delivery history (O(1) removal of newest entry on undo, both-way traversal) |
| Stack | `Stack.h` | Undo, iterative DFS, rebuilding the shortest path in order |
| Queue | `Queue.h` | Normal deliveries (FIFO), BFS, BST level-order |
| Binary heap | `Heap.h` | Urgent deliveries (max by priority, then earliest arrival); min-heap for Dijkstra and Prim |
| Hash table (open addressing) | `HashTable.h` | Parcel lookup by tracking ID — linear or quadratic probing, prime capacity, tombstones, rehash at load 0.5 |
| Binary search tree | `BST.h` | Ordered parcel index — insert, search, in/pre/post/level-order traversal |
| AVL tree | `AVL.h` | Balanced parcel index — LL, RR, LR, RL rotations |
| Graph | `Graph.h/.cpp` | City network — adjacency list **and** adjacency matrix kept in sync |

## 4. Algorithms

- **BFS / DFS** – reachability from any location (e.g. the warehouse); unreachable locations are listed.
- **Dijkstra** – shortest route with a min-heap and lazy deletion; the path is rebuilt using the parent array and a stack.
- **Prim** – minimum spanning tree; if the map is disconnected it produces a minimum spanning **forest** and says so.
- **AVL balancing** – rotations keep the balance factor in {-1, 0, +1}.
- **Hashing** – `key mod prime`, linear (`h + i`) or quadratic (`h + i²`) probing.

## 5. Time Complexity

V = locations, E = roads, n = number of records, h = tree height.

| Operation | Complexity |
|---|---|
| Stack push / pop | O(1) amortised |
| Queue enqueue / dequeue | O(1) |
| Heap push / pop (urgent dispatch) | O(log n) |
| Hash insert / find – average | O(1) |
| Hash insert / find – worst | O(n) |
| Hash rehash | O(n) (rare, amortised O(1) per insert) |
| BST insert / search | O(h): O(log n) average, O(n) worst (sorted input) |
| AVL insert / search | O(log n) |
| BST / AVL traversal | O(n) |
| Customer lookup by ID (linked list) | O(n) |
| Add delivery history entry | O(1) |
| Undo: dispatch / deliver | O(1) queue, O(log n) heap |
| Undo: add request | O(n) (request removed from the middle of the queue/heap) |
| Add location | O(V) name check; O(V²) when the matrix grows (rare) |
| Add road | O(1) new road; O(deg) when updating an existing road |
| Display adjacency list / matrix | O(V + E) / O(V²) |
| BFS / DFS | O(V + E) |
| Dijkstra (binary heap) | O((V + E) log V) |
| Prim (binary heap) | O(E log V) |

## 6. Project Structure

```
RouteWise/
├── main.cpp                 entry point (--test runs the self-tests)
├── RouteWiseSystem.h/.cpp   integrated application and menu
├── Models.h                 Customer, Parcel, DeliveryRequest, UndoRecord
├── DynamicArray.h  SinglyLinkedList.h  DoublyLinkedList.h
├── Stack.h  Queue.h  Heap.h  HashTable.h  BST.h  AVL.h
├── Graph.h/.cpp  GraphAlgorithms.h/.cpp
├── Utils.h                  safe input and string helpers
├── Tests.h                  automated self-tests
├── routewise.vcxproj        Visual Studio project
├── data/                    sample dataset
└── docs/                    screenshots
```

## 7. Build and Run

### Visual Studio 2022 (Windows)
1. Open `routewise.vcxproj`.
2. Choose **Debug** or **Release**, platform **x64**.
3. Build with **Ctrl + Shift + B**, then run with **Ctrl + F5**.
4. Type `y` when asked to load the sample dataset.

To run the self-tests from Visual Studio, set *Project Properties → Debugging → Command Arguments* to `--test`.

### g++ (Windows MinGW / Linux / macOS)
```bash
g++ -std=c++14 -Wall -O2 main.cpp RouteWiseSystem.cpp Graph.cpp GraphAlgorithms.cpp -o routewise
./routewise          # interactive system
./routewise --test   # self-tests
```
Run it from the project folder so it can find `data/`.

## 8. Sample Dataset

Files in `data/` use `|` as the separator. Lines starting with `#` are comments.

| File | Format | Contents |
|---|---|---|
| `network.txt` | `LOCATION\|name` and `ROAD\|from\|to\|km` | 12 locations, 18 two-way roads (includes a disconnected island: Remote Village – Farm Depot) |
| `customers.txt` | `id\|name\|phone\|address` | 8 customers |
| `parcels.txt` | `tracking\|customerId\|source\|destination\|kg\|priority(1-5)` | 12 parcels |
| `requests.txt` | `NORMAL\|tracking` or `URGENT\|tracking` | 11 requests (file order = arrival order) |

Nothing is hard-coded: you can register more customers, parcels, locations and roads from the menu, or edit these files.

## 9. Screenshots

**Parcel registration**
![Parcel registration](docs/00-parcel-registration.png)

**Self-tests**
![Self-tests](docs/01-self-tests.png)

**Urgent priority order**
![Urgent priority order](docs/02-urgent-priority-order.png)

**Delivery dispatch**
![Delivery dispatch](docs/03.1-delivery-dispatch.png)
![Delivery dispatch](docs/03.2-delivery-dispatch.png)

**Tracking lookup (hash table)**
![Tracking lookup](docs/04-tracking-parcel-1048.png)

**Mark as delivered**
![Deliver parcel](docs/05-deliver-parcel-1001.png)

**Undo**
![Undo](docs/06-undo-delivery.png)

**BFS traversal**
![BFS](docs/07-bfs-traversal.png)

**DFS traversal**
![DFS](docs/08-dfs-traversal.png)

**Shortest route**
![Shortest route](docs/09-shortest-route.png)

**Minimum spanning network**
![MST](docs/10-minimum-spanning-network.png)

**BST vs AVL**
![BST vs AVL](docs/11.1-bst-vs-avl.png)
![BST vs AVL](docs/11.2-bst-vs-avl.png)

**Hash table layout**
![Hash table layout](docs/12-hash-table-layout.png)

**Exit**
![Exit](docs/13-end.png)

## 10. Example Output

```
Source:      Warehouse
Destination: Airport
Recommended Route:
  Warehouse -> City Center -> University -> Airport
Total Distance: 18 km  (3 road segments)
```

## 11. Team Members

| Name | Roll Number |
|---|---|
| Hina Irfan | 3003 |
| _(add name)_ | _(add roll no.)_ |
| _(add name)_ | _(add roll no.)_ |

## 12. Course Information

**Course:** CL2001 – Data Structures Lab
**Institution:** National University of Computer and Emerging Sciences (FAST-NUCES)
**Project:** RouteWise – Smart Delivery and Route Optimization System
