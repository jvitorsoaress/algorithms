# Implementations

Data structures and algorithms written by hand, from scratch, to understand how they work inside. The standard library is used only for I/O and for comparing results.

Each file is a standalone program: the implementation plus a small `main` that exercises it.

```bash
g++ -std=c++17 -Wall implementations/data-structures/arrays.cpp -o run && ./run
```

## Checklist

Mark an item when its file exists. Theory for each one is in [`../concepts/`](../concepts/).

### Data structures — [`data-structures/`](data-structures/)

- [ ] Dynamic array — [`arrays.cpp`](data-structures/arrays.cpp) *(in progress)*
- [ ] Singly and doubly linked list
- [ ] Stack
- [ ] Queue and circular buffer
- [ ] Deque
- [ ] Hash table
- [ ] Binary search tree
- [ ] Heap / priority queue
- [ ] Trie
- [ ] Graph (adjacency list and matrix)
- [ ] Disjoint set union (union-find)
- [ ] Segment tree
- [ ] Fenwick tree
- [ ] LRU cache

### Algorithms — [`algorithms/`](algorithms/)

- [ ] Binary search (lower bound, upper bound, search on answer)
- [ ] Bubble, selection and insertion sort
- [ ] Merge sort
- [ ] Quick sort and quick select
- [ ] Heap sort
- [ ] Counting sort and radix sort
- [ ] DFS and BFS
- [ ] Topological sort
- [ ] Dijkstra
- [ ] Bellman-Ford
- [ ] Kadane's algorithm
- [ ] KMP
- [ ] GCD / LCM and sieve of Eratosthenes

## File template

```cpp
// <Name>
// Time:  <operation>: O(...)
// Space: O(...)
// Notes: <link to the section in concepts/>

#include <iostream>

// implementation

int main() {
    // small usage example / sanity checks
    return 0;
}
```
