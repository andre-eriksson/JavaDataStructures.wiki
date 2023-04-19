# Array
The `Array` class is an implementation of the `AbstractArray` class that uses a plain fixed array to store elements. The type of elements stored in the array is specified using a generic type parameter, denoted by the letter `E`.

The `Array` class provides methods for adding, removing, and accessing elements in the array. It also includes methods for checking if the array contains a specific element and for finding the index of the first occurrence of an element in the array.

## Methods
Some important methods provided by the Array class are:

`toArray()`: Returns an array containing all the elements in the instance in proper sequence.

`add(E element)`: Appends the specified element to the end of the instance.

`set(int index, E element)`: Replaces the element at the specified position in the instance with the specified element.

`removeElement(E element)`: Removes the first occurrence of the specified element from the instance, if it is present.

`remove(int index)`: Removes the element at the specified position in the instance.

`getSize()`: Returns the number of elements in the instance.

`clear()`: Removes all the elements from the instance.

## Example
```java
// Creates an Integer Array with the capacity of 5
Array<Integer> myArray = new Array<>(5);

// Add some elements to the array
myArray.add(10);
myArray.add(20);
myArray.add(30);

// Replace the element at index 1 with 25
myArray.set(1, 25);

// Remove the element at index 2
myArray.remove(2);

// Check if the array contains the value 10
boolean contains10 = myArray.contains(10);

// Gets the element at index 0
int element = myArray.get(0);

// Prints out the variables and the size and contents of the array
System.out.println(contains10); // true
System.out.println(element); // 10
System.out.println("Array size: " + myArray.getSize()); // Array size: 2
System.out.println("Array: " + myArray); // Array contents: Array size = 2, capacity = 5 \n [10, 25]
```