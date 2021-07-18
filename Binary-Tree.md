# Binary Tree
A binary tree is a tree in which each node has at most two children, often referred to as the left and right children:
![Screen Shot 2021-07-18 at 10 30 54 AM](https://user-images.githubusercontent.com/34368022/126054733-440a1464-58ce-4ce9-930b-0f66e004f8c0.png)

# Implement
```swift
public class BinaryNode<Element> {

  public var value: Element
  public var leftChild: BinaryNode?
  public var rightChild: BinaryNode?

  public init(value: Element) {
    self.value = value
  }
}
```
## Traversal algorithms
### In-order traversal
In-order traversal visits the nodes of a binary tree in the following order, starting from the root node:
1. If the current node has a left child, recursively visit this child first.
2. Then visit the node itself.
3. If the current node has a right child, recursively visit this child.

![Screen Shot 2021-07-18 at 10 40 31 AM](https://user-images.githubusercontent.com/34368022/126054915-744aeee7-3c4b-49b0-98be-fc0d17f34c8a.png)

`0 1 5 7 8 9 `

``` swift
extension BinaryNode {

  public func traverseInOrder(visit: (Element) -> Void) {
    leftChild?.traverseInOrder(visit: visit)
    visit(value)
    rightChild?.traverseInOrder(visit: visit)
  }
}
```
### Pre-order traversal
Pre-order traversal always visits the current node first, then recursively visits the left and right child:

![Screen Shot 2021-07-18 at 10 43 21 AM](https://user-images.githubusercontent.com/34368022/126054956-4aa1fcc6-7d11-42bd-b686-1df73ac71526.png)

`7 1 0 5 9 8`

``` swift
public func traversePreOrder(visit: (Element) -> Void) {
  visit(value)
  leftChild?.traversePreOrder(visit: visit)
  rightChild?.traversePreOrder(visit: visit)
}
```

### Post-order traversal
- Post-order traversal only visits the current node after the left and right child have been visited recursively.
- In other words, given any node, you’ll visit its children before visiting itself. An interesting consequence of this is that the root node is always visited last.

![Screen Shot 2021-07-18 at 10 46 30 AM](https://user-images.githubusercontent.com/34368022/126054988-efdf692a-ed1d-47a3-9fd4-e05df549943a.png)

`0 5 1 8 9 7`

``` swift
public func traversePostOrder(visit: (Element) -> Void) {
  leftChild?.traversePostOrder(visit: visit)
  rightChild?.traversePostOrder(visit: visit)
  visit(value)
}
```

### Key points
* The binary tree is the foundation to some of the most important tree structures. The binary search tree and AVL tree are binary trees that impose restrictions on the insertion/deletion behaviors.
* In-order, pre-order and post-order traversals aren’t just important only for the binary tree; if you’re processing data in any tree, you’ll use these traversals regularly.


