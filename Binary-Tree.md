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