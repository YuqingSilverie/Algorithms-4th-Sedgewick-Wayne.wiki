# 3.3 Balanced Search Tree
##### Question: (T/F) Consider inserting N keys in ascending order into an initially empty red-black BST. Then, each insertion triggers at most 1 rotation (left or right).

Answer is True, explanation: Each insert performs 1 left rotation and no right rotations, except when N is one less than a power of 2 (in which case it performs no rotations).

WHY? when we have the right node with red right child, we have to do left rotate and then right rotate! P438