# algorithms

## Algorithms & Advanced Data Structures

Generics, recursion, Big-O, sorting, hashing, BSTs, heaps, graphs, MST, greedy, D&C, and P vs NP.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/algorithms/#lecture-notes](https://qradiomics.com/courses/algorithms/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 392 / 592 (Fall 2019, Spring 2020, Spring 2021)*


### Module 1 — Analysis & Recursion

| Chapter | What you learn |
|---|---|
| [Foundations & Generics](Chapter01_Foundations_and_Generics.ipynb) | ADTs, `Generic[T]`, custom iterators |
| [Recursion & Big-O](Chapter02_Recursion_and_Complexity.ipynb) | Memoization, asymptotic growth plots |

### Module 2 — Linear & Associative Structures

| Chapter | What you learn |
|---|---|
| [Linear Data Structures](Chapter03_Linear_Data_Structures.ipynb) | Singly linked list, bracket stack, FIFO `deque` |
| [Hash Tables, BST & Heaps](Chapter05_HashTables_BST_Heaps.ipynb) | Separate chaining, BST in-order, `heapq` |

### Module 3 — Sorting & Design Paradigms

| Chapter | What you learn |
|---|---|
| [Searching & Sorting](Chapter04_Searching_and_Sorting.ipynb) | Binary search, Merge Sort, Quick Sort timing |
| [Greedy & Divide and Conquer](Chapter08_Greedy_and_Divide_Conquer.ipynb) | Activity selection, coin counterexample, max subarray |

### Module 4 — Graphs & Complexity Classes

| Chapter | What you learn |
|---|---|
| [Graphs & Dijkstra](Chapter06_Graphs_and_Dijkstra.ipynb) | BFS, DFS, non-negative shortest paths |
| [Minimum Spanning Trees](Chapter07_Minimum_Spanning_Tree.ipynb) | Kruskal's algorithm & Union-Find |
| [Complexity Classes (P vs. NP)](Chapter09_Complexity_Classes.ipynb) | Exact TSP vs. nearest-neighbor heuristic |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Foundations & Generics | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter01_Foundations_and_Generics.ipynb) |
| Module 1: Recursion & Big-O | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter02_Recursion_and_Complexity.ipynb) |
| Module 2: Linear Data Structures | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter03_Linear_Data_Structures.ipynb) |
| Module 2: Hash Tables, BST & Heaps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter05_HashTables_BST_Heaps.ipynb) |
| Module 3: Searching & Sorting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter04_Searching_and_Sorting.ipynb) |
| Module 3: Greedy & Divide and Conquer | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter08_Greedy_and_Divide_Conquer.ipynb) |
| Module 4: Graphs & Dijkstra | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter06_Graphs_and_Dijkstra.ipynb) |
| Module 4: Minimum Spanning Trees | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter07_Minimum_Spanning_Tree.ipynb) |
| Module 4: Complexity Classes (P vs. NP) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/algorithms/blob/main/Chapter09_Complexity_Classes.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/algorithms.git
cd algorithms
pip install -r requirements.txt
jupyter lab
```
