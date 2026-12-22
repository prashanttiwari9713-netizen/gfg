## 01. Method Overloading

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/method-overloading-in-java/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given five numbers a, b, c (integers) and x, y (floating-point numbers), complete Calculator class with three methods named sum:sum(int a, int b): Takes two integer parameters and returns their sum as an int.sum(int a, int b, int c): Takes three integer parameters and returns their sum as an int.sum(double x, double y): Takes two double-precision floating-point parameters and returns their sum as a double.Note: The driver code handles input reading, invokes all three overloaded methods on an instance of Calculator, and prints the results in order.Example:Input: a = 5, b = 10, c = 3, x = 15.5, y = 3.5

#### Examples

##### Example 1

- **Explanation:** sum(5, 10) returns 5 + 10 = 15 sum(5, 10, 3) returns 5 + 10 + 3 = 18 sum(15.5, 3.5) returns 15.5 + 3.5 = 19.0

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 13:59:50
- **Status:** Correct
- **Marks:** 2

```java
class Calculator {

    int sum(int a, int b) {
        return a + b;
    }

    int sum(int a, int b, int c) {
        return a + b + c;
    }

    double sum(double x, double y) {
        return x + y;
    }
}
```

*Generated on: 22/12/2026, 14:47:54*