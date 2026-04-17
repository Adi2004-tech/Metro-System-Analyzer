
# 1. Overall Project Idea

This code implements a **Metro Navigation System** that:

* Stores metro stations as a graph
* Finds shortest path, time, fare
* Uses login system
* Supports searching stations using Trie

👉 So it combines:

* **Data Structures**
* **Algorithms**
* **OOP**
* **File/UI handling (console-based)**

---

# 🧠 2. Core Concepts Used

---

## 🔹 (A) Object-Oriented Programming (OOP)

### ✔ Classes Used:

* `TrieNode`, `Trie`
* `Graph_M`, `Vertex`
* `dijkstrapair`

### Concepts:

* **Encapsulation** → Data + functions inside class
* **Abstraction** → Graph operations hidden inside class
* **Nested Class** → `Vertex` inside `Graph_M`

---

## 🔹 (B) STL (Standard Template Library)

This code heavily uses STL:

| STL Component   | Usage                           |
| --------------- | ------------------------------- |
| `vector`        | dynamic arrays                  |
| `map`           | ordered key-value storage       |
| `unordered_map` | fast lookup (O(1))              |
| `set`           | unique elements                 |
| `queue`         | (included but not used heavily) |



### ✔ Graph Concepts Used:

### 1. Add Vertex & Edge

```cpp
void addVertex(string vname)
void addEdge(string v1, string v2, int value)
```

---

### 2. Undirected Graph

Edges are added both ways:

```cpp
vtx1.nbrs[vname2] = value;
vtx2.nbrs[vname1] = value;
```

---

### 3. DFS (Depth First Search)

Used in:

```cpp
bool hasPath(...)
```

👉 Checks if path exists between two stations

---

### 4. Shortest Path (Dijkstra Algorithm)

```cpp
int dijkstra(string src, string des)
```

✔ Finds minimum distance
✔ Uses greedy approach

---

### 5. Path Tracking

```cpp
string psf; // path so far
```

---

## 🔹 (D) Trie Data Structure

Used for **fast station name search**

### ✔ Operations:

* `insert()`
* `search()`
* `startsWith()`

📌 Concept:

* Tree-like structure for strings
* Time complexity: **O(length of word)**

👉 Used when user enters station name:

```cpp
if (!trie.search(st1))
```

---

## 🔹 (E) String Processing

Used for:

* Splitting paths
* Generating station codes
* Parsing output

📌 Example:

```cpp
substr()
find_first_of()
```

---

## 🔹 (F) Recursion

Used in DFS:

```cpp
hasPath(keys[i], vname2, processed)
```

👉 Classic recursive traversal

---

## 🔹 (G) Greedy Algorithm

Used in:

### ✔ Dijkstra Algorithm

* Always pick minimum cost node

---

## 🔹 (H) Backtracking-like Path Building

```cpp
psf = rp.psf + nbr + ",";
```

👉 Stores full path step-by-step

---

## 🔹 (I) Input Handling

### ✔ Mixed Input Handling:

```cpp
getline(cin >> ws, password);
```

👉 Avoids newline issues

---

## 🔹 (J) Password Validation Logic

Concepts:

* Character classification
* Validation rules

```cpp
isupper()
islower()
isdigit()
ispunct()
```

---

## 🔹 (K) ANSI Escape Codes (UI Design)

Used for colors:

```cpp
"\033[1;34m"
```

👉 Console UI styling

---

## 🔹 (L) System Calls

```cpp
system("cls");
```

👉 Clears screen (Windows-specific)

---

## 🔹 (M) Control Flow Concepts

### ✔ Switch-case

Menu-driven program

### ✔ goto (IMPORTANT FOR VIVA ⚠️)

```cpp
goto retryPassword;
```

👉 Generally **bad practice**, but used here for simplicity

---

## 🔹 (N) Mathematical Logic

Used in:

### Time Calculation:

```cpp
time = (distance * 60) / 40
```

👉 Assuming speed = 40 km/h

---

### Fare Calculation:

```cpp
fare = distance * 3;
```

With limits:

* Min = 20
* Max = 70

---

# 🧩 3. Key Algorithms Summary

| Feature           | Algorithm         |
| ----------------- | ----------------- |
| Path existence    | DFS               |
| Shortest distance | Dijkstra          |
| Minimum time      | Modified Dijkstra |
| Station search    | Trie              |

---

# 🚀 4. Important Viva Points (VERY USEFUL)

You can say:

👉 “This project uses a **graph-based model where stations are vertices and routes are weighted edges.”**

👉 “Shortest path is computed using **Dijkstra’s algorithm**, ensuring optimal distance.”

👉 “Trie is used to optimize **string-based station search in O(n)** time.”

👉 “DFS is used to validate whether a path exists between two stations.”

👉 “STL containers like map and vector are used for efficient data handling.”

---

# ⚠️ 5. Design Observations (Advanced Insight)

Since you're advanced level, note this:

* ❌ Dijkstra implemented using **map instead of priority queue** → slower (O(V²))
* ❌ Uses `goto` → not recommended
* ❌ No file handling → data is temporary
* ✅ Good modular design
* ✅ Good mix of DSA + UI

---

# 🧠 Final Summary

This code combines:

✔ Graph + Dijkstra + DFS
✔ Trie for searching
✔ STL (map, vector, unordered_map)
✔ OOP design
✔ String processing
✔ Console UI + input handling

--
