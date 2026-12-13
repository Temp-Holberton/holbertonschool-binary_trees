# Binary Trees

Implementation of binary tree data structures, traversals, metrics, and specialized trees in C, compiled with `gcc -Wall -Wextra -Werror -pedantic -std=gnu89` following Betty style. This project covers **18 required tasks** (Tasks 0–17) plus up to **25 optional bonus tasks** as we progress.

## Task 0 — New node

* **Header (`binary_trees.h`):** Defines `struct binary_tree_s` (`binary_tree_t`), `bst_t`, `avl_t`, and `heap_t`, and declares `binary_tree_node`.
* **Implementation (`0-binary_tree_node.c`):** Allocates a new `binary_tree_t` node via `malloc`, sets `n = value` and `parent = parent`, initializes `left` and `right` to `NULL`, and returns the node pointer (or `NULL` on allocation failure).
* **Local test (`0-main.c`):** Optional local test harness (not required in the repository).
