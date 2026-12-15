# Binary Trees

## Description
This project is an introduction to binary trees in C.
It covers creating nodes, inserting, deleting, traversing,
and measuring binary trees (height, depth, size, leaves, balance).

## Learning Objectives
- What is a binary tree
- The difference between a binary tree and a Binary Search Tree
- The possible gain in time complexity compared to linked lists
- The depth, height and size of a binary tree
- The different traversal methods (pre-order, in-order, post-order)
- What is a complete, full, perfect and balanced binary tree

## Requirements
- Ubuntu 20.04 LTS
- gcc with `-Wall -Werror -Wextra -pedantic -std=gnu89`
- Betty coding style
- No global variables
- No more than 5 functions per file

## Data Structure
```c
struct binary_tree_s
{
	int n;
	struct binary_tree_s *parent;
	struct binary_tree_s *left;
	struct binary_tree_s *right;
};

typedef struct binary_tree_s binary_tree_t;
```

## Files
| File | Description |
|------|-------------|
| `binary_trees.h` | Header file with structs and prototypes |
| `0-binary_tree_node.c` | Creates a binary tree node |
| `1-binary_tree_insert_left.c` | Inserts a node as the left-child of another node |
| `2-binary_tree_insert_right.c` | Inserts a node as the right-child of another node |
| `3-binary_tree_delete.c` | Deletes an entire binary tree |
| `4-binary_tree_is_leaf.c` | Checks if a node is a leaf |
| `5-binary_tree_is_root.c` | Checks if a node is a root |
| `6-binary_tree_preorder.c` | Goes through a tree using pre-order traversal |
| `7-binary_tree_inorder.c` | Goes through a tree using in-order traversal |
| `8-binary_tree_postorder.c` | Goes through a tree using post-order traversal |
| `9-binary_tree_height.c` | Measures the height of a binary tree |

## Compilation
```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 binary_tree_print.c 0-main.c 0-binary_tree_node.c -o 0-node
```

## Authors
- Lamar Al-Rusaini - [@iscopel](https://github.com/iscopel)
