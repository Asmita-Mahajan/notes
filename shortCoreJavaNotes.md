# Core Java Interview Notes: Quick Revision

---

## 1. JVM vs. JRE vs. JDK

| Component | Purpose | Contains |
| :--- | :--- | :--- |
| **JVM** | Executes Java bytecode | Class loader, execution engine, GC |
| **JRE** | Runs Java applications | JVM + core libraries + runtime components |
| **JDK** | Develops and runs applications | Runtime + compiler (`javac`) + dev tools |

```text
.java -> javac -> .class (bytecode) -> JVM (interpreter / JIT) -> Native machine code
```

- **JIT (Just-In-Time) compiler:** Compiles hot bytecode paths into native machine code at runtime.
- **JDK tools:** `javac`, `java`, `jar`, `javadoc`, `javap`, `jdb`, `jshell`.
- **Modern Java:** Usually distributed as JDKs or custom `jlink` runtime images rather than standalone JREs.
- **Platform independence (WORA):** Bytecode is portable; JVM implementations are OS-specific. Portability still depends on compatible Java versions, dependencies, and native libraries.
- **Compiled or interpreted?** Both—`javac` compiles to bytecode, and the JVM interprets and/or JIT-compiles it.

---

## 2. JAR Files in Java

A **JAR** (Java Archive) is a ZIP-format bundle of compiled classes, metadata, and resources.

- **Standard JAR:** `.class` files, `META-INF/MANIFEST.MF`, config/resources, and any explicitly shaded/packaged dependencies.
- **Spring Boot Executable JAR:**
  - `BOOT-INF/classes/`: Application classes and resources
  - `BOOT-INF/lib/`: Nested dependency JARs
  - `META-INF/MANIFEST.MF`: `Main-Class` (Spring Boot launcher) and `Start-Class` (application main class)
  - **Commands:** `mvn clean package`, `java -jar app.jar`, `jar tf app.jar`, `jar xf app.jar`
  - **Startup:** Java launcher -> JVM -> Boot Loader -> `main()` -> Spring context -> Embedded server
- **JAR vs. WAR:** Executable JARs bundle embedded servers (standard for Spring Boot); WARs traditionally target external servlet containers like Tomcat.

---

## 3. Java Is Pass-by-Value

Java always passes copies of argument values:
- **Primitives:** Copy of the value (`change(a)` does not modify caller's `int a`).
- **References:** Copy of the object reference. Mutating fields through `e.name = "Rahul"` affects the shared object; reassigning `e = new Employee()` does **not** rebind the caller's variable.

| Operation | Caller Affected? |
| :--- | :--- |
| Modify primitive parameter | No |
| Modify object field via parameter | Yes |
| Reassign object / `String` parameter | No |

---

## 4. `final` Keyword in Java

| Usage | Meaning |
| :--- | :--- |
| `final int x` | Cannot reassign value |
| `final Employee e` | Cannot reassign reference |
| `final` parameter | Cannot reassign parameter inside method |
| `final` method | Cannot override |
| `final` class | Cannot extend |

- A `final` reference does **not** make an object or collection immutable.
- Does not alter pass-by-value semantics or method signatures/overloading/overriding.

---

## 5. Why Is Java `main()` `void`?

Unlike C's `int main()`, Java's runtime manages process termination. Use `System.exit(0)` for normal exit requests or `System.exit(1)` for error exits; uncaught exceptions generally produce a non-zero exit status.

---

## 6. Wrapper Classes, Autoboxing, and Integer Cache
### In Java, **wrapper classes** convert primitive data types into objects. 
| Primitive | Wrapper | Primitive | Wrapper |
| :--- | :--- | :--- | :--- |
| `int` | `Integer` | `long` | `Long` |
| `char` | `Character` | `short` | `Short` |
| `boolean` | `Boolean` | `byte` | `Byte` |
| `double` | `Double` | `float` | `Float` |

- **Why wrappers:** Collections/generics, `null` support, parsing/utilities.
- **Autoboxing / Unboxing:** `Integer.valueOf(a)` and `a.intValue()`. Unboxing `null` throws `NullPointerException`.
- **Integer Cache:** Default `-128` to `127` (upper bound may be tunable). `Integer.valueOf(100) == Integer.valueOf(100)` is `true`; `200` is typically `false` with `==` and `true` with `.equals()`.
- **Other caches:** `Byte` (all), `Short`/`Long` (`-128..127`), `Character` (`0..127`), `Boolean` (`TRUE`/`FALSE`), `Float`/`Double` (no standard cache).
- Avoid `new Integer(...)` (deprecated for removal, bypasses cache). Prefer `.equals()` or `Objects.equals()`.

---

## 7. Why Is `String` Immutable?

Once created, a `String`'s contents cannot change (`s.concat(" World")` returns a new `String`).

1. **String Pool:** Safe sharing of literals.
2. **Security:** Prevents unexpected mutation of shared paths/configs.
3. **Thread Safety:** Safe concurrent reads (shared *references* still need synchronization/visibility).
4. **HashCode Caching:** Stable `HashMap` keys.
5. **Class Loading:** Consistent class names.

Implemented via `final class String`, encapsulated storage (modern Java uses `private final byte[] value;`), and non-mutating APIs.

| Feature | `String` | `StringBuilder` | `StringBuffer` |
| :--- | :--- | :--- | :--- |
| Mutable | No | Yes | Yes |
| Thread-safe operations | Immutable | No | Yes (`synchronized`) |
| Best use | Fixed text, keys | Single-threaded edits | Synchronized mutable text |

---

## 8. Static vs. Instance Variables and Methods

### Variables

| Aspect | Instance | Static |
| :--- | :--- | :--- |
| Scope | Per object | Per class (shared) |
| Access | Object reference | Class name (preferred) |
| Initialization | Object creation | Class initialization |

### Methods

| Aspect | Instance Method | Static Method |
| :--- | :--- | :--- |
| Invocation | Object required | Class name (no instance needed) |
| Direct instance access | Yes | No (needs object ref) |
| Direct static access | Yes | Yes |
| `this` / `super` | Allowed | Not allowed |
| Polymorphism | Overriding | Method hiding |
| Overloading | Supported | Supported |

---

## 9. Compile-Time vs. Runtime Errors

| Aspect | Compile-Time Error | Runtime Error |
| :--- | :--- | :--- |
| Detected by | `javac` | JVM / runtime |
| Blocks build | Yes | No (compiles) |
| Examples | Type mismatch, missing semicolon, unhandled checked exception | `NullPointerException`, `ArithmeticException`, `NoSuchElementException` |

- `try-catch` cannot catch compile-time errors.
- **Checked vs. unchecked:** Checked exceptions require catch/declare; unchecked do not.
- **`Error` vs. `Exception`:** `Error` (e.g., `OutOfMemoryError`, `StackOverflowError`) represents severe JVM conditions generally not recovered in-app.
- **Spring Boot:** Returning `String` from an `Employee` endpoint fails compilation; calling `Optional.get()` on empty fails at runtime.

---

## 10. Why `BigDecimal` Instead of `double` for Money?

Binary floating-point cannot represent many decimals exactly (`0.1 + 0.2` -> `0.30000000000000004`).

- Construct with `new BigDecimal("100.50")` or `BigDecimal.valueOf(20.25)`—avoid `new BigDecimal(0.1)`.
- Immutable; use `add()`, `subtract()`, `multiply()`, `divide(b, 2, RoundingMode.HALF_UP)`, and `setScale(2, RoundingMode.HALF_UP)`.
- `equals()` checks value **and** scale (`10.0` vs `10.00` -> `false`); `compareTo()` checks numerical value (`0`).

---

## 11. Java vs. JavaScript

| Dimension | Java | JavaScript |
| :--- | :--- | :--- |
| Typing | Statically typed | Dynamically typed |
| Runtime | JVM (bytecode) | JS engines (e.g., V8) |
| OOP | Class-based | Prototype-based (with class syntax) |
| Concurrency | Multithreading | Event loop + workers |
| Stack role | Spring Boot / Hibernate backend | React / Node.js frontend & APIs |

---

## 12. Local Variables vs. Fields

- **Local variables:** No default values; compiler enforces definite assignment on every required path.
- **Fields (instance & static):** Auto-initialized to defaults (`0`/`0.0`, `false`, `'\u0000'`, `null`).
- `final` fields must satisfy definite-assignment rules; this distinction is a language rule, not merely stack vs. heap.

---

## 13. Constructors and Inheritance

- Same name as class, no return type, overloadable, **not** inherited, **not** overridden, cannot be `static`/`final`/`abstract`.
- **Types:** Default (compiler-generated if none declared), no-arg, parameterized.
- **Chaining:** `this()` (same class), `super()` (parent). Parent initialization runs before child initialization; multilevel order is `Grandparent` -> `Parent` -> `Child`.
- If parent has no accessible no-arg constructor, child must invoke an accessible parameterized parent constructor.
- **Access modifiers:** `public`, `protected`, package-private, `private` (singletons/factories/utilities; `enum` constructors are private; records follow record accessibility rules). Abstract classes have constructors; interfaces do not.

---

## 14. Primitive vs. Reference Types

- **8 Primitives:** `byte` (8b), `short` (16b), `int` (32b), `long` (64b), `float` (32b), `double` (64b), `char` (16b), `boolean` (JVM-dependent).
- **References:** Classes, arrays, interfaces, enums, records; can be `null`; `==` checks identity.
- Primitive fields inside an object live as part of that object (typically on the heap).

---

## 15. String Pool, `==`, `equals()`, `new String()`, `intern()`

- String Pool lives in heap memory in modern Java.
- Literals reuse pooled instances; `new String("Java")` creates a separate object (literal may also be pooled).
- `intern()` returns the canonical pooled reference.
- Compile-time constant concatenation (`"Ja" + "va"`) pools; runtime concatenation generally creates a new object. Use `.equals()` for content checks.

---

## 16. Garbage Collection in Java

- **Reachability:** Reclaims heap objects unreachable from GC Roots (active frames/threads, static fields, JNI). Circular references **can** be collected if disconnected from roots.
- **Generations:** Young (traditionally Eden, S0, S1) and Old; minor/major/full GC terminology varies by collector.
- **Phases:** Mark, Sweep, Compact/Copy.
- **Collectors:** Serial (single-thread), Parallel (throughput), G1 (region-based, balanced pause goals), ZGC / Shenandoah (low-latency concurrent).
- **G1 flags:** `-XX:+UseG1GC -XX:MaxGCPauseMillis=200` (target, not guarantee).
- **Explicit GC:** `System.gc()` / `Runtime.getRuntime().gc()` are requests, not guarantees; HotSpot supports `-XX:+DisableExplicitGC`.
- **Diagnostics:** `-Xlog:gc*`, `-Xms`/`-Xmx`, `jstat -gcutil <PID> 1000`, `jcmd`, JFR, VisualVM, JConsole.
- **Memory leaks:** Still possible via retained references (unbounded caches, static collections, listeners, uncleaned `ThreadLocal`s).

---

## Final Interview Revision: 20 Key Points

1. JVM executes bytecode.
2. JRE provides runtime environment.
3. JDK provides compiler and dev tools.
4. Bytecode is portable; JVMs are platform-specific.
5. JAR packages bytecode, metadata, and resources.
6. Java is always pass-by-value.
7. `final` prevents reassignment, not object mutation.
8. `main()` is traditionally `static void`; JVM manages exit status.
9. Wrappers represent primitives as objects.
10. Autoboxing/unboxing convert automatically.
11. Integer Cache defaults to `-128..127`.
12. `String` immutability aids pooling, security, threads, and hashing.
13. Static = class-level; instance = object-level.
14. Compile-time vs. runtime errors differ by detection stage.
15. `BigDecimal` gives exact decimals and explicit rounding.
16. Java and JavaScript differ in typing, runtime, OOP, and concurrency.
17. Locals need definite assignment; fields get defaults.
18. Constructors initialize objects; parent runs before child.
19. String Pool shares canonical strings; compare contents with `.equals()`.
20. GC reclaims unreachable objects but does not prevent all leaks.

---

## Most Important Interview Traps

- `javac` compiles `.java` to bytecode, not the JVM.
- Java is not pass-by-reference.
- `final` does not make mutable objects immutable.
- `Integer == Integer` does not reliably compare values.
- `String == String` checks identity, not contents.
- `BigDecimal.equals()` considers scale.
- Constructors are neither inherited nor overridden.
- Static methods are hidden, not overridden.
- Local variables do not get default values.
- Circular references can be garbage collected.
- `System.gc()` does not guarantee collection.
- GC does not eliminate memory leaks.
# Core Java Interview Notes: Additional Topics

## 17. Method Overriding in Java

Method overriding occurs when a subclass provides its own implementation of an inherited instance method, enabling **runtime polymorphism** (dynamic method dispatch).

### Key Rules
1. Method name and parameter list must match.
2. Return type must be the same or **covariant** (a compatible subtype).
3. Access modifier cannot be more restrictive than the parent method.
4. `final` and `private` methods cannot be overridden.
5. `static` methods are **hidden**, not overridden.
6. Dynamic dispatch resolves the implementation using the actual runtime object type.
7. Use `@Override` to catch signature mismatches at compile time.
8. Overriding methods cannot declare broader checked exceptions.

### Example

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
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
        Animal a = new Dog();
        a.sound(); // Dog barks
    }
}
```

### Overloading vs. Overriding

| Aspect | Overloading | Overriding |
| :--- | :--- | :--- |
| Parameters | Same name, different parameter list | Same name and parameter list |
| Binding | Compile-time selection | Runtime method dispatch |
| Inheritance | Not required | Requires inherited method |
| Return type | Cannot distinguish overloads alone | Same or covariant return type |
| Access modifiers | Independent | Cannot reduce visibility |
| Purpose | API flexibility | Runtime polymorphism |

> **Interview answer:** Method overriding enables runtime polymorphism by allowing a subclass to redefine an inherited instance method. Use `super.methodName()` to delegate to the parent implementation.

---

## 18. Abstraction in Java

Abstraction hides implementation details and exposes only essential behavior—achieved via **abstract classes** and **interfaces**.

### Abstract Class
- Declared with `abstract`; cannot be instantiated directly.
- Supports constructors, instance fields, and both abstract and concrete methods.
- Single class inheritance (`extends`).

```java
abstract class Vehicle {
    abstract void start();

    void fuelType() {
        System.out.println("Petrol");
    }
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car started");
    }
}
```

### Interface
- Defines a contract; supports multiple interface implementation (`implements`).
- Fields are implicitly `public static final`; abstract methods are implicitly `public`; supports `default`, `static`, and `private` methods.

```java
interface Animal {
    void sound();
}

class Dog implements Animal {
    @Override
    public void sound() {
        System.out.println("Bark");
    }
}
```

### Abstract Class vs. Interface

| Feature | Abstract Class | Interface |
| :--- | :--- | :--- |
| Instance fields | Yes | No (constants only) |
| Constructors | Yes | No |
| Methods | Abstract & concrete | Abstract, `default`, `static`, `private` |
| Inheritance | Single class | Multiple interfaces |
| Primary role | Shared state/base behavior | Contracts & capabilities |

---

## 19. Abstraction in Spring Boot

Spring Boot applies abstraction across layers so developers focus on domain logic:

1. **Repository (`JpaRepository`):** Spring Data generates CRUD implementations at runtime (`save()`, `findById()`, `findAll()`, `deleteById()`).
2. **Service layer:** Depend on interfaces (e.g., `UserService`) with DI-wired implementations for testability and loose coupling.
3. **Web layer:** `@RestController`, `@GetMapping`, `@PostMapping`, `@RequestMapping`.
4. **Security:** Filter chains and declarative configuration via Spring Security.
5. **Configuration:** `application.properties`, `application.yml`, and Spring Profiles.

---

## 20. JVM Memory Areas

| Memory Area | Purpose | Scope |
| :--- | :--- | :--- |
| Heap | Objects, arrays, instance fields | Shared |
| Method Area / Metaspace | Class structures, method metadata, constant pool | Shared |
| JVM Stack | Method frames, local variables, operand stacks | Per thread |
| PC Register | Current bytecode instruction pointer | Per thread |
| Native Method Stack | Native code execution (e.g., JNI) | Per thread |

```java
class Employee {
    static int count = 10; // Class-level field (not guaranteed to live physically in Metaspace)
    int age = 25;          // Stored with the object on the heap

    void display() {
        int salary = 50000; // Local variable in frame (subject to JIT optimizations)
    }
}
```

### Common Memory Errors
- `StackOverflowError`: Excessive recursion / deep call stacks.
- `OutOfMemoryError: Java heap space`: Insufficient heap capacity or retained references.
- `OutOfMemoryError: Metaspace`: Insufficient native class-metadata space.

---

## 21. Exception Handling in Java

Hierarchy: `Throwable` → `Error` / `Exception` → `RuntimeException`.

| Category | Examples | Compile-Time Requirement |
| :--- | :--- | :--- |
| Checked Exception | `IOException`, `SQLException` | Must catch or declare (`throws`) |
| Unchecked Exception | `NullPointerException`, `ArithmeticException` | No mandatory declaration |
| `Error` | `OutOfMemoryError`, `StackOverflowError` | Generally not recovered in-app |

### Keywords & Example
- `try`, `catch`, `finally`, `throw` (raises an exception), `throws` (declares exceptions).

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
} finally {
    System.out.println("Completed");
}
```

### Best Practices
- Catch specific exceptions; avoid empty `catch` blocks; log context; use custom domain exceptions; prefer `try-with-resources`; centralize REST handling with `@ControllerAdvice` and `@ExceptionHandler`.

---

## 22. Stream API in Java

Declarative pipeline: **Source → Intermediate Operations (lazy) → Terminal Operation (eager)**.

### Intermediate Operations
`filter()`, `map()`, `flatMap()`, `distinct()`, `sorted()`, `limit()`, `skip()`, `peek()` (mainly debugging).

### Terminal Operations
`collect()`, `forEach()`, `reduce()`, `count()`, `findFirst()`, `findAny()`, `min()` / `max()`, `anyMatch()`, `allMatch()`, `noneMatch()`.

```java
List<String> names = Arrays.asList("John", "Alice", "Bob", "Adam");
List<String> result = names.stream()
        .filter(n -> n.startsWith("A"))
        .map(String::toUpperCase)
        .sorted()
        .collect(Collectors.toList()); // [ADAM, ALICE]

int sum = List.of(1, 2, 3, 4, 5).stream()
        .reduce(0, Integer::sum); // 15
```

### Parallel Streams
Uses `Spliterator` partitioning and typically the `ForkJoinPool` common pool:
- **Good fit:** Large datasets, CPU-bound, independent operations.
- **Avoid:** Small datasets, blocking I/O, shared mutable state, strict ordering requirements. Always benchmark.

### Stream vs. Collection

| Aspect | Collection | Stream |
| :--- | :--- | :--- |
| Role | Stores elements | Defines processing pipeline |
| Traversal | Repeated | Generally single-use |
| Evaluation | Eager | Intermediate lazy; terminal eager |

---

## Quick Revision: New Topics

| Topic | Most Important Point |
| :--- | :--- |
| Method Overriding | Runtime polymorphism depends on actual object type |
| Abstraction | Hide implementation; expose essential behavior |
| Spring Boot Abstraction | Framework manages infrastructure details |
| JVM Memory | Heap holds objects; stack frames manage method execution |
| Exception Handling | `try`, `catch`, `finally`, `throw`, `throws` |
| Stream API | Source → Intermediate → Terminal |
| Parallel Streams | Worthwhile only for suitable, benchmarked workloads |

## Important Interview Traps
1. Overloading is not overriding.
2. Static methods cannot be overridden.
3. Interfaces can include implemented (`default`/`static`/`private`) methods.
4. Abstract classes can have constructors.
5. Not every interface gets a Spring-generated implementation.
6. Static variables are not necessarily stored physically in Metaspace.
7. `finally` is not guaranteed if the JVM terminates abruptly.
8. Checked exceptions are enforced at compile time, but failures occur at runtime.
9. Intermediate stream operations are lazy.
10. Parallel streams are not automatically faster than sequential streams.


# Java Collection Framework Interview Notes (Topics 23–29)

This guide continues from Topic 22, focusing on the Java Collection Framework: core interfaces, implementations, time complexities, ordering contracts, and coding-interview patterns.

---

## 23. Collection Framework Overview & Hierarchy

The **Java Collections Framework (JCF)** provides reusable data structures and algorithms under `java.util`.

```text
Iterable
 └── Collection
      ├── List  (ArrayList, LinkedList, Vector)
      ├── Set   (HashSet, LinkedHashSet, TreeSet)
      └── Queue (PriorityQueue, ArrayDeque)

Map (separate hierarchy; not a subtype of Collection)
 ├── HashMap
 ├── LinkedHashMap
 ├── TreeMap
 └── ConcurrentHashMap
```

- **`Collection` vs. `Collections`:** `Collection` is the root interface for groups of elements; `Collections` is a utility class with static helpers (`sort`, `unmodifiableList`, `synchronizedList`, `binarySearch`).
- **Fail-fast vs. fail-safe iterators:** Standard `java.util` collections (`ArrayList`, `HashMap`) use **fail-fast** iterators that throw `ConcurrentModificationException` on structural modification outside the iterator. Concurrent collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`) use **fail-safe / weakly consistent** iteration.

---

## 24. `List`: `ArrayList` vs. `LinkedList` vs. `Vector`

Lists preserve insertion order and allow duplicates and `null` elements (subject to implementation constraints).

| Feature | `ArrayList` | `LinkedList` | `Vector` |
| :--- | :--- | :--- | :--- |
| Backing structure | Resizable array | Doubly linked list | Resizable array |
| Random access (`get(i)`) | $O(1)$ | $O(n)$ | $O(1)$ |
| Insert/remove at head | $O(n)$ | $O(1)$ | $O(n)$ |
| Insert/remove at tail | Amortized $O(1)$ | $O(1)$ | Amortized $O(1)$ |
| Synchronization | No | No | Yes (legacy method locks) |
| Preferred use | Read-heavy, general lists | Queue/deque ops (prefer `ArrayDeque`) | Legacy code only |

```java
List<String> list = new ArrayList<>();
list.add("Spring");
list.add("Boot");
list.add("Spring"); // Duplicates allowed
```

> **Interview tip:** For thread-safe lists in modern Java, prefer `Collections.synchronizedList(...)` with external synchronization during iteration, or `CopyOnWriteArrayList` for read-heavy workloads.

---

## 25. `Set`: `HashSet` vs. `LinkedHashSet` vs. `TreeSet`

Sets enforce uniqueness (no duplicate elements).

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| Backing structure | Hash table (`HashMap`) | Hash table + doubly linked list | Red-Black tree (`NavigableSet`) |
| Ordering | None / unpredictable | Insertion order | Sorted (`Comparable` or `Comparator`) |
| Lookup / insert / remove | Average $O(1)$ | Average $O(1)$ | $O(\log n)$ |
| `null` support | One `null` | One `null` | No `null` (throws `NullPointerException`) |

```java
Set<String> uniqueTags = new HashSet<>();
uniqueTags.add("java");
uniqueTags.add("java"); // Ignored
```

> **Critical contract:** Custom objects stored in `HashSet` or `LinkedHashSet` **must** implement `equals()` and `hashCode()` consistently.

---

## 26. `Map`: `HashMap`, `LinkedHashMap`, `TreeMap`, and `ConcurrentHashMap`

Maps store key-value pairs with unique keys.

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` | `ConcurrentHashMap` |
| :--- | :--- | :--- | :--- | :--- |
| Ordering | Unordered | Insertion or access order | Sorted by keys | Unordered |
| Lookup / insert | Average $O(1)$ | Average $O(1)$ | $O(\log n)$ | Average $O(1)$ |
| `null` keys / values | 1 `null` key, multiple `null` values | 1 `null` key, multiple `null` values | No `null` keys | No `null` keys or values |
| Thread safety | No | No | No | Yes (fine-grained concurrency) |

### How `HashMap` Works (Java 8+)
1. Computes `hash(key)` to select a bucket.
2. Uses `equals()` to match keys within the bucket.
3. Resizes when `size > capacity * loadFactor` (default load factor `0.75`).
4. **Treeification:** Buckets with heavy collisions convert from a linked list into a Red-Black tree once threshold conditions are met (`TREEIFY_THRESHOLD`, typically 8) and untreeify when shrunk.

```java
Map<String, Integer> scores = new HashMap<>();
scores.putIfAbsent("Alice", 90);
scores.merge("Alice", 5, Integer::sum); // 95
```

---

## 27. `Queue` and `Deque`: `PriorityQueue` vs. `ArrayDeque`

- **`PriorityQueue`:** Binary heap ordering elements by natural order or `Comparator` (not FIFO). Peek/poll are $O(1)$ / $O(\log n)$; does not permit `null`.
- **`ArrayDeque`:** Resizable circular buffer supporting double-ended operations. **Preferred** over legacy `Stack` and `LinkedList` for stacks and queues; no `null` elements.

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("first");
stack.push("second");
String top = stack.pop(); // "second"

Queue<Integer> minHeap = new PriorityQueue<>();
minHeap.add(30);
minHeap.add(10);
int smallest = minHeap.poll(); // 10
```

---

## 28. Ordering: `Comparable` vs. `Comparator`

| Aspect | `Comparable` | `Comparator` |
| :--- | :--- | :--- |
| Package | `java.lang` | `java.util` |
| Method | `compareTo(T other)` | `compare(T o1, T o2)` |
| Sorting scope | Single "natural" ordering inside the class | Multiple external/custom orderings |
| Modifying entity required | Yes | No |

```java
record Employee(String name, int salary) implements Comparable<Employee> {
    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary);
    }
}

// External sorting with Comparator composition
Comparator<Employee> byNameThenSalary = Comparator
        .comparing(Employee::name)
        .thenComparingInt(Employee::salary);
```

> **Trap:** Avoid `a - b` for integer subtraction in comparators because overflow can invert sort order; use `Integer.compare(...)` or `Comparator.comparingInt(...)`.

---

## 29. Coding Interview Connection: Two Sum with `HashMap`

Given an integer array `nums` and a `target`, return indices of two numbers that add up to `target` in $O(n)$ time and $O(n)$ space.

```java
import java.util.HashMap;
import java.util.Map;

public class TwoSum {
    public static int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> seen = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (seen.containsKey(complement)) {
                return new int[]{seen.get(complement), i};
            }
            seen.put(nums[i], i);
        }
        return new int[]{};
    }
}
```

- **Why single-pass `HashMap`?** Checks for `complement` before inserting `nums[i]`, naturally avoiding reusing the same index twice.

---

## Quick Revision: Collections (Topics 23–29)

- **Default choices:** `ArrayList` for lists, `HashSet` for uniqueness, `HashMap` for lookups, `ArrayDeque` for stacks/queues, `ConcurrentHashMap` for shared concurrent maps.
- **Mutability & immutability:** `List.of(...)`, `Set.of(...)`, `Map.of(...)` create unmodifiable collections that disallow `null` elements.
- **Key traps:** Mutating a `HashMap`/`HashSet` key field after insertion breaks lookup; `TreeSet`/`TreeMap` and `ConcurrentHashMap` reject `null` keys.

# Core Java Interview Notes: Multithreading & Concurrency (Topics 30–58)

## 30. Process vs. Thread

A **process** is an independent program in execution with its own memory space; a **thread** is a lightweight execution unit inside a process sharing process resources.

| Dimension | Process | Thread |
| :--- | :--- | :--- |
| Memory space | Isolated | Shared within process |
| Creation overhead | Higher | Lower |
| Communication | IPC | Shared memory |
| Isolation | Stronger | Weaker |
| Context switching | Generally costlier | Generally cheaper |

- **Benefits:** CPU utilization, concurrency, responsiveness, resource sharing.
- **Context switching:** Saving/restoring execution state when switching between threads/processes; excessive switching adds overhead.

---

## 31. Thread Creation in Java

1. **Extend `Thread`:** Couples task logic to inheritance (`new MyThread().start()`).
2. **Implement `Runnable`:** Separates task from thread management (`new Thread(task).start()`).
3. **Implement `Callable<V>`:** Returns a value and may throw checked exceptions.
4. **`ExecutorService`:** Submits tasks to reusable worker pools (`executor.submit(...)`, `executor.shutdown()`).

Prefer `Runnable`/`Callable` + `ExecutorService` over subclassing `Thread` due to single inheritance and pool reuse.

---

## 32. Thread Lifecycle (`Thread.State`)

| State | Meaning |
| :--- | :--- |
| `NEW` | Created, not yet started |
| `RUNNABLE` | Ready to run or actively executing |
| `BLOCKED` | Waiting to acquire a monitor lock |
| `WAITING` | Waiting indefinitely (`wait()`, `join()`) |
| `TIMED_WAITING` | Waiting for a bounded period (`sleep()`, timed `join()`) |
| `TERMINATED` | Completed execution |

*Note:* There is no separate `RUNNING` enum constant in `Thread.State`.

---

## 33. Key `Thread` Methods

- `start()` vs. `run()`: `start()` schedules a new thread; calling `run()` directly executes synchronously on the current thread. Calling `start()` twice throws `IllegalThreadStateException`.
- `sleep(ms)`: Static; pauses current thread in `TIMED_WAITING` **without** releasing monitor locks.
- `join()`: Waits for target thread completion.
- `yield()`: Scheduler hint only.
- `interrupt()`: Requests interruption; does not forcibly kill a thread.
- `isAlive()`, `currentThread()`.

---

## 34. Race Condition

Occurs when concurrent threads access mutable shared state and outcomes depend on interleaving (e.g., `count++` is read-modify-write, not atomic).

- **Mitigations:** `synchronized`, `ReentrantLock`, `AtomicInteger` (`incrementAndGet()`), immutability, thread confinement, or DB transactions/locking for persistent state.

---

## 35. Synchronization

Provides mutual exclusion and memory-visibility guarantees via monitor locks.

| Aspect | Object Lock | Class Lock |
| :--- | :--- | :--- |
| Targets | Instance (`this` / instance method) | `Class` object (`MyClass.class` / `static` method) |
| Scope | Per instance | Shared across class |

Keep critical sections tight to reduce contention.

---

## 36. Deadlock

Two or more threads wait indefinitely for locks held by each other.

- **Coffman conditions:** Mutual exclusion, hold-and-wait, no preemption, circular wait.
- **Prevention:** Consistent lock ordering, minimal nesting, short lock durations, `tryLock` with timeouts.
- **Detection:** `jps` + `jstack <PID>` (look for `Found one Java-level deadlock`), `jcmd`, JFR/VisualVM/JConsole.

---

## 37. `volatile` Keyword

Guarantees visibility and happens-before ordering for reads/writes of a variable, **not** mutual exclusion or compound atomicity (`volatile int count = 0; count++;` is still racy).

| Aspect | `volatile` | `synchronized` |
| :--- | :--- | :--- |
| Visibility & ordering | Yes | Yes |
| Mutual exclusion | No | Yes |
| Compound atomicity | No | Yes (under same lock) |

---

## 38. Atomic Classes (`java.util.concurrent.atomic`)

Lock-free atomic updates (commonly via **CAS**—read, compare expected, swap, retry on contention): `AtomicInteger`, `AtomicLong`, `AtomicReference`, `AtomicBoolean`.

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
count.addAndGet(5);
```

Great for counters/metrics; not automatically faster than locking under every contention profile.

---

## 39. Executor Framework

Separates task submission from worker lifecycle: `Executor`, `ExecutorService`, `ScheduledExecutorService`.

- `execute(Runnable)` returns `void`; `submit(Runnable/Callable)` returns `Future` (and surfaces task exceptions differently).
- Lifecycle: `shutdown()`, `shutdownNow()`, `awaitTermination(...)`.

---

## 40. Thread Pool Types

| Factory | Behavior | Best Use |
| :--- | :--- | :--- |
| `newFixedThreadPool(n)` | Fixed workers, unbounded queue by default | Controlled concurrency |
| `newCachedThreadPool()` | Dynamic threads, direct handoff | Bursty short tasks |
| `newSingleThreadExecutor()` | Single worker | Sequential execution |
| `newScheduledThreadPool(n)` | Delayed / periodic tasks | Scheduling |

For production services, prefer a bounded `ThreadPoolExecutor` with an explicit rejection policy and managed shutdown.

---

## 41. `Callable` and `Future`

- `Callable<V>` (`call()`) returns a result and can throw checked exceptions; `Runnable` (`run()`) cannot.
- `Future<V>`: `get()`, `get(timeout, unit)`, `isDone()`, `cancel(mayInterruptIfRunning)`, `isCancelled()`. `cancel(true)` requests interruption—it does not guarantee immediate stop.

---

## 42. Concurrent Collections

- `ConcurrentHashMap`: Safe concurrent map ops; `computeIfAbsent` for atomic initialization; no `null` keys or values.
- `CopyOnWriteArrayList`: Copy-on-write array; suits read-heavy lists, costly for frequent writes.
- `BlockingQueue`: Bounded producer-consumer coordination (`put`, `take`).

---

## 43. Locks API (`java.util.concurrent.locks`)

- `ReentrantLock`: Explicit `lock()`/`unlock()` (in `finally`), `tryLock`, timed `tryLock`, `lockInterruptibly`, optional fairness.
- `ReadWriteLock` (`ReentrantReadWriteLock`): Concurrent readers, exclusive writer.

---

## 44. `wait()`, `notify()`, `notifyAll()`

Monitor-based condition signaling on `Object` (caller must own the monitor or `IllegalMonitorStateException` is thrown).

- Always wait inside a `while (!condition)` loop to guard against spurious wakeups.
- `wait()` releases the monitor; `Thread.sleep()` does **not**.

---

## 45. `CountDownLatch`

One-time countdown barrier: worker threads call `countDown()` (non-blocking), waiters block on `await()` / `await(timeout, unit)` until count hits zero.

---

## 46. `CyclicBarrier`

Reusable barrier for a fixed party count (`await()`), with an optional barrier action when tripped.

| Feature | `CountDownLatch` | `CyclicBarrier` |
| :--- | :--- | :--- |
| Waits for | Events/completions | Participating threads |
| Reuse | One-time | Reusable |
| Barrier action | No | Optional |

---

## 47. `Semaphore`

Permit-based concurrency limiter (`acquire()`, `tryAcquire()`, `release()`, `availablePermits()`). Unlike ownership-based locks, permits are not tied to a single thread.

---

## 48. `ForkJoinPool`

Divide-and-conquer parallelism (`RecursiveTask`, `RecursiveAction`) with **work stealing** so idle workers pull queued subtasks from busy workers.

---

## 49. `CompletableFuture`

Composable async pipelines (Java 8+): `supplyAsync`, `runAsync`, `thenApply`, `thenAccept`, `thenRun`, `thenCombine`, `allOf`, `anyOf`, `handle`, `exceptionally`, `get`, `join`.

- `get()` throws checked exceptions (`ExecutionException`); `join()` wraps failures in unchecked `CompletionException`.

---

## 50. Producer-Consumer Problem

Coordinate bounded buffer access (wait when full/empty). Prefer `BlockingQueue` (e.g., `ArrayBlockingQueue`) over manual `wait()`/`notifyAll()`.

---

## 51. Java Memory Model (JMM)

Defines visibility, atomicity, and ordering via **happens-before** rules (unlock -> lock, volatile write -> read, before `start()` -> thread body, thread actions -> `join()` return).

---

## 52. `ThreadLocal`

Thread-isolated state (`set`, `get`, `remove`, `withInitial`). Ideal for request context/MDC, **always** clean up in `finally` inside thread pools, and note it does not automatically propagate across async threads.

---

## 53. Deadlock vs. Starvation vs. Livelock

| Condition | Symptom | Typical Mitigation |
| :--- | :--- | :--- |
| Deadlock | Circular lock wait; no progress | Consistent lock ordering, timeouts |
| Starvation | Repeatedly denied resources | Fair locks, shorter critical sections |
| Livelock | Active threads repeatedly reacting with no progress | Backoff, retry limits |

---

## 54. Parallel Streams

Splits workloads (commonly via `ForkJoinPool.commonPool()`). Use only for large, independent, CPU-bound, stateless tasks after benchmarking; avoid for small collections, blocking I/O, shared mutation, or strict ordering.

---

## Spring Boot Concurrency Topics

### 55. `@Async`
Enable with `@EnableAsync`. Runs via Spring AOP proxies (self-invocation bypasses interception). Pair with a dedicated executor.

### 56. `ThreadPoolTaskExecutor`
Configurable Spring executor (`corePoolSize`, `maxPoolSize`, `queueCapacity`, `threadNamePrefix`, rejection policy). Bound queues and pools to protect stability.

### 57. `ConcurrentHashMap` in Spring Boot
Great for local in-memory caches/counters, **not** a distributed cache across multiple service instances (no TTL/eviction or cluster sync).

### 58. `CompletableFuture` with REST Calls
Fan out independent HTTP calls on a dedicated I/O-sized executor, combine with `thenCombine`/`allOf`, enforce timeouts/fallbacks, and avoid overloading downstream services.

---

## Final Multithreading Quick Revision

| Concept | Key Point |
| :--- | :--- |
| Process / Thread | Isolated memory vs. shared process memory |
| `Runnable` / `Callable` / `Future` | Task, value-returning task, pending result |
| Lifecycle / `start()` / `run()` | 6 states; `start()` spawns thread, `run()` is direct call |
| `sleep()` / `join()` | Timed pause (keeps locks) / wait for completion |
| Race condition / `synchronized` | Racy shared state / mutual exclusion + visibility |
| Deadlock / `volatile` / `AtomicInteger` | Circular wait / visibility & ordering / CAS atomics |
| `ExecutorService` / Thread pool | Managed reuse / bounded sizing |
| `ConcurrentHashMap` / `ReentrantLock` | Concurrent map / explicit & timed locking |
| `wait()` / `notify()` | Monitor condition signaling |
| `CountDownLatch` / `CyclicBarrier` | Event wait / reusable party barrier |
| `Semaphore` / `ForkJoinPool` | Permit throttling / work-stealing divide-and-conquer |
| `CompletableFuture` / `BlockingQueue` | Async composition / bounded producer-consumer |
| JMM / `ThreadLocal` | Happens-before rules / per-thread state (cleanup!) |
| Starvation / Livelock / Parallel Stream | Fairness / backoff / benchmarked CPU parallelism |
| `@Async` / `ThreadPoolTaskExecutor` | Proxy-based async / configured Spring pool |

---

## Top 15 Interview Questions

1. Process vs. thread?
2. `Thread` vs. `Runnable`?
3. `start()` vs. `run()`?
4. `sleep()` vs. `wait()`?
5. `wait()` vs. `notify()` vs. `notifyAll()`?
6. `volatile` vs. `synchronized`?
7. `synchronized` vs. `ReentrantLock`?
8. What is a race condition?
9. What is deadlock and how do you detect it?
10. `HashMap` vs. `ConcurrentHashMap`?
11. How does `AtomicInteger` work?
12. `Runnable` vs. `Callable`?
13. `Future` vs. `CompletableFuture`?
14. `CountDownLatch` vs. `CyclicBarrier`?
15. Why use `ExecutorService` instead of creating threads manually?

---

## Recommended Interview Preparation Priority

- **High Priority:** `ExecutorService` & thread pools, synchronization & race conditions, `ConcurrentHashMap`, `CompletableFuture`, `AtomicInteger`/CAS, `volatile`/JMM, deadlock, `ReentrantLock`, `Callable`/`Future`, thread lifecycle.
- **Medium Priority:** `CountDownLatch`/`CyclicBarrier`, `Semaphore`, `ForkJoinPool`, `ThreadLocal`, producer-consumer, starvation/livelock, parallel streams.
- **Spring Boot Focus:** `@Async`, `ThreadPoolTaskExecutor`, `CompletableFuture` with REST APIs, `ConcurrentHashMap` local caching, pool sizing/timeouts/cleanup.