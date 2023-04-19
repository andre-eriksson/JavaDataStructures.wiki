# Pair
The `Pair` class is a data structure that stores two elements; a key represented by `K` and a value `V` as a pair. Both sides of the `Pair` can be modified after initialization.

## Methods

`setLeft(K leftSide)`: Updates the left-side of the `Pair` to a new value

`setRight(V rightSide)`: Updates the right-side of the `Pair` to a new value

`K getLeft()`: Gets the key of the left side

`V getRight()` Gets the value of the right side

`Object[] toArray()`: Converts the pair to an array

## Example
```java
// Create a new Pair with the left-side as a String and the right-side as an Integer
Pair<String, Integer> pair = new Pair<>(null, null);

// Prints the empty pair
System.out.println(pair); // output: Pair(null, null)

// Set both sides of the pair
pair.setLeft("Health");
pair.setRight(100);

// Prints the updated pair
System.out.println(pair); // output: Pair(Health, 100)

// Updates the right side
pair.setRight(pair.getRight() - 20);

// Prints the Pair as an array
System.out.println(Arrays.toString(pair.toArray())); // output: [Health, 80]
```