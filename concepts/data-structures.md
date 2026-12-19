# Data Structures

A practical reference to the main data structures used in programming.

---

# 1. Array

Stores elements in contiguous memory locations.

Provides fast access by index.

```text
Access: O(1)
Search: O(n)
Insert: O(n)
Delete: O(n)
```

Example:

```text
[10, 20, 30, 40]
```

---

# 2. Dynamic Array

A resizable array that automatically grows when needed.

Examples:

* C++: `vector`
* C#: `List<T>`
* Java: `ArrayList`

Typical access:

```text
O(1)
```

Appending is usually amortized:

```text
O(1)
```

---

# 3. String

A sequence of characters.

Example:

```text
"hello"
```

Common operations include:

* Access characters
* Search
* Compare
* Concatenate
* Extract substrings

---

# 4. Matrix

A two-dimensional array organized into rows and columns.

Example:

```text
[
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
]
```

Useful for:

* Grids
* Images
* Tables
* Graph representations

---

# 5. Linked List

A sequence of nodes where each node stores data and a reference to another node.

Unlike arrays, elements do not need to be stored contiguously.

---

## Singly Linked List

Each node points to the next node.

```text
A → B → C → D → null
```

Typical operations:

```text
Access: O(n)
Search: O(n)
Insert at head: O(1)
Delete at known node: O(1)
```

---

## Doubly Linked List

Each node points to both the previous and next node.

```text
null ← A ⇄ B ⇄ C ⇄ D → null
```

Useful when movement in both directions is required.

---

## Circular Linked List

The last node points back to the first node.

```text
A → B → C
↑       ↓
└───────┘
```

Can be singly or doubly linked.

---

# 6. Stack

A **LIFO** structure:

> Last In, First Out

Example:

```text
Push 1
Push 2
Push 3

Top → 3
       2
       1
```

Main operations:

* Push
* Pop
* Peek

Typical complexity:

```text
Push: O(1)
Pop: O(1)
Peek: O(1)
```

---

# 7. Queue

A **FIFO** structure:

> First In, First Out

Example:

```text
Front
  ↓
[1][2][3][4]
          ↑
         Rear
```

Main operations:

* Enqueue
* Dequeue
* Peek

Typical complexity:

```text
Enqueue: O(1)
Dequeue: O(1)
```

---

# 8. Deque

Short for **Double-Ended Queue**.

Allows insertion and removal from both ends.

```text
Front ⇄ [1][2][3][4] ⇄ Rear
```

Typical operations:

* Push front
* Push back
* Pop front
* Pop back

Usually:

```text
O(1)
```

---

# 9. Hash Table

Stores key-value pairs using a hash function.

```text
Key → Hash Function → Bucket
```

Example:

```text
"name" → "John"
"age"  → 25
```

Average complexity:

```text
Search: O(1)
Insert: O(1)
Delete: O(1)
```

Worst case can be:

```text
O(n)
```

---

# 10. Hash Set

Stores unique values using hashing.

Example:

```text
{10, 20, 30, 40}
```

Useful when the main requirement is fast membership checking.

Average:

```text
Search: O(1)
Insert: O(1)
Delete: O(1)
```

---

# 11. Tree

A hierarchical structure composed of nodes.

Example:

```text
        A
       / \
      B   C
     / \
    D   E
```

Basic terminology:

* Root
* Parent
* Child
* Leaf
* Edge
* Height
* Depth
* Subtree

---

# 12. Binary Tree

A tree where each node has at most two children.

```text
       A
      / \
     B   C
    / \
   D   E
```

Each node can have:

```text
0, 1, or 2 children
```

---

# 13. Binary Search Tree

A binary tree organized according to a sorting rule.

For each node:

```text
Left subtree < Node < Right subtree
```

Example:

```text
       8
      / \
     3   10
    / \    \
   1   6    14
```

Average search:

```text
O(log n)
```

Worst case:

```text
O(n)
```

---

# 14. Balanced Binary Search Tree

A BST that keeps its height approximately balanced.

This prevents the tree from becoming a long chain.

Common examples:

* AVL Tree
* Red-Black Tree

Typical search:

```text
O(log n)
```

---

# 15. AVL Tree

A self-balancing Binary Search Tree.

After insertions and deletions, rotations are used to maintain balance.

Search:

```text
O(log n)
```

Insert:

```text
O(log n)
```

Delete:

```text
O(log n)
```

---

# 16. Red-Black Tree

A self-balancing Binary Search Tree where nodes have an additional color property.

It guarantees logarithmic height.

Commonly used internally by standard library ordered containers.

Examples:

* C++ `std::map`
* C++ `std::set`

Typical operations:

```text
Search: O(log n)
Insert: O(log n)
Delete: O(log n)
```

---

# 17. Heap

A specialized tree-based structure that maintains a priority relationship.

Two common types:

### Min Heap

The smallest element is at the root.

### Max Heap

The largest element is at the root.

Typical operations:

```text
Peek: O(1)
Insert: O(log n)
Remove root: O(log n)
```

---

# 18. Priority Queue

An abstract data structure where elements are processed according to priority.

A heap is commonly used to implement it.

Example:

```text
Priority 1 → processed first
Priority 2 → processed second
Priority 3 → processed third
```

---

# 19. Trie

A tree specialized for storing strings or sequences.

Each edge usually represents a character.

Example:

```text
        root
       /    \
      c      d
      |
      a
      |
      t
```

Useful for:

* Prefix search
* Autocomplete
* Dictionaries
* Word search

Search complexity:

```text
O(L)
```

Where `L` is the length of the searched word.

---

# 20. B-Tree

A balanced multi-way search tree.

Unlike a Binary Search Tree, a node can contain multiple keys and children.

Commonly used in:

* Databases
* File systems
* Storage systems

Designed to minimize disk I/O.

---

# 21. B+ Tree

A variation of the B-Tree where actual records are stored in leaf nodes.

Leaf nodes are usually linked together.

Commonly used in:

* Database indexes
* File systems

It is particularly efficient for range queries.

---

# 22. Segment Tree

A tree used to answer range queries efficiently.

Example operations:

* Range sum
* Range minimum
* Range maximum

Typical complexity:

```text
Build: O(n)
Query: O(log n)
Update: O(log n)
```

---

# 23. Fenwick Tree

Also called a **Binary Indexed Tree**.

Used for efficient prefix and range queries with updates.

Typical complexity:

```text
Update: O(log n)
Query: O(log n)
```

Usually simpler and more memory-efficient than a Segment Tree.

---

# 24. Graph

A collection of vertices connected by edges.

Example:

```text
A ─── B
│     │
C ─── D
```

Graphs can represent:

* Networks
* Maps
* Dependencies
* Relationships

---

# 25. Directed Graph

Edges have a specific direction.

```text
A → B → C
```

`A → B` does not necessarily mean:

```text
B → A
```

---

# 26. Undirected Graph

Edges have no direction.

```text
A ─── B
```

The connection works both ways.

---

# 27. Weighted Graph

Each edge has a value or cost.

```text
A ──5── B
│       │
2       3
│       │
C ──4── D
```

Weights can represent:

* Distance
* Cost
* Time
* Capacity

---

# 28. Unweighted Graph

Edges do not have associated weights.

```text
A ─── B ─── C
```

All edges are treated equally.

---

# 29. Adjacency List

Represents a graph by storing the neighbors of each vertex.

Example:

```text
A → B, C
B → A, D
C → A
D → B
```

Memory:

```text
O(V + E)
```

Very useful for sparse graphs.

---

# 30. Adjacency Matrix

Represents a graph using a two-dimensional matrix.

Example:

```text
    A B C
A   0 1 1
B   1 0 0
C   1 0 0
```

Memory:

```text
O(V²)
```

Useful when the graph is dense or constant-time edge lookup is important.

---

# 31. Disjoint Set Union

Also called:

* Union-Find
* DSU

Maintains a collection of disjoint groups.

Main operations:

```text
Find
Union
```

Useful for representing connected components and dynamically merging groups.

---

# 32. Sparse Table

A static data structure designed for efficient range queries.

Commonly used for:

* Range minimum queries
* Range maximum queries
* Other idempotent operations

Preprocessing:

```text
O(n log n)
```

Query:

```text
O(1)
```

Usually used when the data does not change.

---

# 33. Bloom Filter

A probabilistic data structure used to test whether an element may exist in a set.

It can produce:

```text
Definitely not present
Probably present
```

It can have false positives but not false negatives.

Useful when memory efficiency is important.

---

# 34. Skip List

A probabilistic data structure that provides an alternative to balanced search trees.

It maintains multiple levels of linked lists.

Average complexity:

```text
Search: O(log n)
Insert: O(log n)
Delete: O(log n)
```

---

# 35. Graphical / Spatial Data Structures

Structures designed to organize geometric or spatial data.

Examples:

* k-d Tree
* R-Tree
* Quadtree
* Octree

Used in:

* Geographic systems
* Game engines
* Collision detection
* Spatial databases

---

# 36. k-d Tree

A binary tree used to organize points in multiple dimensions.

Useful for:

* Nearest-neighbor searches
* Spatial searches
* Machine learning

---

# 37. Quadtree

Recursively divides a two-dimensional space into four regions.

```text
┌─────┬─────┐
│     │     │
├─────┼─────┤
│     │     │
└─────┴─────┘
```

Useful for:

* 2D spatial data
* Games
* Collision detection
* Image processing

---

# 38. Octree

Similar to a Quadtree but divides three-dimensional space into eight regions.

Useful for:

* 3D graphics
* Game engines
* Spatial partitioning

---

# 39. R-Tree

A tree designed to index spatial objects using bounding rectangles.

Useful for:

* Geographic databases
* Maps
* Spatial queries

---

# 40. Suffix Array

Stores the starting positions of all suffixes of a string in sorted order.

Useful for:

* Pattern matching
* String processing
* Substring problems

---

# 41. Suffix Tree

A compressed tree representing all suffixes of a string.

Provides powerful string operations but requires more memory and implementation complexity.

Useful for:

* Pattern matching
* Substring queries
* Advanced string processing

---

# 42. Merkle Tree

A tree where each node contains a hash derived from its children.

Used to efficiently verify whether data has been modified.

Common in:

* Distributed systems
* Versioning systems
* Blockchains
* Data verification

---

# 43. LRU Cache

A cache that removes the **Least Recently Used** item when capacity is reached.

Common implementation:

```text
Hash Map + Doubly Linked List
```

Typical operations:

```text
Get: O(1)
Put: O(1)
```

---

# 44. Circular Buffer

A fixed-size buffer where the end connects back to the beginning.

```text
[0][1][2][3][4]
 ↑           ↑
 head       tail
```

Useful for:

* Streaming data
* Queues
* Buffers
* Producer-consumer systems

---

# 45. Common Abstract Data Types

Some concepts describe **behavior**, rather than a specific implementation.

### List

Ordered collection of elements.

Can be implemented using:

* Array
* Linked List

### Stack

LIFO behavior.

Can be implemented using:

* Array
* Linked List

### Queue

FIFO behavior.

Can be implemented using:

* Array
* Linked List
* Circular Buffer

### Priority Queue

Elements are removed according to priority.

Usually implemented using:

* Heap

### Set

Collection of unique elements.

Can be implemented using:

* Hash Table
* Balanced BST

### Map

Collection of key-value pairs.

Can be implemented using:

* Hash Table
* Balanced BST

---

# 46. Data Structure Categories

A useful way to organize the structures:

```text
Data Structures
│
├── Linear
│   ├── Array
│   ├── Dynamic Array
│   ├── Linked List
│   ├── Stack
│   ├── Queue
│   └── Deque
│
├── Hash-Based
│   ├── Hash Table
│   ├── Hash Set
│   └── Bloom Filter
│
├── Trees
│   ├── Binary Tree
│   ├── BST
│   ├── AVL Tree
│   ├── Red-Black Tree
│   ├── Heap
│   ├── Trie
│   ├── B-Tree
│   ├── B+ Tree
│   ├── Segment Tree
│   ├── Fenwick Tree
│   └── Sparse Table
│
├── Graphs
│   ├── Directed Graph
│   ├── Undirected Graph
│   ├── Weighted Graph
│   ├── Adjacency List
│   └── Adjacency Matrix
│
├── String Structures
│   ├── Trie
│   ├── Suffix Array
│   └── Suffix Tree
│
├── Spatial
│   ├── k-d Tree
│   ├── Quadtree
│   ├── Octree
│   └── R-Tree
│
└── Specialized
    ├── Union-Find
    ├── LRU Cache
    ├── Circular Buffer
    └── Merkle Tree
```

---

# 47. Core Data Structures

The most important structures to understand deeply are:

```text
Array
Dynamic Array
String
Hash Map
Hash Set
Linked List
Stack
Queue
Deque
Binary Tree
Binary Search Tree
Heap
Priority Queue
Trie
Graph
```

After these, study:

```text
AVL Tree
Red-Black Tree
Union-Find
Segment Tree
Fenwick Tree
B-Tree
B+ Tree
Sparse Table
```

Advanced/specialized structures can be learned when a problem or application requires them.
