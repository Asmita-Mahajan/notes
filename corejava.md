**Method overriding in Java allows a subclass to redefine a method from its parent class, enabling *runtime polymorphism* (dynamic method dispatch). The JVM decides at runtime which version of the method to execute, based on the actual object type rather than the reference type.**  

---

## 🔑 Key Points of Method Overriding
- **Same signature**: The child class method must have the same name, parameters, and compatible return type as the parent method.  
- **Covariant return type**: The overriding method can return a subtype of the parent’s return type.  
- **Access modifiers**: The child method cannot have a more restrictive access modifier than the parent’s method.  
- **Static, final, private methods**: These cannot be overridden. Static methods are hidden, not overridden.  
- **Runtime polymorphism**: The method executed depends on the actual object type at runtime.  
- **@Override annotation**: Recommended to catch errors like typos or mismatched signatures.  

---

## 📖 Example

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();  // Parent reference, Child object
        a.sound();             // Output: Dog barks
    }
}
```

- **Explanation**: Even though the reference type is `Animal`, the JVM executes `Dog`’s version of `sound()` because the actual object is a `Dog`. This demonstrates **dynamic method dispatch**.  [GeeksForGeeks](https://www.geeksforgeeks.org/java/overriding-in-java/)  [techsustainify.com](https://techsustainify.com/java/java-method-overriding/)  

---

## ⚖️ Rules & Best Practices
- Always use **@Override** for clarity.  
- Use **super.methodName()** if you want to call the parent’s version inside the child’s overridden method.  
- Avoid overriding methods unnecessarily; it should be used to provide **specialized behavior**.  
- Overriding is central to **polymorphism**, making code extensible and flexible.  

---

## 📊 Comparison: Overloading vs Overriding

| Feature | **Overloading** | **Overriding** |
|---------|-----------------------------|-----------------------------|
| Definition | Same method name, different parameters | Same method name, same parameters |
| Binding | Compile-time (static) | Runtime (dynamic) |
| Return type | Can differ | Must be same or covariant |
| Access modifier | Independent | Cannot be more restrictive |
| Purpose | Increases readability, flexibility | Enables polymorphism |

---

## 🚨 Common Pitfalls
- Trying to override **static/final/private methods** → results in errors.  
- Forgetting **@Override** → may lead to silent bugs if the method signature doesn’t match.  
- Misunderstanding **reference vs object type** → remember, the **object type** decides which overridden method runs.  

---

##
**Abstraction in Java is the process of hiding implementation details and exposing only the essential features of an object.** It focuses on *what* an object does rather than *how* it does it. This makes code more modular, flexible, and easier to maintain.  

---

## 🔑 Key Points of Abstraction
- **Definition**: Showing only necessary details to the user and hiding the internal working.  
- **Achieved by**:  
  - **Abstract classes** (using `abstract` keyword).  
  - **Interfaces** (pure abstraction in Java).  
- **Purpose**: Reduce complexity, increase reusability, and enforce contracts.  
- **Partial vs Full abstraction**:  
  - Abstract classes → partial abstraction (can have both abstract and concrete methods).  
  - Interfaces → full abstraction (before Java 8, only abstract methods; later versions allow default and static methods).  

---

## 📖 Example with Abstract Class

```java
abstract class Vehicle {
    abstract void start(); // abstract method (no body)

    void fuelType() {      // concrete method
        System.out.println("Uses petrol or diesel");
    }
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car starts with a key");
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle v = new Car();
        v.start();       // Output: Car starts with a key
        v.fuelType();    // Output: Uses petrol or diesel
    }
}
```

- **Explanation**: `Vehicle` defines the *idea* of starting but doesn’t specify *how*. `Car` provides the actual implementation.  

---

## 📖 Example with Interface

```java
interface Animal {
    void sound(); // abstract method
}

class Dog implements Animal {
    @Override
    public void sound() {
        System.out.println("Dog barks");
    }
}
```

- **Explanation**: The interface `Animal` enforces that all animals must have a `sound()` method, but each class defines it differently.  

---

## 📊 Abstract Class vs Interface

| Feature | **Abstract Class** | **Interface** |
|---------|-----------------------------|-----------------------------|
| Methods | Abstract + concrete | Abstract (default/static allowed since Java 8) |
| Inheritance | Single (extends) | Multiple (implements) |
| Variables | Can have instance variables | Only `public static final` constants |
| Use case | When classes share common code | When enforcing a contract across unrelated classes |

---

## 🚀 Real-world Analogy
Think of **abstraction** like driving a car:  
- You know *what* the steering wheel does (turns the car).  
- You don’t need to know *how* the steering mechanism works internally.  

---

##
**In Spring Boot, abstraction is achieved through frameworks like Spring Data, Spring MVC, and Spring Security, which hide complex implementation details and let developers focus on business logic.** You interact with simple interfaces or annotations, while Spring Boot handles the underlying boilerplate code, configuration, and runtime behavior.  

---

## 🔑 How Abstraction Works in Spring Boot

- **Data Access Abstraction**  
  - Spring Data JPA provides repository interfaces (`JpaRepository`, `CrudRepository`) so you can perform CRUD operations without writing SQL or JDBC code.  
  - Example:  
    ```java
    public interface UserRepository extends JpaRepository<User, Long> {}
    ```  
    Here, you don’t implement anything — Spring Boot generates the implementation at runtime.  

- **Service Layer Abstraction**  
  - You define interfaces for services, and Spring injects implementations using **Dependency Injection**.  
  - This promotes **loose coupling** and makes testing easier.  

- **Configuration Abstraction**  
  - Externalized properties (`application.yml` or `application.properties`) hide environment-specific details.  
  - **Spring Profiles** allow switching between dev, test, and prod configurations seamlessly.  

- **Web Layer Abstraction**  
  - Spring MVC abstracts HTTP handling with annotations like `@RestController`, `@RequestMapping`.  
  - You don’t need to manually parse requests or build responses — Spring handles it.  

- **Security Abstraction**  
  - Spring Security abstracts authentication and authorization.  
  - You configure rules declaratively, while Spring manages filters, sessions, and encryption.  

---

## 📖 Example: Repository Abstraction

```java
public interface GenericRepository<T> {
    T findById(Long id);
    List<T> findAll();
    T save(T entity);
    void delete(T entity);
}

public interface UserRepository extends GenericRepository<User> {
    // Custom methods specific to User
}
```

- **Explanation**: You define the contract (`GenericRepository`), and Spring Data JPA provides the actual implementation. This is **abstraction in action** — you focus on *what* you want, not *how* it’s done.   [learnteachmaster.org](https://www.learnteachmaster.org/post/leveraging-spring-boot-s-abstraction-capabilities)  

---

## 📊 Benefits of Abstraction in Spring Boot

| Feature | Benefit |
|---------|---------|
| **Less boilerplate** | Focus on business logic, not plumbing |
| **Loose coupling** | Swap implementations easily |
| **Testability** | Mock interfaces for unit testing |
| **Maintainability** | Clear separation of concerns |
| **Scalability** | Easier to extend with new modules |

---

## 🚀 Real-World Analogy
Using Spring Boot abstraction is like **ordering food at a restaurant**:  
- You specify *what* you want (e.g., “Paneer Butter Masala”).  
- You don’t worry about *how* it’s cooked — the chef (Spring Boot framework) handles the details.  

---

**The JVM (Java Virtual Machine) divides memory into several runtime areas to efficiently execute Java programs. The most important regions are the Heap, Stack, Method Area (Metaspace in modern JVMs), PC Registers, and Native Method Stacks. Together, they enable object storage, method execution, and garbage collection.**  

---

## 🧩 JVM Memory Areas

### **Method Area / Metaspace**
- Stores **class-level data**: metadata, static variables, method definitions.  
- Shared across all threads.  
- In modern JVMs (Java 8+), replaced by **Metaspace**, which uses native memory.  

### **Heap**
- Stores **objects and instance variables**.  
- Shared by all threads.  
- Managed by the **Garbage Collector**, which reclaims memory from unused objects.  
- Divided into **Young Generation** (new objects, short-lived) and **Old Generation** (long-lived objects).  

### **JVM Stack**
- Each thread has its own stack.  
- Stores **method frames**, local variables, and partial results.  
- Memory is released automatically when a method call ends.  
- Thread-safe since each thread has its own stack.  

### **PC Register**
- Each thread has a **Program Counter Register**.  
- Stores the address of the currently executing JVM instruction.  

### **Native Method Stack**
- Used when Java interacts with **native libraries** (e.g., C/C++ via JNI).  
- Stores native method information.  

---

## 📊 JVM Memory Areas Overview

| **Memory Area** | **Scope** | **Stores** | **Cleared By** |
|-----------------|-----------|------------|----------------|
| **Method Area** | Shared | Class metadata, static vars | JVM shutdown |
| **Heap** | Shared | Objects, arrays | Garbage Collector |
| **Stack** | Per-thread | Method frames, locals | Auto on method return |
| **PC Register** | Per-thread | Current instruction address | JVM managed |
| **Native Method Stack** | Per-thread | Native method frames | Auto |

---

## 📖 Example Demonstration

```java
class Geeks {
    static int v = 100;   // Stored in Method Area
    int i = 10;           // Stored in Heap

    public void display() {
        int s = 20;       // Stored in Stack
        System.out.println(v);
        System.out.println(s);
    }
}

public class Main {
    public static void main(String[] args) {
        Geeks g = new Geeks(); // Object stored in Heap
        g.display();
    }
}
```

- **Static variable `v` → Method Area**  
- **Instance variable `i` → Heap**  
- **Local variable `s` → Stack**  

---

## 🚨 Key Insights
- **Garbage Collection** only works on the **Heap**, not on Stack or Metaspace.  
- **OutOfMemoryError** can occur in Heap or Metaspace if memory is exhausted.  
- **StackOverflowError** occurs when recursive calls exceed stack size.  

##
Let’s break down the **JVM, JRE, and JDK** — three core components of the Java ecosystem that often confuse beginners but are essential to understand.  

---

## 🧩 Components Explained

### **JVM (Java Virtual Machine)**
- It’s the **engine** that runs Java bytecode.  
- Provides a runtime environment for executing Java programs.  
- Responsible for **memory management**, **garbage collection**, and **platform independence**.  
- Converts bytecode into machine code specific to the operating system.  

---

### **JRE (Java Runtime Environment)**
- It’s the **package required to run Java applications**.  
- Contains the **JVM + libraries + other components** needed for execution.  
- Does **not** include development tools like compilers.  
- Suitable for end-users who just want to run Java programs.  

---

### **JDK (Java Development Kit)**
- It’s the **full toolkit for developers**.  
- Contains **JRE + development tools** (compiler `javac`, debugger, JavaDoc, etc.).  
- Required for writing, compiling, and running Java programs.  
- Platform-dependent (different JDKs for Windows, Linux, macOS).  

---

## 📊 Comparison Table

| Feature | **JVM** | **JRE** | **JDK** |
|---------|---------------------------------|---------------------------------|---------------------------------|
| Purpose | Executes bytecode | Provides environment to run Java apps | Provides tools to develop + run Java apps |
| Contains | Execution engine | JVM + libraries | JRE + compiler + tools |
| User | Runtime execution | End-user (run programs) | Developer (write + compile) |
| Platform | Platform-independent | Platform-dependent | Platform-dependent |

---

## 📖 Example Workflow
1. You write code in `HelloWorld.java`.  
2. **JDK** compiles it → `javac HelloWorld.java` → produces `HelloWorld.class` (bytecode).  
3. **JRE** provides the environment to run it.  
4. **JVM** executes the bytecode → translates into machine code → prints output.  

---

## 🚀 Real-World Analogy
- **JDK** = Kitchen (tools to cook).  
- **JRE** = Prepared meal (ready to eat).  
- **JVM** = Chef (actually cooks the meal).  

##

**Exception Handling in Java** is a mechanism that allows you to detect and respond to runtime errors gracefully, rather than letting the program crash. It separates error-handling code from regular logic, improving readability and reliability.  

---

## ⚙️ Core Concepts

- **Exception**: An event that disrupts normal program flow (e.g., `ArithmeticException`, `NullPointerException`).  
- **Throwable hierarchy**:  
  - `Throwable` → superclass of all errors and exceptions.  
  - `Error` → serious issues (e.g., `OutOfMemoryError`) not meant to be handled.  
  - `Exception` → recoverable problems.  
  - `RuntimeException` → unchecked exceptions (e.g., `NullPointerException`).  

---

## 🧩 Keywords in Exception Handling

| Keyword | Purpose |
|----------|----------|
| **try** | Contains code that might throw an exception |
| **catch** | Handles the exception |
| **finally** | Executes code regardless of exception (cleanup) |
| **throw** | Used to explicitly throw an exception |
| **throws** | Declares exceptions a method might throw |

---

## 📖 Example

```java
public class Example {
    public static void main(String[] args) {
        try {
            int result = 10 / 0; // ArithmeticException
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero!");
        } finally {
            System.out.println("Execution completed.");
        }
    }
}
```

**Output:**
```
Cannot divide by zero!
Execution completed.
```

- `try` block detects the error.  
- `catch` block handles it.  
- `finally` block runs regardless of success or failure.  

---

## 🧠 Types of Exceptions

| Type | Description | Example |
|------|--------------|----------|
| **Checked Exception** | Checked at compile time | `IOException`, `SQLException` |
| **Unchecked Exception** | Occurs at runtime | `NullPointerException`, `ArrayIndexOutOfBoundsException` |
| **Error** | Serious system issues | `OutOfMemoryError`, `StackOverflowError` |

---

## ✅ Best Practices
- Catch **specific exceptions**, not generic `Exception`.  
- Always **log exceptions** with context.  
- Use **custom exceptions** for domain-specific errors.  
- Avoid **empty catch blocks**.  
- Use **try-with-resources** for automatic resource management.  

---

## 🚀 Real-World Analogy
Think of exception handling like **seatbelts in a car** — you can’t prevent every accident, but you can minimize damage when something goes wrong.  

---
##

## Stream API?


## Stream API Deep Dive  
**Stream Flow • Intermediate Ops • Terminal Ops • Parallel Streams**

> Powerful. Expressive. Parallel. That’s Streams in Java.

---

## 📘 What is Stream API?
Stream API (Java 8) processes collections of objects in a **declarative, functional, pipeline-oriented** way.  
- Simplifies bulk operations  
- Improves readability  
- Supports parallelism  

---

## 🎯 Why Do We Need Streams?
- Reduce boilerplate code  
- Easy to read and maintain  
- Enable parallel processing  
- Better performance on large data  
- Support functional programming  

**Real-World Impact**  
- Faster data processing  
- Cleaner business logic  
- Ideal for multi-core machines  
- Improved developer productivity  
- Foundation of modern Java apps  

---

## 🔎 Where Is It Used?
- Data filtering & transformation  
- Analytics & reporting  
- Search & aggregation  
- Event processing  
- Microservices & APIs  

**Good Practice**  
- Use streams for bulk operations  
- Prefer immutability and stateless functions  

---

## 1️⃣ Stream Flow
Streams follow a pipeline:  
**Source → Intermediate Operations → Terminal Operation**

- **Source**: Collection, Array, I/O, Generator  
- **Intermediate Operations**: `filter()`, `map()`, `flatMap()`, `distinct()`, `sorted()`, `peek()`, `limit()`, `skip()`  
- **Terminal Operations**: `collect()`, `forEach()`, `reduce()`, `count()`, `findFirst()`, `findAny()`  

> Intermediate ops return a new Stream.  
> Terminal ops trigger execution.  

---

## 2️⃣ Intermediate Operations
Transform a stream into another stream.  
- **Lazy execution**: evaluated only when terminal op is called.  

Examples:  
- `filter(Predicate)` → filters elements  
- `map(Function)` → transforms each element  
- `flatMap(Function)` → flattens streams  
- `distinct()` → removes duplicates  
- `sorted()` → sorts elements  
- `peek(Consumer)` → debug action  
- `limit(n)` → restricts elements  
- `skip(n)` → skips elements  

```java
List<String> result = stream
    .filter(s -> s.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```

---

## 3️⃣ Terminal Operations
Produce a result or side-effect.  
- `forEach(Consumer)`  
- `collect(Collector)`  
- `reduce(BinaryOperator)`  
- `count()`  
- `min(Comparator)` / `max(Comparator)`  
- `anyMatch(Predicate)` / `allMatch(Predicate)` / `noneMatch(Predicate)`  
- `findFirst()` / `findAny()`  

```java
long count = names.stream()
    .filter(n -> n.startsWith("A"))
    .count();
```

---

## 4️⃣ Parallel Streams
Split data and process using multiple threads.  

**How It Works**  
- Data split into chunks  
- Each chunk processed in parallel  
- Results combined  

```java
List<Integer> numbers =
    IntStream.range(1, 1_000_000)
        .parallel()
        .filter(n -> n % 2 == 0)
        .map(n -> n * n)
        .reduce(0, Integer::sum);
```

**When to Use**: Large datasets, CPU-intensive tasks, independent ops  
**When Not to Use**: Small datasets, I/O-bound ops, stateful ops  

---

## 🔄 Stream Pipeline Visualization
```text
List<Integer> [1,2,3,4,5,6,7,8,9,10]
        ↓ filter(n -> n % 2 == 0)
[2,4,6,8,10]
        ↓ map(n -> n * n)
[4,16,36,64,100]
        ↓ collect(toList())
[4,16,36,64,100]
```

---

## 📚 Stream Source Types
- **Collection**: List, Set, Queue  
- **Array**: `Arrays.stream()`  
- **Stream.of()**: direct values  
- **generate()**: `Stream.generate()`  
- **iterate()**: `Stream.iterate()`  
- **Files.lines()**: read file lines  

---

## 💤 Laziness in Streams
- No terminal op → nothing executes ❌  
- Terminal op → pipeline executes ✅  

---

## ⚡ Spliterator (Internal)
Splits data for parallel processing.  
Examples: `ArrayList`, `HashSet`, `HashMap KeySet`  

---

## 🛠 Practical Examples
**Filter + Map + Collect**
```java
List<String> names = Arrays.asList("John","Alice","Bob","Albert","Adam");
List<String> result = names.stream()
    .filter(n -> n.startsWith("A"))
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```
Output: `[ADAM, ALBERT, ALICE]`

**Reduce**
```java
List<Integer> numbers = Arrays.asList(1,2,3,4,5);
int sum = numbers.stream().reduce(0, (a,b) -> a+b);
```
Output: `15`

**Parallel Stream**
```java
long count = LongStream.rangeClosed(1, 10_000_000)
    .parallel()
    .filter(n -> n % 2 == 0)
    .count();
```

---

## ❌ Common Mistakes
- Forgetting terminal op  
- Modifying source inside stream  
- Using parallel stream on small data  
- Stateful lambda in parallel streams  
- Relying on encounter order in parallel streams  

---

## ✅ Best Practices  
- Prefer streams for bulk ops  
- Use meaningful method references  
- Keep lambdas small & focused  
- Prefer immutable data  
- Use parallel streams wisely  
- Profile before parallelizing  

---

## 💡 Pro Tips
- Use `map()` instead of loops  
- Use `collect()` for immutable results  
- Leverage method references  
- Use `peek()` for debugging only  
- Combine Streams + Optional  
- Measure performance  

---

## 🎤 Interview Corner
1. What is Stream API?  
2. Difference between Stream and Collection?  
3. What are intermediate and terminal operations?  
4. How does parallel stream work internally?  
5. When should we use parallel stream?  

---

## 🔄 Quick Revision
- Source → Intermediate Ops → Terminal Op  
- Intermediate → Lazy, returns Stream  
- Terminal → Triggers execution, returns result/side-effect  
- Parallel Stream → Split, Process, Combine  

---

## 🌍 Real-World Use Cases  
- Data filtering & transformation  
- Analytics & dashboards  
- Log processing  
- Search & aggregation  
- ETL pipelines  
- High-performance batch processing  

---

**Day 19 of #30DaysOfJavaMastery**  
*Santosh Patidar — Java Backend Developer | Spring Boot | Microservices | Backend Development | System Design & Full Stack Software Engineering Learning*


---
