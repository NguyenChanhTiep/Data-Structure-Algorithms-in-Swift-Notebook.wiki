# Queue

```swift
public protocol Queue {
    associatedtype Element
    mutating func enqueue(_ element: Element) -> Bool
    mutating func dequeue() -> Element?
    var isEmpty: Bool { get }
    var peek: Element? { get }
}
```
The protocol describes the core operations for a queue:
- enqueue: Insert an element at the back of the queue. Returns true if the operation was successful.
- dequeue: Remove the element at the front of the queue and return it.
- isEmpty: Check if the queue is empty.
- peek: Return the element at the front of the queue without removing it.

Notice that the queue only cares about removal from the front and insertion at the back. You don’t really need to know what the contents are in between. If you did, you would probably just use an array.
## Implement Queue
### Array-based implementation
```swift
public struct QueueArray<T>: Queue {

    private var array: [T] = []

    init() {}

    public mutating func enqueue(_ element: T) -> Bool {
        array.append(element)
        return true
    }

    public mutating func dequeue() -> T? {
        array.removeFirst()
    }

    public var isEmpty: Bool {
        array.isEmpty
    }

    public var peek: T? {
        array.first
    }
}
```
| Operations       | Average case | Worst case |
| :--------------: | :----------: | :--------: |
| enqueue          | O(1)         | O(n)       |
| dequeue          | O(n)         | O(n)       |
| Space Complexity | O(n)         | O(n)       |

### Doubly linked list implementation
- A doubly linked list is simply a linked list in which nodes also contain a reference to the previous node.

``` swift
public class Node<T> {
  public var value: T
  public var next: Node<T>?
  public var previous: Node<T>?
  
  public init(value: T) {
    self.value = value
  }
}

public class DoublyLinkedList<T> {
  
  private var head: Node<T>?
  private var tail: Node<T>?
  
  public init() { }
  
  public var isEmpty: Bool {
    head == nil
  }
  
  public var first: Node<T>? {
    head
  }
  
  public func append(_ value: T) {
    let newNode = Node(value: value)
    
    guard let tailNode = tail else {
      head = newNode
      tail = newNode
      return
    }
    
    newNode.previous = tailNode
    tailNode.next = newNode
    tail = newNode
  }
  
  public func remove(_ node: Node<T>) -> T {
    let prev = node.previous
    let next = node.next
    
    if let prev = prev {
      prev.next = next
    } else {
      head = next
    }
    
    next?.previous = prev
    
    if next == nil {
      tail = prev
    }
    
    node.previous = nil
    node.next = nil
    
    return node.value
  }
}
```

``` swift
public class QueueLinkedList<T>: Queue {

    private var list = DoublyLinkedList<T>()

    init() {}

    public func enqueue(_ element: T) -> Bool {
        list.append(element)
        return true
    }

    public func dequeue() -> T? {
        guard !list.isEmpty, let element = list.first else {
            return nil
        }
        return list.remove(element)
    }

    public var isEmpty: Bool {
        list.isEmpty
    }

    public var peek: T? {
        list.first?.value
    }
}
```

| Operations       | Average case | Worst case |
| :--------------: | :----------: | :--------: |
| enqueue          | O(1)         | O(1)       |
| dequeue          | O(1)         | O(1)       |
| Space Complexity | O(n)         | O(n)       |

Strengths:
- reduced it to a constant operation, O(1)

Weakness:
- Each element has to have extra storage for the forward and back reference. Moreover, every time you create a new element, it requires a relatively expensive dynamic allocation. By contrast QueueArray does bulk allocation, which is faster.


### Ring buffer implementation
- A ring buffer, also known as a **circular buffer**, is a fixed-size array. This data structure strategically wraps around to the beginning when there are no more items to remove at the end.

```swift
public struct RingBuffer<T> {
  
  private var array: [T?]
  private var readIndex = 0
  private var writeIndex = 0
  
  public init(count: Int) {
    array = Array<T?>(repeating: nil, count: count)
  }
  
  public var first: T? {
    array[readIndex]
  }
  
  public mutating func write(_ element: T) -> Bool {
    if !isFull {
      array[writeIndex % array.count] = element
      writeIndex += 1
      return true
    } else {
      return false
    }
  }
  
  public mutating func read() -> T? {
    if !isEmpty {
      let element = array[readIndex % array.count]
      readIndex += 1
      return element
    } else {
      return nil
    }
  }
  
  private var availableSpaceForReading: Int {
    writeIndex - readIndex
  }
  
  public var isEmpty: Bool {
    availableSpaceForReading == 0
  }
  
  private var availableSpaceForWriting: Int {
    array.count - availableSpaceForReading
  }
  
  public var isFull: Bool {
    availableSpaceForWriting == 0
  }
}
```
```swift
public struct QueueRingBuffer<T>: Queue {

    private var ringBuffer: RingBuffer<T>

    public init(count: Int) {
        ringBuffer = RingBuffer<T>(count: count)
    }

    public mutating func enqueue(_ element: T) -> Bool {
        ringBuffer.write(element)
    }

    public mutating func dequeue() -> T? {
        ringBuffer.read()
    }

    public var isEmpty: Bool {
        ringBuffer.isEmpty
    }

    public var peek: T? {
        ringBuffer.first
    }
}
```

| Operations       | Average case | Worst case |
| :--------------: | :----------: | :--------: |
| enqueue          | O(1)         | O(1)       |
| dequeue          | O(1)         | O(1)       |
| Space Complexity | O(n)         | O(n)       |

The ring-buffer-based queue has the same time complexity for enqueue and dequeue as the linked-list implementation. 

The only difference is the space complexity. The ring buffer has a fixed size, which means that enqueue can fail.

### Double-stack implementation
- The idea behind using two stacks is simple. Whenever you enqueue an element, it goes in the right stack.
- When you need to dequeue an element, you reverse the right stack and place it in the left stack so that you can retrieve the elements using FIFO order.

```swift
public struct QueueStack<T>: Queue {

    private var leftStack: [T] = []
    private var rightStack: [T] = []

    init() {}

    public mutating func enqueue(_ element: T) -> Bool {
        rightStack.append(element)
        return true
    }

    public mutating func dequeue() -> T? {
        if leftStack.isEmpty {
            leftStack = rightStack.reversed()
            rightStack.removeAll()
        }
        return leftStack.popLast()
    }

    public var isEmpty: Bool {
        leftStack.isEmpty && rightStack.isEmpty
    }

    public var peek: T? {
        !leftStack.isEmpty ? leftStack.last : rightStack.first
    }
}
```

| Operations       | Average case | Worst case |
| :--------------: | :----------: | :--------: |
| enqueue          | O(1)         | O(n)       |
| dequeue          | O(1)         | O(n)       |
| Space Complexity | O(n)         | O(n)       |

Note:
- Worst case performance is O(n) when the right queue needs to be reversed or runs out of capacity. Running out of capacity doesn’t happen very often thanks to the fact that Swift doubles it every time it happens.
- Finally, it beats the linked list in terms of spacial locality. This is because array elements are next to each other in memory blocks. So a large number of elements will be loaded in a cache on first access. Even though arrays require O(n), for simple copy operations it is a very fast O(n) happening close to memory bandwidth.
- A linked list wherein the elements aren’t in contiguous blocks of memory. This non-locality could lead to more cache misses, which will increase access time.
## Overall
- Queue takes a **FIFO** strategy, an element added first must also be removed first.
- **Enqueue** inserts an element to the back of the queue.
- **Dequeue** removes the element at the front of the queue.
- Elements in an array are laid out in contiguous memory blocks, whereas elements in a linked list are more scattered with potential for cache misses.
- Ring-buffer-queue based implementation is good for queues with a fixed size.
- Compared to other data structures, leveraging two stacks improves the dequeue(_:) time complexity to amortized O(1) operation.
- Double-stack implementation beats out Linked-list in terms of spacial locality.

## Example:
In Real-life:
- A car wash
- A ticket line
- An escalator

In computing:
- Request network buffer (limit request in a time)
- Send messages
- Printer queue 
 