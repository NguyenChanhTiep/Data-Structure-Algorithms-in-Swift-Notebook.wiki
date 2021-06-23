![ehlo](https://assets.alexandria.raywenderlich.com/books/alg/images/03e731917c96a3836d7144b50f15027052d4816e63ee0190be8e232d4ff00cfc/original.png)


```swift
public class TreeNode<T> {
    public var value: T
    public var children: [TreeNode] = []

    public init(_ value: T) {
        self.value = value
    }

    public func add(_ child: TreeNode) {
        children.append(child)
    }
}

extension TreeNode {
    public func forEachDepthFirst(visit: (TreeNode)->Void) {
        visit(self)
        children.forEach {
            $0.forEachDepthFirst(visit: visit)
        }
    }

    public func forEachLevelOrder(visit: (TreeNode) -> Void) {
        visit(self)
        var queue = Queue<TreeNode>()
        children.forEach { queue.enqueue($0) }
        while let node = queue.dequeue() {
            visit(node)
            node.children.forEach { queue.enqueue($0) }
        }
    }
}

extension TreeNode where T: Equatable {

    public func search(_ value: T) -> TreeNode? {
        var result: TreeNode?
        forEachLevelOrder { (node) in
            if node.value == value {
                result = node
            }
        }
        return result
    }
}
```

- Trees share some similarities to linked lists, but, whereas linked-list nodes may only link to one successor node, a tree node can link to many child nodes.
- Every tree node, except for the root node, has exactly one parent node.
- A root node has no parent nodes.
- Leaf nodes have no child nodes.
- Be comfortable with the tree terminology such as **parent**, **child**, **leaf** and **root**. Many of these terms are common tongue for fellow programmers and will be used to help explain other tree structures.
- Traversals, such as depth-first and level-order traversals, aren’t specific to the general tree. They work on other trees as well, although their implementation will be slightly different based on how the tree is structured.