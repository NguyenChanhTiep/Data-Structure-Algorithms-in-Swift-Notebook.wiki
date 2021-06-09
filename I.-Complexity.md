# Complexity: Big O
Nói đến thời gian thực hiện và sử dụng bộ nhớ của một tác vụ, có tăng lên khi dữ liệu đầu vào tăng lên hay không.
## Time Complexity (Thời gian thực thi thuật toán)
### Constant time: O(1)
Khi dữ liệu đầu vào thay đổi, thì thời gian thực hiện vẫn là như nhau
```swift
func checkFirst(names: [String]) {
  if let first = names.first {
    print(first)
  } else {
    print("no names")
  }
}
```
### Linear time: O(n)
Thời gian thực hiện sẽ tăng lên theo số lần dữ liệu đầu vào tăng lên.
```swift
func printNames(names: [String]) {
  for name in names {
    print(name)
  }
}
```
### Quadratic time: O(n²)
Thời gian thực hiện có tỉ lệ bình phương với kích thước đầu vào
```swift
func printNames(names: [String]) {
  for _ in names {
    for name in names {
      print(name)
    }
  }
}
```
```
Một mảng với 10 phần tử sẽ print ra 100 lần = 10²
Một mảng với 11 phần tử sẽ print ra 121 lần = 11²
```
### Logarithmic time: O(log n)
Với một mãng đã sort, cách chi để tìm ra một số có tồn tại nhanh nhất?

Cách bình thường để kiểm tra một số có tồn tại hay không
```swift
let numbers = [1, 3, 56, 66, 68, 80, 99, 105, 450]

func naiveContains(_ value: Int, in array: [Int]) -> Bool {
  for element in array {
    if element == value {
      return true
    }
  }
  
  return false
}
```

Cách chia đôi mảng ra để kiểm tra
```swift
func naiveContains(_ value: Int, in array: [Int]) -> Bool {
  guard !array.isEmpty else { return false }
  let middleIndex = array.count / 2

  if value <= array[middleIndex] {
    for index in 0...middleIndex {
      if array[index] == value {
        return true
      } 
    }
  } else {
    for index in middleIndex..<array.count {
      if array[index] == value {
        return true
      } 
    }
  }
  
  return false
}
```
Bằng cách chia đôi mãng ra để tính toán, thời gian thực thi thuật toán sẽ tăng nhưng với tốc độ chậm, nếu dữ liệu đầu vào tăng lên
### Quasilinear time: O(n log n)
## Space Complexity (Bộ nhớ sử dụng để thực thi thuật toán)
Hãy xem xét bài toàn, cho đầu vào là một mảng, hay sort, sau đó print tất cả các giá trị ra

Cách thứ nhất:
```swift
func printSorted(_ array: [Int]) {
  let sorted = array.sorted()
  for element in sorted {
    print(element)
  }
}
```

Cách thứ hai:
```swift
func printSorted(_ array: [Int]) {
  guard !array.isEmpty else { return }

  var currentCount = 0
  var minValue = Int.min

  for value in array {
    if value == minValue {
      print(value)
      currentCount += 1
    }
  }

  while currentCount < array.count {
    var currentValue = array.max()!
    
    for value in array {
      if value < currentValue && value > minValue {
        currentValue = value
      }
    }

    var printCount = 0
    for value in array {
      if value == currentValue {
        print(value)
        currentCount += 1
      }
    }
    minValue = currentValue
  }
}
```
Về thời gian thực thi của 2 thuật toán trên gần như là như nhau. Nhưng cách thứ 2 không sử dụng thêm bộ nhớ để tạo và lưu trữ mảng đã sort