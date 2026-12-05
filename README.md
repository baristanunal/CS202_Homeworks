# CS 202 Fundamental Structures of Computer Science II: homeworks

C++ homeworks on sorting, binary search trees, heaps and priority queues.

Bilkent University, Spring 2022. Individual work.

| Homework | What it does | Report |
|---|---|---|
| [HW 1: Sorting performance](HW1_SortingPerformance) | Implements insertion, selection, bubble, merge and quick sort, counts key comparisons and data moves, and times them on random, almost-sorted and almost-unsorted arrays | [PDF](HW1_SortingPerformance/cs202_hw1_report.pdf) |
| [HW 2: Binary search trees](HW2_BSTAnalysis) | Pointer-based BST with size and parent pointers per node, height, node counts and other operations | [PDF](HW2_BSTAnalysis/cs202_hw2_question1.pdf) |
| [HW 3: Priority-queue simulation](HW3_PriorityQueue) | Heap-based priority queue that simulates computers serving requests (highest priority first, earlier request on ties, lowest-id free computer takes it) and finds the minimum number of computers that keeps the average waiting time under a given limit | [PDF](HW3_PriorityQueue/hw3_answers.pdf) |

## Running

HW 1 builds with CMake; HW 2 and HW 3 have a `makefile` in their `src` folder:

```bash
cd HW3_PriorityQueue/src
make
./my_hw3_prog log.txt <max-average-waiting-time-ms>
```
