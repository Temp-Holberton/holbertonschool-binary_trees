# Binary Trees

Implementation of binary tree data structures, traversals, metrics, and specialized trees in C, compiled with `gcc -Wall -Wextra -Werror -pedantic -std=gnu89` following Betty style. This project covers **18 required tasks** (Tasks 0–17) plus up to **25 optional bonus tasks** as we progress.

## Task 0 — New node

* **Header (`binary_trees.h`):** Defines `struct binary_tree_s` (`binary_tree_t`), `bst_t`, `avl_t`, and `heap_t`, and declares `binary_tree_node`.
* **Implementation (`0-binary_tree_node.c`):** Allocates a new `binary_tree_t` node via `malloc`, sets `n = value` and `parent = parent`, initializes `left` and `right` to `NULL`, and returns the node pointer (or `NULL` on allocation failure).
* **Local test (`0-main.c`):** Optional local test harness (not required in the repository).

## Task 1 — Insert left

* **Header (`binary_trees.h`):** Adds prototype for `binary_tree_insert_left`.
* **Implementation (`1-binary_tree_insert_left.c`):** Inserts a new left-child under `parent`, shifting any previous left-child down to `new_node->left` and updating its `parent` pointer.
* **Local test (`1-main.c`):** Optional local test harness (not required in the repository).

## Task 2 — Insert right

* **Header (`binary_trees.h`):** Adds prototype for `binary_tree_insert_right`.
* **Implementation (`2-binary_tree_insert_right.c`):** Inserts a new right-child under `parent`, shifting any previous right-child down to `new_node->right` and updating its `parent` pointer.
* **Local test (`2-main.c`):** Optional local test harness (not required in the repository).

## Task 3 — Delete

* **Header (`binary_trees.h`):** Adds prototype for `binary_tree_delete`.
* **Implementation (`3-binary_tree_delete.c`):** Recursively frees a binary tree in post-order (`left`, then `right`, then current node) and safely handles a `NULL` root.
* **Local test (`3-main.c`):** Optional local test harness (not required in the repository).

## Task 4 — Is leaf

* **Header (`binary_trees.h`):** Adds prototype for `binary_tree_is_leaf`.
* **Implementation (`4-binary_tree_is_leaf.c`):** Checks whether a given node has neither a left nor a right child, returning `1` for leaves and `0` for non-leaves or `NULL`.
* **Local test (`4-main.c`):** Optional local test harness (not required in the repository).
