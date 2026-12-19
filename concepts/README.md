# Concepts

Study notes, written to be reviewed before solving problems or implementing something by hand.

| Note | Covers |
|---|---|
| [`algorithms-and-patterns.md`](algorithms-and-patterns.md) | Complexity analysis, techniques (two pointers, sliding window, binary search, recursion, backtracking), sorting, graphs, DP, greedy, math and bit tricks, a map from problem type to pattern and a suggested learning order |
| [`data-structures.md`](data-structures.md) | Catalog of data structures, from arrays to advanced ones (segment tree, Fenwick tree, bloom filter, LRU cache...), with the cost of their operations |

## How to read them

1. Start with [Complexity Analysis](algorithms-and-patterns.md#1-complexity-analysis): every other note uses Big O.
2. Follow the [Suggested Learning Order](algorithms-and-patterns.md#40-suggested-learning-order).
3. For each topic, read the note, implement it in [`../implementations/`](../implementations/), then solve problems in [`../challenges/`](../challenges/).
4. When a problem looks unfamiliar, check [Problem-Solving Patterns](algorithms-and-patterns.md#39-problem-solving-patterns) to find which technique fits.

GitHub shows an outline of every Markdown file (the list icon at the top of the file): use it to jump between sections.

## Adding a note

- One topic per file when a subject grows too big for the existing notes (e.g. `dynamic-programming.md`).
- Lowercase names separated by `-`.
- Add the file to the table above.
