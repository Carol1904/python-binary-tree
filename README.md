# Python Binary Tree

A clean Python implementation of a Binary Search Tree (BST) featuring recursive insertion and the three classic depth-first tree traversal algorithms: Pre-order, In-order, and Post-order.

## Features

- **`Node` Class**: Represents each node in the tree with `data`, `left`, and `right` pointers.
- **`BinaryTree` Class**:
  - `isEmpty()`: Checks whether the tree has no nodes.
  - `insert(data)` & `insertRecursive(currentNode, newNode)`: Recursively inserts values into the binary search tree (smaller values to the left, larger values to the right).
  - `preOrder(node)`: Traverses the tree in **Root → Left → Right** order.
  - `inOrder(node)`: Traverses the tree in **Left → Root → Right** order (outputs values in ascending order).
  - `postOrder(node)`: Traverses the tree in **Left → Right → Root** order.

## Project Structure

```text
python-binary-tree/
├── Atividade_Arvore.py
└── README.md
How to Run
Make sure you have Python 3 installed.

Clone this repository:

Bash
git clone [https://github.com/Carol1904/python-binary-tree.git](https://github.com/Carol1904/python-binary-tree.git)
cd python-binary-tree
Run the script:

Bash
python Atividade_Arvore.py
Example Output
Inserting the values 8, 3, 10, 1, 6, 14 produces the following traversal outputs:

Plaintext
Pre-order traversal:
8 3 1 6 10 14 

In-order traversal:
1 3 6 8 10 14 

Post-order traversal:
1 6 3 14 10 8
