## Linked List
The `LinkedList` class is a data structure that stores elements of a certain type `E` in a linked list format. It allows for dynamic resizing and provides efficient insertions and deletions at any point in the list.

----

### Node
A private static nested class that represents a single node in the `LinkedList`. It has an element of type `E` and a reference to the next node in the list.

## Methods

`add(E element)`: A method that adds a new element to the end of the LinkedList.

`addFirst(E element)`: A method that adds a new element to the beginning of the LinkedList.

`set(int index, E element)`: A method that sets the value of an element at a specified index in the LinkedList.

`remove(int index)`: A method that removes an element at a specified index from the LinkedList.

`get(int index)`: A method that returns the element at a specified index in the LinkedList.

`contains(E element)`: A method that checks if a specified element is present in the LinkedList.

`clear()`: A method that removes all elements from the LinkedList.

`toString()`: A method that returns a string representation of the LinkedList.

## Example
```java
// Creates a new LinkedList of integers
LinkedList<Integer> list = new LinkedList<>();

// Adding elements to the list
list.add(5);
list.add(10);
list.add(15);

// Prints the list
System.out.println(list); // output: [5, 10, 15]

// Gets the element at index 1
int element = list.get(1);
System.out.println(element); // output: 10

// Removes the element at index 2
list.remove(2);
System.out.println(list); // output: [5, 10]

// Check if the list contains the element 5
boolean contains = list.contains(5);
System.out.println(contains); // output: true

// Sets the value of the element at index 1 to 20
list.set(1, 20);
System.out.println(list); // output: [5, 20]
```