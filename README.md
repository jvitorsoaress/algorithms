<div align="center">

# Algorithms

**My coding challenge solutions, study notes on data structures and algorithms, and hand-written implementations of the classics.**

[![Last commit](https://img.shields.io/github/last-commit/jvitorsoaress/algorithms)](https://github.com/jvitorsoaress/algorithms/commits/main)
![Status](https://img.shields.io/badge/status-active-success)

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
[![Beecrowd](https://img.shields.io/badge/Beecrowd-solutions-2D3E50)](https://judge.beecrowd.com/)
[![LeetCode](https://img.shields.io/badge/LeetCode-solutions-FFA116?logo=leetcode&logoColor=black)](https://leetcode.com/)
[![HackerRank](https://img.shields.io/badge/HackerRank-solutions-00EA64?logo=hackerrank&logoColor=black)](https://www.hackerrank.com/)

[Overview](#overview) •
[Structure](#repository-structure) •
[Getting Started](#getting-started) •
[Conventions](#conventions) •
[Roadmap](#roadmap)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Where to Start](#where-to-start)
- [Getting Started](#getting-started)
- [Conventions](#conventions)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)

---

## Overview

**Problem**: solutions scattered across online judges are hard to review later, and theory read once is soon forgotten.

**Solution**: one repository that holds three things:

1. **Concepts**: notes on complexity, data structures and problem-solving patterns, written to come back to.
2. **Implementations**: data structures and algorithms written by hand, from scratch, without relying on the standard library.
3. **Challenges**: solutions to problems from online judges, organized by platform and category.

**Out of scope**: this is not a library. The code is written to learn and to review, not to be imported.

---

## Repository Structure

```text
.
├── concepts/                    # Theory notes (Markdown)
│   ├── algorithms-and-patterns.md   # Complexity, techniques, patterns, learning order
│   └── data-structures.md           # Catalog of data structures and their costs
├── implementations/             # Written by hand, from scratch
│   ├── data-structures/             # Arrays, linked lists, stacks, trees...
│   └── algorithms/                  # Sorting, searching, graphs, DP...
├── challenges/                  # Online judge solutions
│   ├── beecrowd/                    # beginner · ad-hoc · algorithms · data-structures
│   ├── leetcode/                    # easy · medium · hard
│   └── hackerrank/                  # algorithms · data-structures
└── README.md
```

Each top-level folder has its own `README.md` that works as an index:

| Folder | What you find there |
|---|---|
| [`concepts/`](concepts/) | What each note covers and how to read them |
| [`implementations/`](implementations/) | Checklist of what has been implemented, linked to the theory |
| [`challenges/`](challenges/) | Solved problems per platform, with links to the statements |

---

## Where to Start

| If you want to... | Go to |
|---|---|
| Review a concept (Big O, two pointers, DP...) | [`concepts/algorithms-and-patterns.md`](concepts/algorithms-and-patterns.md) |
| Compare data structures and their costs | [`concepts/data-structures.md`](concepts/data-structures.md) |
| Find which pattern solves a type of problem | [Problem-Solving Patterns](concepts/algorithms-and-patterns.md#39-problem-solving-patterns) |
| Follow a study order | [Suggested Learning Order](concepts/algorithms-and-patterns.md#40-suggested-learning-order) |
| See a hand-written implementation | [`implementations/`](implementations/) |
| Find the solution to a specific problem | [`challenges/`](challenges/) |

---

## Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| g++ (GCC) or clang++ | C++17 support |
| Git | 2.40+ |

### Compile and run a file

Every `.cpp` file is a standalone program with its own `main`, reading from `stdin` and writing to `stdout`, the way online judges run them.

```bash
git clone https://github.com/jvitorsoaress/algorithms.git
cd algorithms

g++ -std=c++17 -Wall -O2 challenges/beecrowd/beginner/1001-extremely-basic.cpp -o solution
echo "10 9" | ./solution        # X = 19
```

To test with a longer input, save it to a file and redirect it: `./solution < input.txt`.

---

## Conventions

| Item | Rule | Example |
|---|---|---|
| Folder and file names | lowercase, words separated by `-`, no spaces | `data-structures/` |
| Challenge files | `<problem-id>-<problem-title>.cpp` | `1002-area-of-a-circle.cpp` |
| LeetCode files | same rule, using the problem number | `0001-two-sum.cpp` |
| Implementation files | name of the structure or algorithm | `linked-list.cpp`, `merge-sort.cpp` |
| Empty category folders | keep a `.gitkeep` until the first solution arrives | |

When a new solution is added, add a line to the platform table in [`challenges/README.md`](challenges/README.md).

---

## Roadmap

- [x] Notes on complexity, patterns and data structures
- [x] Beecrowd: first beginner problems
- [ ] Implement by hand the structures and algorithms in the [`implementations/`](implementations/) checklist
- [ ] LeetCode: follow the [NeetCode roadmap](https://neetcode.io/roadmap)
- [ ] HackerRank: algorithms and data structures tracks
- [ ] Add time and space complexity as a comment at the top of each solution

---

## Contributing

This is a personal study repository, but suggestions are welcome. If you know a better approach to one of the problems, open an issue explaining it.

> Solutions may vary in complexity and efficiency: some problems are used to explore different approaches.

---

## Author

**João Vitor Soares**

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/jvitorsoaress)
