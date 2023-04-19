# Heap
Heap class represents an abstract heap data structure that stores elements of a certain type `T` which extends the `Comparable` interface. The elements are sorted in a particular order. The class provides abstract methods to insert and delete elements from the heap. It also provides utility methods to access and manipulate the elements in the heap.

## Methods
`abstract void insert(T element)`: Inserts the specified element into the heap.

`abstract T delete()`: Deletes the element at the top of the heap and returns it.

`int getParentIndex(int index)`: Returns the index of the parent of the element at the specified index.

`int getLeftChildIndex()`: Returns the index of the left child of the element at the specified index.

`int getRightChildIndex()`: Returns the index of the right child of the element at the specified index.

`int getSize()`: Returns the number of elements in the instance.

`boolean hasParent()`: Checks if the element at the specified index has a parent.

`boolean hasLeftChild(int index)`: Checks if the element at the specified index has a left child.

`boolean hasRightChild(int index)`: Checks if the element at the specified index has a right child.

`T getParent(int index)`: Returns the parent of the element at the specified index.

`T getLeftChild(int index)`: Returns the left child of the element at the specified index.

`T getRightChild(int index)`: Returns the right child of the element at the specified index.

`String toString()`: Returns a string representation of the heap in the form of a tree.

---

## Max-Heap
The `MaxHeap` class is an implementation of the abstract `Heap` class, where the maximum element is always at the top of the `Heap`

### Example
```java
// Create a new MaxHeap of integers
Heap<Integer> maxHeap = new MaxHeap<>(10);

// Insert elements to the heap
maxHeap.insert(2);
maxHeap.insert(7);
maxHeap.insert(10);

// Prints the max heap
System.out.println(maxHeap); // output: └─ 10 \n     ├─ 2 \n    └─ 7

// Gets the heaps size
int size = maxHeap.getSize();
System.out.println(size); // output: 3

System.out.println(maxHeap.delete()); // output: 10
```

---

## Min-Heap
The `MinHeap` class is an implementation of the abstract `Heap` class, where the minimum element is always at the top of the `Heap`

### Example
```java
// Create a new MaxHeap of integers
Heap<Integer> minHeap = new MinHeap<>(10);

// Insert elements to the heap
minHeap.insert(2);
minHeap.insert(7);
minHeap.insert(10);

// Prints the min heap
System.out.println(minHeap); // output: └─ 2 \n     ├─ 7 \n    └─ 10

// Gets the heaps size
int size = minHeap.getSize();
System.out.println(size); // output: 3

System.out.println(minHeap.delete()); // output: 2
```