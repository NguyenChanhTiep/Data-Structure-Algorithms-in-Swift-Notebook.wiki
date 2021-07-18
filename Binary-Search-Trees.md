# Binary Search Trees

A binary search tree, or BST, is a data structure that facilitates fast lookup, insert and removal operations. Consider the following decision tree where picking a side forfeits all the possibilities of the other side, cutting the problem in half.
Binary Search Trees

![Screen Shot 2021-07-18 at 11 16 39 AM](https://user-images.githubusercontent.com/34368022/126055497-ef0df05f-4a52-4815-8be2-082e7f9eee62.png)

Specifically, a binary search tree imposes two rules on the binary tree you saw in the previous chapter
- The value of a left child must be less than the value of its parent.
- Consequently, the value of a right child must be greater than or equal to the value of its parent.

Binary search trees use this property to save you from performing unnecessary checking. As a result, lookup, insert and removal have an average time complexity of O(log n), which is considerably faster than linear data structures such as arrays and linked lists.


# Case study: array vs. BST
To illustrate the power of using a BST, you’ll look at some common operations and compare the performance of arrays against the binary search tree.

Consider the following two collections:
![Screen Shot 2021-07-18 at 11 22 05 AM](https://user-images.githubusercontent.com/34368022/126055611-ebb1c098-d237-4d85-bfe7-434002affd71.png)

**Lookup**



