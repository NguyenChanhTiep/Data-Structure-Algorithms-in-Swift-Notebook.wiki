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

### Lookup
There’s only one way to do element lookups for an unsorted array. You need to check every element in the array from the start:

![Screen Shot 2021-07-18 at 11 32 33 AM](https://user-images.githubusercontent.com/34368022/126055800-e1d8f6e7-aa5c-42ea-81e0-d89e947c56f8.png)

That’s why array.contains(_:) is an O(n) operation.

This is not the case for binary search trees:

![Screen Shot 2021-07-18 at 11 31 27 AM](https://user-images.githubusercontent.com/34368022/126055783-c18cd030-59e6-422c-88e6-b9c5a39b2da7.png)

Every time the search algorithm visits a node in the BST, it can safely make these two assumptions:
- If the search value is less than the current value, it must be in the left subtree.
- If the search value value is greater than the current value, it must be in the right subtree.

By leveraging the rules of the BST, you can avoid unnecessary checks and cut the search space in half every time you make a decision. That’s why element lookup in a BST is an O(log n) operation.
