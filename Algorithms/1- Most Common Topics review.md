# Data Structures & Algorithms

A practical reference for learning the main data structures, problem-solving patterns, and algorithms used in programming.

---

## 1. Complexity Analysis

### Big O Notation

Describes how the time or memory usage of an algorithm grows as the input size increases.

Common complexities:

* `O(1)` — Constant
* `O(log n)` — Logarithmic
* `O(n)` — Linear
* `O(n log n)` — Linearithmic
* `O(n²)` — Quadratic
* `O(2ⁿ)` — Exponential

### Time Complexity

Measures how the execution time grows with the input size.

### Space Complexity

Measures how much additional memory an algorithm needs.

### Amortized Analysis

Analyzes the average cost of operations over a sequence of operations.

---

# 2. Arrays & Strings

### Arrays

Store elements in contiguous memory and provide fast access by index.

Typical operations:

* Access: `O(1)`
* Search: `O(n)`
* Insert/Delete: usually `O(n)`

### Vectors / Dynamic Arrays

Resizable arrays that automatically grow when needed.

Examples:

* C++: `vector`
* C#: `List<T>`

### Strings

Sequences of characters. Many problems involve searching, counting, comparing, or transforming strings.

### Prefix Sum

Precomputes cumulative values so range queries can be answered efficiently.

Example:

```text
Array:       [2, 4, 1, 5, 3]
Prefix Sum:  [0, 2, 6, 7, 12, 15]
```

Useful for repeated range-sum queries.

### Difference Array

A technique for efficiently applying multiple range updates.

---

# 3. Hashing

### Hash Map

Stores key-value pairs and provides average `O(1)` lookup, insertion, and deletion.

Examples:

* C++: `unordered_map`
* C#: `Dictionary<TKey, TValue>`

### Hash Set

Stores unique values and provides average `O(1)` lookup.

Examples:

* C++: `unordered_set`
* C#: `HashSet<T>`

### Frequency Counting

Uses a hash map to count how often values occur.

Common pattern:

```text
value → frequency
```

Useful for anagrams, duplicates, counting problems, and character frequency.

---

# 4. Two Pointers

Uses two indexes that move through a data structure.

Common patterns:

* Left/right pointers
* Fast/slow pointers
* Comparing elements from both ends

Useful for sorted arrays, strings, linked lists, and pair problems.

---

# 5. Sliding Window

Maintains a moving range over an array or string.

Two common types:

### Fixed Window

The window has a constant size.

### Variable Window

The window expands or shrinks depending on a condition.

Useful for:

* Subarrays
* Substrings
* Maximum/minimum ranges
* Frequency-based problems

---

# 6. Stack

Follows **LIFO**:

> Last In, First Out

Common operations:

* Push
* Pop
* Peek/Top

Useful for:

* Parentheses
* Expression evaluation
* DFS
* Undo operations
* Monotonic stack problems

---

# 7. Queue

Follows **FIFO**:

> First In, First Out

Useful for:

* BFS
* Scheduling
* Processing elements in order

---

# 8. Deque

A **double-ended queue** that allows insertion and removal from both ends.

Useful when both the front and back of a sequence need to be accessed efficiently.

---

# 9. Monotonic Stack

A stack that maintains elements in increasing or decreasing order.

Common problems:

* Next Greater Element
* Next Smaller Element
* Daily Temperatures
* Largest Rectangle in Histogram

---

# 10. Linked Lists

A linked list stores elements as nodes connected by references.

### Singly Linked List

Each node points to the next node.

```text
A → B → C → D
```

### Doubly Linked List

Each node points to both the previous and next nodes.

```text
A ⇄ B ⇄ C ⇄ D
```

### Common Operations

* Insert
* Delete
* Search
* Reverse

### Fast & Slow Pointers

Uses two pointers moving at different speeds.

Useful for:

* Finding the middle
* Detecting cycles
* Finding cycle entry points

---

# 11. Binary Search

Searches a sorted search space by repeatedly dividing it in half.

Time complexity:

```text
O(log n)
```

### Lower Bound

Finds the first position where a value can be inserted without breaking the ordering.

### Upper Bound

Finds the position after the last occurrence of a value.

### Binary Search on Answer

Instead of searching an array, search the possible answer space.

Typical structure:

```text
false false false true true true
                  ↑
              first valid
```

---

# 12. Sorting Algorithms

### Bubble Sort

Repeatedly swaps adjacent elements that are out of order.

Usually:

```text
O(n²)
```

Mainly useful for understanding sorting concepts.

### Selection Sort

Repeatedly selects the smallest element and places it in the correct position.

Usually:

```text
O(n²)
```

### Insertion Sort

Builds the sorted portion one element at a time.

Usually:

```text
O(n²)
```

### Merge Sort

Divides the array, sorts each half, and merges them.

```text
O(n log n)
```

### Quick Sort

Chooses a pivot and partitions the elements around it.

Average:

```text
O(n log n)
```

Worst case:

```text
O(n²)
```

### Heap Sort

Uses a heap to repeatedly extract the next element.

```text
O(n log n)
```

### Counting Sort

Counts occurrences instead of comparing elements.

Useful when the value range is small.

### Radix Sort

Sorts numbers digit by digit.

Useful for certain integer/string-like data.

---

# 13. Recursion

A function calls itself to solve smaller versions of the same problem.

Every recursive solution needs:

* Base case
* Recursive case

Common applications:

* Trees
* Graphs
* Backtracking
* Divide and conquer

### Call Stack

Each recursive call creates a new stack frame.

Deep recursion can cause stack overflow.

---

# 14. Divide and Conquer

Breaks a problem into smaller independent problems, solves them, and combines the results.

Examples:

* Merge Sort
* Quick Sort
* Binary Search

---

# 15. Trees

A tree is a hierarchical data structure made of nodes.

### Binary Tree

Each node has at most two children.

```text
       A
      / \
     B   C
    / \
   D   E
```

### Tree Traversals

#### Preorder

```text
Root → Left → Right
```

#### Inorder

```text
Left → Root → Right
```

#### Postorder

```text
Left → Right → Root
```

### Level Order

Visits nodes level by level using BFS.

---

# 16. Binary Search Tree

A BST maintains an ordering:

```text
left < root < right
```

This allows efficient searching when the tree is balanced.

Average search:

```text
O(log n)
```

Worst case:

```text
O(n)
```

### Important Pattern

Inorder traversal of a BST produces values in sorted order.

---

# 17. Trie

A tree specialized for strings or sequences of characters.

Useful for:

* Prefix search
* Autocomplete
* Dictionary problems
* Word search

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

---

# 18. Heap / Priority Queue

A heap efficiently retrieves the smallest or largest element.

### Min Heap

Smallest element is at the top.

### Max Heap

Largest element is at the top.

Typical operations:

* Insert: `O(log n)`
* Remove top: `O(log n)`
* Peek: `O(1)`

Useful for:

* Top K problems
* Scheduling
* Dijkstra
* Median problems
* Priority processing

---

# 19. Backtracking

Builds a solution step by step and goes back when a choice cannot lead to a valid solution.

General pattern:

```text
choose
  ↓
explore
  ↓
undo
```

Common problems:

* Permutations
* Combinations
* Subsets
* N-Queens
* Sudoku
* Word Search

---

# 20. Graphs

A graph consists of:

* Vertices / Nodes
* Edges

### Adjacency List

Stores the neighbors of each node.

Usually the preferred representation for sparse graphs.

### Adjacency Matrix

Uses a matrix to represent connections.

Useful for dense graphs or constant-time edge lookup.

---

# 21. DFS

**Depth-First Search** explores as far as possible before going back.

Can be implemented using:

* Recursion
* Stack

Useful for:

* Connected components
* Cycle detection
* Trees
* Graph traversal
* Backtracking

---

# 22. BFS

**Breadth-First Search** explores nodes level by level.

Usually implemented with a queue.

Useful for:

* Shortest path in an unweighted graph
* Level-order traversal
* Minimum number of steps
* Connected components

---

# 23. Connected Components

Groups of nodes where every node is reachable from another node in the same group.

Can be found using:

* DFS
* BFS
* Union-Find

---

# 24. Cycle Detection

Determines whether a graph contains a cycle.

Different techniques are used for:

* Directed graphs
* Undirected graphs

Common approaches:

* DFS
* BFS
* Union-Find

---

# 25. Topological Sort

Orders the nodes of a **Directed Acyclic Graph (DAG)** so that dependencies come before dependent nodes.

Example:

```text
A → B → C
```

Possible ordering:

```text
A, B, C
```

Common applications:

* Task dependencies
* Course prerequisites
* Build systems

Common algorithms:

* Kahn's Algorithm
* DFS-based Topological Sort

---

# 26. Union-Find / Disjoint Set Union

Maintains groups of connected elements.

Main operations:

* Find
* Union

With path compression and union by rank/size, operations are very efficient.

Useful for:

* Connected components
* Cycle detection
* Kruskal's algorithm
* Dynamic connectivity

---

# 27. Shortest Path Algorithms

### Dijkstra

Finds shortest paths from one node when edge weights are non-negative.

Usually implemented with a priority queue.

### Bellman-Ford

Handles negative edge weights and can detect negative cycles.

Usually slower than Dijkstra.

### A*

Uses a heuristic to guide the search toward a target.

Common in:

* Pathfinding
* Games
* Maps

---

# 28. Intervals

Problems involving ranges such as:

```text
[1, 5]
[3, 7]
[10, 12]
```

Common techniques:

* Sort intervals
* Merge overlapping intervals
* Detect conflicts
* Interval scheduling

Typical problems:

* Merge Intervals
* Insert Interval
* Meeting Rooms
* Non-overlapping Intervals

---

# 29. Greedy Algorithms

Makes the best local choice at each step.

The goal is that these local choices lead to a globally valid solution.

Common examples:

* Interval scheduling
* Activity selection
* Minimum number of resources
* Some coin-change problems

Greedy solutions require proving or understanding why the local choice is safe.

---

# 30. Dynamic Programming

Solves problems by reusing results of overlapping subproblems.

Two main approaches:

### Memoization

Top-down recursion + cache.

### Tabulation

Bottom-up iteration using a table.

---

## Common DP Patterns

### 1D DP

Problems where the state mainly depends on previous positions.

### 2D DP

Uses two dimensions to represent the state.

### Grid DP

Common in matrix/path problems.

### Knapsack

Choose items while respecting a capacity or constraint.

### Longest Increasing Subsequence

Finds the longest subsequence whose values are increasing.

### State Transition

Defines how the current state is derived from previous states.

---

# 31. Kadane's Algorithm

Finds the maximum sum contiguous subarray in linear time.

```text
O(n)
```

It is a classic example of a 1D dynamic programming technique.

---

# 32. Bit Manipulation

Works directly with the binary representation of numbers.

Important operators:

```text
AND  &
OR   |
XOR  ^
NOT  ~
LEFT SHIFT  <<
RIGHT SHIFT >>
```

### XOR

Useful for:

* Finding unique elements
* Toggling bits
* Comparing binary values

### Bit Masks

Use bits to represent multiple boolean states efficiently.

---

# 33. Math Techniques

Useful mathematical tools include:

### GCD

Greatest Common Divisor.

### LCM

Least Common Multiple.

### Modulo

Useful for:

* Large numbers
* Cyclic problems
* Preventing overflow

### Prime Numbers

Know basic:

* Prime checking
* Sieve of Eratosthenes
* Factorization

### Combinatorics

Basic concepts involving:

* Permutations
* Combinations
* Counting

---

# 34. Geometry Techniques

Basic computational geometry concepts:

* Points
* Vectors
* Distances
* Slopes
* Orientation
* Cross product

Useful for problems involving coordinates and shapes.

---

# 35. Tortoise & Hare

Uses two pointers moving at different speeds.

Typical implementation:

```text
slow → 1 step
fast → 2 steps
```

Useful for:

* Detecting linked-list cycles
* Finding the middle of a linked list
* Detecting cycles in some mathematical sequences

---

# 36. Quick Select

Finds the kth smallest or largest element without fully sorting the array.

Average complexity:

```text
O(n)
```

Useful for:

* Kth largest
* Kth smallest
* Selection problems

---

# 37. String Algorithms

### KMP

Efficiently searches for a pattern inside a string.

Useful when repeated pattern matching is required.

### Basic String Techniques

Know how to handle:

* Character frequency
* Substrings
* Prefixes
* Suffixes
* Palindromes
* String comparison

---

# 38. Advanced Data Structures

These are usually learned after the fundamentals.

### Segment Tree

Supports efficient range queries and updates.

Typical complexity:

```text
O(log n)
```

### Fenwick Tree / Binary Indexed Tree

Efficiently handles prefix/range queries with updates.

Simpler than a segment tree for certain problems.

---

# 39. Problem-Solving Patterns

The most important skill is recognizing which technique fits the problem.

### "Need fast lookup"

→ Hash Map / Hash Set

### "Sorted array + pair"

→ Two Pointers

### "Contiguous subarray / substring"

→ Sliding Window / Prefix Sum

### "Repeated minimum / maximum"

→ Heap / Priority Queue

### "Nested structure"

→ Stack

### "Search a sorted space"

→ Binary Search

### "All possible combinations"

→ Backtracking

### "Tree traversal"

→ DFS / BFS

### "Shortest path"

→ BFS / Dijkstra

### "Dependencies"

→ Topological Sort

### "Connected groups"

→ DFS / BFS / Union-Find

### "Overlapping subproblems"

→ Dynamic Programming

### "Intervals"

→ Sorting + Greedy / Sweep techniques

### "Next greater/smaller element"

→ Monotonic Stack

### "Kth smallest/largest"

→ Heap / Quick Select

### "Prefix-based string search"

→ Trie

---

# 40. Suggested Learning Order

A practical order for learning these topics:

```text
1.  Big O
2.  Arrays & Strings
3.  Hash Maps / Hash Sets
4.  Two Pointers
5.  Sliding Window
6.  Stack / Queue / Deque
7.  Linked Lists
8.  Binary Search
9.  Sorting
10. Recursion
11. Trees
12. BST
13. DFS / BFS
14. Heap / Priority Queue
15. Intervals
16. Prefix Sum
17. Backtracking
18. Graphs
19. Topological Sort
20. Union-Find
21. Greedy
22. Dynamic Programming
23. Bit Manipulation
24. Trie
25. Dijkstra
26. Other Shortest Path Algorithms
27. Math / Geometry
28. Quick Select
29. String Algorithms
30. Advanced Data Structures
```

## Core Goal

Do not focus only on memorizing implementations.

For each topic, learn to answer three questions:

1. **What problem does it solve?**
2. **How does it work?**
3. **How do I recognize when I should use it?**

The ability to recognize the underlying pattern is often more valuable than memorizing the exact code.
