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

### Insertion
The performance benefits for the insertion operation follow a similar story. Assume you want to insert 0 into a collection:

![Screen Shot 2021-07-18 at 11 35 00 AM](https://user-images.githubusercontent.com/34368022/126055841-84d8e40a-cf7a-4b5b-96f4-6f7d52a94bd8.png)

Inserting values into an array is like butting into an existing line: Everyone in the line behind your chosen spot needs to make space for you by shuffling back.

In the above example, zero is inserted in front of the array, causing all other elements to shift backwards by one position. Inserting into an array has a time complexity of O(n).
Insertion into a binary search tree is much more comforting:

![Screen Shot 2021-07-18 at 11 35 37 AM](https://user-images.githubusercontent.com/34368022/126055871-a48073c6-4279-40d2-a5cb-a3e32f224012.png)

By leveraging the rules for the BST, you only needed to make three traversals to find the location for the insertion, and you didn’t have to shuffle all the elements around! Inserting elements in a BST is again an O(log n) operation.
### Removal
Similar to insertion, removing an element in an array also triggers a shuffling of elements

Removing elements is a little more tricky, as there are a few different scenarios you need to handle.

**Case 1: Leaf node**

Removing a leaf node is straightforward; simply detach the leaf node.

![Screen Shot 2021-07-18 at 11 48 12 AM](https://user-images.githubusercontent.com/34368022/126056120-deb291a7-b0f1-4958-a444-bfdc926e2cd8.png)

For non-leaf nodes, however, there are extra steps you must take.

**Case 2: Nodes with one child**

When removing nodes with one child, you’ll need to reconnect that one child with the rest of the tree:

![Screen Shot 2021-07-18 at 11 49 29 AM](https://user-images.githubusercontent.com/34368022/126056135-1b9e0e92-f5c1-4f7a-9bcc-9b144419763f.png)

**Case 3: Nodes with two children**
Assume that you have the following tree and that you want to remove the value 25:

![Screen Shot 2021-07-18 at 11 51 27 AM](https://user-images.githubusercontent.com/34368022/126056169-b5eeb9b0-05c8-478e-9199-3b3cee803450.png)

![Screen Shot 2021-07-18 at 11 52 29 AM](https://user-images.githubusercontent.com/34368022/126056195-ed7bf6a0-91aa-4551-b6c5-42720885aae6.png)

You have two child nodes (12 and 37) to reconnect, but the parent node only has space for one child. To solve this problem, you’ll implement a clever workaround by performing a swap.
When removing a node with two children, replace the node you removed with smallest node in its right subtree. Based on the rules of the BST, this is the leftmost node of the right subtree:

![Screen Shot 2021-07-18 at 11 53 20 AM](https://user-images.githubusercontent.com/34368022/126056214-e111fec4-5708-4f35-a0ab-19d78b792adb.png)

It’s important to note that this produces a valid binary search tree. Because the new node was the smallest node in the right subtree, all nodes in the right subtree will still be greater than or equal to the new node. And because the new node came from the right subtree, all nodes in the left subtree will be less than the new node.
After performing the swap, you can simply remove the value you copied, which is just a leaf node.

![Screen Shot 2021-07-18 at 11 54 10 AM](https://user-images.githubusercontent.com/34368022/126056231-6b8e6827-63e0-4ab0-aaef-3b34fe99d82a.png)

# Implement:
``` swift

public class BinaryNode<Element> {
  
  public var value: Element
  public var leftChild: BinaryNode?
  public var rightChild: BinaryNode?
  
  public init(value: Element) {
    self.value = value
  }
}

extension BinaryNode: CustomStringConvertible {
  
  public var description: String {
    diagram(for: self)
  }
  
  private func diagram(for node: BinaryNode?,
                       _ top: String = "",
                       _ root: String = "",
                       _ bottom: String = "") -> String {
    guard let node = node else {
      return root + "nil\n"
    }
    if node.leftChild == nil && node.rightChild == nil {
      return root + "\(node.value)\n"
    }
    return diagram(for: node.rightChild, top + " ", top + "┌──", top + "│ ")
      + root + "\(node.value)\n"
      + diagram(for: node.leftChild, bottom + "│ ", bottom + "└──", bottom + " ")
  }
}

extension BinaryNode {
  
  public func traverseInOrder(visit: (Element) -> Void) {
    leftChild?.traverseInOrder(visit: visit)
    visit(value)
    rightChild?.traverseInOrder(visit: visit)
  }
  
  public func traversePreOrder(visit: (Element) -> Void) {
    visit(value)
    leftChild?.traversePreOrder(visit: visit)
    rightChild?.traversePreOrder(visit: visit)
  }
  
  public func traversePostOrder(visit: (Element) -> Void) {
    leftChild?.traversePostOrder(visit: visit)
    rightChild?.traversePostOrder(visit: visit)
    visit(value)
  }
}
```

``` swift
public struct BinarySearchTree<Element: Comparable> {
  
  public private(set) var root: BinaryNode<Element>?
  
  public init() {}
}

extension BinarySearchTree: CustomStringConvertible {
  
  public var description: String {
    guard let root = root else { return "empty tree" }
    return String(describing: root)
  }
}

extension BinarySearchTree {
  
  public mutating func insert(_ value: Element) {
    root = insert(from: root, value: value)
  }
  
  private func insert(from node: BinaryNode<Element>?, value: Element) -> BinaryNode<Element> {
    guard let node = node else {
      return BinaryNode(value: value)
    }
    if value < node.value {
      node.leftChild = insert(from: node.leftChild, value: value)
    } else {
      node.rightChild = insert(from: node.rightChild, value: value)
    }
    return node
  }
}

extension BinarySearchTree {
  
  public func contains(_ value: Element) -> Bool {
    var current = root
    while let node = current {
      if node.value == value {
        return true
      }
      if value < node.value {
        current = node.leftChild
      } else {
        current = node.rightChild
      }
    }
    return false
  }
}

private extension BinaryNode {
  
  var min: BinaryNode {
    leftChild?.min ?? self
  }
}

extension BinarySearchTree {
  
  public mutating func remove(_ value: Element) {
    root = remove(node: root, value: value)
  }
  
  private func remove(node: BinaryNode<Element>?, value: Element) -> BinaryNode<Element>? {
    guard let node = node else {
      return nil
    }
    if value == node.value {
      if node.leftChild == nil && node.rightChild == nil {
        return nil
      }
      if node.leftChild == nil {
        return node.rightChild
      }
      if node.rightChild == nil {
        return node.leftChild
      }
      node.value = node.rightChild!.min.value
      node.rightChild = remove(node: node.rightChild, value: node.value)
    } else if value < node.value {
      node.leftChild = remove(node: node.leftChild, value: value)
    } else {
      node.rightChild = remove(node: node.rightChild, value: value)
    }
    return node
  }
}
```

# Unbalanced tree:
That tree looks a bit unbalanced, but it does follow the rules. However, this tree layout has undesirable consequences. When working with trees, you always want to achieve a balanced format:

![Screen Shot 2021-07-18 at 11 43 52 AM](https://user-images.githubusercontent.com/34368022/126056042-34857206-f64b-4be6-8edd-5a0fdc4801de.png)

An unbalanced tree affects performance. If you insert 5 into the unbalanced tree you’ve created, it becomes an O(n) operation:

![Screen Shot 2021-07-18 at 11 44 29 AM](https://user-images.githubusercontent.com/34368022/126056054-3605795a-488e-4a5b-b1fc-a6b23256848b.png)

Solution: **AVL Trees**