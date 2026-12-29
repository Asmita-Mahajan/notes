# Java `throws` Keyword: Checked vs. Unchecked Exceptions

The `throws` keyword in Java can be used with both **checked** and **unchecked** exceptions, though it is primarily used for checked exceptions.

---

## 1. Checked Exceptions

The Java compiler enforces the **Catch-or-Declare** rule for checked exceptions. You are forced to either:
* Handle the exception using a `try-catch` block, or
* Declare it in the method signature using the `throws` keyword.

### Example
```java
import java.io.IOException;

public void readFile() throws IOException {
    // Code that may throw IOException
}
```
> **Note:** `IOException` is a checked exception, so using `throws` here (or handling it with `try-catch`) is mandatory for compilation.

---

## 2. Unchecked Exceptions

You *can* declare unchecked exceptions (subclasses of `RuntimeException`) using `throws`, but it is **not mandatory** because the compiler does not check for them.

### Example
```java
public int divide(int a, int b) throws ArithmeticException {
    return a / b;
}
```
> **Note:** `ArithmeticException` is an unchecked exception (`RuntimeException` subclass), so using `throws` here is strictly optional and mainly serves as documentation.

---

## 💡 Interview Answer Summary

> "The `throws` keyword can be used for both checked and unchecked exceptions. However, it is primarily used for checked exceptions because the Java compiler requires them to be either caught or declared using `throws`. Unchecked exceptions do not require declaration, making `throws` optional for them."

# What is Try-with-Resources?

**Try-with-resources** is a feature introduced in **Java 7** that automatically closes resources after they are used.

A resource is any object that needs to be closed after use, such as:

- `FileInputStream`
- `FileOutputStream`
- `BufferedReader`
- `Scanner`
- Database connections (`Connection`, `Statement`, `ResultSet`)

---

# Before Java 7

You had to close resources manually in a `finally` block:

```java
BufferedReader br = null;

try {
    br = new BufferedReader(new FileReader("test.txt"));
    System.out.println(br.readLine());
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (br != null) {
        br.close();
    }
}
```

### Problems

- More code
- Easy to forget closing resources
- Can cause resource leaks

---

# Using Try-with-Resources

```java
try (BufferedReader br =
         new BufferedReader(new FileReader("test.txt"))) {

    System.out.println(br.readLine());

} catch (IOException e) {
    e.printStackTrace();
}
```

The JVM automatically calls:

```java
br.close();
```

when the `try` block finishes, even if an exception occurs.

---

# Multiple Resources

You can declare multiple resources separated by semicolons:

```java
try (
    FileInputStream fis = new FileInputStream("input.txt");
    FileOutputStream fos = new FileOutputStream("output.txt")
) {
    // use resources
}
```

Resources are closed in **reverse order**:

1. `fos.close()`
2. `fis.close()`

---

# Requirement

The resource must implement the **AutoCloseable** interface.

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

Many Java classes like `Scanner`, `BufferedReader`, and JDBC classes already implement it.

---

# Interview Answer

Try-with-resources is a Java 7 feature that allows resources such as files, streams, scanners, and database connections to be declared inside the `try` statement. Any resource implementing `AutoCloseable` is automatically closed when execution leaves the `try` block, reducing boilerplate code and preventing resource leaks.

### Common Interview Follow-up

**Q: In what order are multiple resources closed?**

**Answer:** Resources are closed in **reverse order of their declaration**.


# Can we have a try block without catch or finally? If yes, in what scenario?

 **only in the case of a try-with-resources statement.**



In Java, a `try` block must be followed by at least one of:

- `catch`
- `finally`

Otherwise, it results in a compilation error.

## Invalid Example

```java
try {
    int a = 10 / 0;
}
```

### Compiler Error

```text
'try' without 'catch', 'finally' or resource declarations
```

---

# One Exception: Try-with-Resources

A `try` block can exist **without `catch` and `finally`** if it is a **try-with-resources** statement.

## Valid Example

```java
try (BufferedReader br =
         new BufferedReader(new FileReader("test.txt"))) {

    System.out.println(br.readLine());
}
```

### Why is this Allowed?

Java automatically closes the resource (`br`) when the block finishes.

The compiler internally generates code similar to a `finally` block that calls:

```java
br.close();
```

---

# Combining with `catch` and `finally`

A try-with-resources statement can also be used with `catch` and/or `finally`:

```java
try (BufferedReader br =
         new BufferedReader(new FileReader("test.txt"))) {

    System.out.println(br.readLine());

} catch (IOException e) {
    e.printStackTrace();
}
```

---

# Interview Answer

A normal `try` block cannot exist without either `catch` or `finally`. The only exception is a **try-with-resources** statement introduced in Java 7, where resources are automatically closed, so explicit `catch` or `finally` blocks are optional.

# call stack
In Java (and programming in general), the **call stack** is a fundamental LIFO (Last-In, First-Out) data structure managed by the Java Virtual Machine (JVM) that tracks active method executions for each thread.

Whenever a method is invoked, a new frame is "pushed" onto the stack. When the method completes or throws an exception, its frame is "popped" off the stack.

---

## 1. What a Stack Frame Contains

Every frame on the call stack represents a single method execution and holds:

* **Local Variables:** Arguments passed to the method and variables declared inside it.
* **Operand Stack:** Workspace for evaluating intermediate mathematical or logical expressions.
* **Frame Data / Constant Pool Reference:** References to method return values and exception handling information.

---

## 2. Call Stack in Action

Consider the following execution chain:

```java
public class CallStackDemo {
    public static void main(String[] args) {
        methodA();
    }

    public static void methodA() {
        methodB();
    }

    public static void methodB() {
        int result = 10 / 0; // Throws ArithmeticException
    }
}
```

In programming and exception handling, **propagate** and **wrap** refer to two different ways a method handles an error it receives from deeper in the code execution path.

---

## 1. What is Propagating an Exception?

**Propagating** (also called *bubbling up* or *passing through*) means letting an exception pass directly up the call stack to the calling method without altering or handling it locally.

* **How it works:** The current method chooses not to handle the error. Instead, it declares or allows the exception to pass through so the caller must deal with it.
* **Analogy:** A developer receives an issue report from a tester, realizes it is a network infrastructure problem, and forwards the exact report directly to the DevOps team without altering it.

```java
// Propagating an exception directly
public void readFile(String filePath) throws IOException {
    // If FileInputStream throws IOException, readFile does NOT catch it.
    // It passes (propagates) directly up to whoever called readFile().
    FileInputStream file = new FileInputStream(filePath); 
}