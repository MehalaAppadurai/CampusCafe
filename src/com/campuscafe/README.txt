# Campus Cafe Inventory Management

Project Overview

This is a Java console-based application developed to manage the inventory of Campus Cafe.
It allows users to add products, display available products, calculate stock value, calculate average price, restock products, and duplicate existing products.

# Project Structure

# Features

- Add products with name, price, and quantity.
- Display all available products.
- Calculate the total stock value.
- Calculate the average product price.
- Restock an existing product.
- Duplicate a product using a copy constructor.
- Count the total number of Product objects using a static variable.

# Warmup.java

**My prediction before running the program:**

7
5.0
No idea
Two
Three

**Actual output:**

7 5.0 -126
Two
Three


**Explanation:**

The output was  converting `7.9` to an integer removes the decimal part, resulting in `7`.
 Casting `130` to a byte gives `-126` because a byte can store values only from -128 to 127.
 The switch statement prints both "Two" and "Three" because there is no `break` statement after case 2.

## Assignment Questions

### 1. What did you predict for Warmup.java, and what did it actually print? Explain the lines that surprised you.

My prediction was 7 5,0 Two Three.
The actual output was `7 5.0 -126`, followed by `Two` and `Three`.
The surprising parts were the byte conversion, which resulted in -126.
The switch statement, which continued executing the next case because there was no `break`.

### 2. What is the difference between the static variable totalProducts and the instance variable name?

The static variable `totalProducts` belongs to the Product class , shared by all Product objects
. The instance variable `name` is different for each object created using product class

### 3. What does the copy constructor do, and why does changing p2.name not change p1.name?

A copy constructor creates a new Product object by copying the name, price, and quantity from an existing Product object.
 When we change `p2.name`, it does not affect `p1.name` because each object will have different instance variable name.

### 4. Why does Java force you to write (int) average when converting a double to an int, and what happens to the decimal part?

Java requires an explicit cast `(int)` because converting a `double` to an `int` may lose information.
The decimal part is discarded, and the value is truncated towards zero rather than rounded.

## How to Run

1. Open the project in IntelliJ IDEA.
2. Run `Warmup.java` to check the warm-up output.
3. Run `Main.java` to start the Campus Cafe Inventory application.

## Testing

The application was tested for the following scenarios:

- Adding valid and invalid products.
- Displaying products when the inventory is empty and when products are available.
- Calculating total stock value and average price.
- Restocking products.
- Duplicating products.
- Checking the product count.
- Exiting the application.

The complete console test session is available in `output.txt`.
