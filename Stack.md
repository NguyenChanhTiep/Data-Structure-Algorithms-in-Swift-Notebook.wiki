# Stack
```swift
public struct Stack<Element> {

    private var storage: [Element] = []

    public init() { }

    public init(_ elements: [Element]) {
        storage = elements
    }

    public mutating func push(_ element: Element) {
        storage.append(element)
    }

    @discardableResult
    public mutating func pop() -> Element? {
        return storage.popLast()
    }

    public func peek() -> Element? {
        return storage.last
    }

    public var isEmpty: Bool {
        peek() == nil
    }
}

extension Stack: ExpressibleByArrayLiteral {

    public init(arrayLiteral elements: Element...) {
        storage = elements
    }
}
```

Apply to:
* Navigation, push, pop
* Quote ""
* Back/Forward stacks on browsers
* Undo/Redo stacks in Excel or Word
