# ArrayList vs LinkedList in Java Collection Framework

Both `ArrayList` and `LinkedList` implement the `List` interface, but their internal data structures and performance characteristics are different.

## Comparison Table

| Feature | ArrayList | LinkedList |
|----------|-----------|------------|
| Internal Structure | Dynamic Array | Doubly Linked List |
| Random Access (`get(index)`) | Fast, O(1) | Slow, O(n) |
| Insert at End | Fast, O(1) amortised | Fast, O(1) |
| Insert/Delete at Beginning | Slow, O(n) | Fast, O(1) |
| Insert/Delete in Middle | Slow, O(n) due to shifting | Faster if node is known, O(1) |
| Memory Usage | Less memory | More memory (stores previous and next references) |
| Cache Performance | Better | Poorer |
| Implements | `List` | `List`, `Deque`, `Queue` |
| Best Use Case | Frequent reading/searching | Frequent insertion/deletion |

## Example

```java
List<String> arrayList = new ArrayList<>();
arrayList.add("A");
arrayList.add("B");
arrayList.add("C");

List<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
```

## Internal Representation

### ArrayList

```text
Index:  0   1   2   3
        ┌───┬───┬───┬───┐
Data:   │A  │B  │C  │D  │
        └───┴───┴───┴───┘
```

Elements are stored in contiguous memory.

### LinkedList

```text
[A] <-> [B] <-> [C] <-> [D]
```

Each node stores:
- Data
- Reference to previous node
- Reference to next node

## Performance Comparison

```java
// Accessing element
arrayList.get(5000);   // O(1)
linkedList.get(5000);  // O(n)

// Insert at index 0
arrayList.add(0, "X");   // O(n)
linkedList.add(0, "X");  // O(1)
```

## When to Use?

### Use ArrayList when:
- Read operations are more frequent than write operations.
- Fast random access is required.
- Memory optimisation is important.
- Iteration performance is critical.

### Use LinkedList when:
- Frequent insertions and deletions occur at the beginning or middle.
- Queue or Deque operations are required.
- Random access is not a common operation.

## Interview Answer (Short)

`ArrayList` uses a dynamic array and provides O(1) random access, making it suitable for frequent read operations. `LinkedList` uses a doubly linked list and provides efficient insertion and deletion operations, especially at the beginning or middle of the list, but random access is slower with O(n) complexity. In most real-world applications, `ArrayList` is preferred unless frequent insertions and deletions are required.

# Difference Between HashSet, LinkedHashSet, and TreeSet

All three classes implement the `Set` interface and store **unique elements** (no duplicates), but they differ in how they store and order data.

## Comparison Table

| Feature | HashSet | LinkedHashSet | TreeSet |
|----------|----------|---------------|---------|
| Internal Structure | Hash Table | Hash Table + Doubly Linked List | Red-Black Tree (Self-balancing BST) |
| Order of Elements | No guaranteed order | Maintains insertion order | Maintains sorted order |
| Duplicate Elements | Not allowed | Not allowed | Not allowed |
| Null Values | Allows one null | Allows one null | Does not allow null |
| Performance (Add/Search/Delete) | O(1) average | O(1) average | O(log n) |
| Traversal Order | Unpredictable | Insertion order | Ascending sorted order |
| Implements | Set | Set | NavigableSet, SortedSet |
| Best Use Case | Fastest lookups | Preserve insertion order | Maintain sorted data |

---

## Example

```java
Set<Integer> hashSet = new HashSet<>();
hashSet.add(30);
hashSet.add(10);
hashSet.add(20);

System.out.println(hashSet);
```

**Output (order may vary):**

```text
[20, 30, 10]
```

---

```java
Set<Integer> linkedHashSet = new LinkedHashSet<>();
linkedHashSet.add(30);
linkedHashSet.add(10);
linkedHashSet.add(20);

System.out.println(linkedHashSet);
```

**Output:**

```text
[30, 10, 20]
```

Maintains insertion order.

---

```java
Set<Integer> treeSet = new TreeSet<>();
treeSet.add(30);
treeSet.add(10);
treeSet.add(20);

System.out.println(treeSet);
```

**Output:**

```text
[10, 20, 30]
```

Maintains sorted order.

---

## Internal Representation

### HashSet

```text
Hash Table
 ┌─────┐
 │ 10  │
 ├─────┤
 │ 30  │
 ├─────┤
 │ 20  │
 └─────┘
```

Order is not guaranteed.

### LinkedHashSet

```text
30 <-> 10 <-> 20
```

Maintains insertion order using a linked list.

### TreeSet

```text
      20
     /  \
   10    30
```

Stores elements in a balanced tree, keeping them sorted.

---

## When to Use?

### Use HashSet when:
- You need the fastest insertion and lookup.
- Element ordering is not important.
- Most common choice for uniqueness checks.

### Use LinkedHashSet when:
- You want unique elements.
- You need to preserve insertion order.

### Use TreeSet when:
- Elements must remain sorted.
- Range operations are needed (`headSet()`, `tailSet()`, `subSet()`).

---

## Interview Answer (Short)

`HashSet` stores unique elements without maintaining any order and provides the best performance with O(1) average operations. `LinkedHashSet` maintains insertion order while still offering O(1) average performance. `TreeSet` stores elements in sorted order using a Red-Black Tree and performs operations in O(log n) time. Choose `HashSet` for speed, `LinkedHashSet` for insertion order, and `TreeSet` for sorted data.

# Difference Between HashMap, LinkedHashMap, and TreeMap

All three classes implement the `Map` interface and store data in **key-value pairs**, but they differ in ordering, performance, and internal implementation.

## Comparison Table

| Feature | HashMap | LinkedHashMap | TreeMap |
|----------|----------|---------------|---------|
| Internal Structure | Hash Table | Hash Table + Doubly Linked List | Red-Black Tree |
| Order of Keys | No guaranteed order | Maintains insertion order | Maintains sorted order of keys |
| Null Keys | One null key allowed | One null key allowed | Null keys not allowed |
| Null Values | Multiple null values allowed | Multiple null values allowed | Multiple null values allowed |
| Lookup (`get`) | O(1) average | O(1) average | O(log n) |
| Insert (`put`) | O(1) average | O(1) average | O(log n) |
| Delete (`remove`) | O(1) average | O(1) average | O(log n) |
| Sorting | No | No | Yes |
| Best Use Case | Fast lookups | Maintain insertion order | Maintain sorted keys |

---

## Example

### HashMap

```java
Map<Integer, String> map = new HashMap<>();

map.put(3, "Java");
map.put(1, "Spring");
map.put(2, "Hibernate");

System.out.println(map);
```

**Output (order may vary):**

```text
{2=Hibernate, 1=Spring, 3=Java}
```

---

### LinkedHashMap

```java
Map<Integer, String> map = new LinkedHashMap<>();

map.put(3, "Java");
map.put(1, "Spring");
map.put(2, "Hibernate");

System.out.println(map);
```

**Output:**

```text
{3=Java, 1=Spring, 2=Hibernate}
```

Maintains insertion order.

---

### TreeMap

```java
Map<Integer, String> map = new TreeMap<>();

map.put(3, "Java");
map.put(1, "Spring");
map.put(2, "Hibernate");

System.out.println(map);
```

**Output:**

```text
{1=Spring, 2=Hibernate, 3=Java}
```

Automatically sorts keys in ascending order.

---

## Internal Representation

### HashMap

```text
Hash Table

Bucket 0 -> Entry
Bucket 1 -> Entry
Bucket 2 -> Entry
```

No ordering guarantee.

---

### LinkedHashMap

```text
3=Java <-> 1=Spring <-> 2=Hibernate
```

Uses a linked list to preserve insertion order.

---

### TreeMap

```text
        2
       / \
      1   3
```

Stores keys in a Red-Black Tree.

---

## When to Use?

### Use HashMap when:
- Fast lookups are required.
- Key ordering is not important.
- Most commonly used implementation.

### Use LinkedHashMap when:
- You need predictable iteration order.
- Data should be retrieved in insertion order.

### Use TreeMap when:
- Keys must remain sorted.
- Range-based operations are needed.
- You need methods like `firstKey()`, `lastKey()`, `headMap()`, or `tailMap()`.

---

## Interview Answer (Short)

`HashMap` stores key-value pairs without maintaining any order and provides O(1) average performance for basic operations. `LinkedHashMap` extends `HashMap` by maintaining insertion order using a doubly linked list, while still providing O(1) average performance. `TreeMap` stores keys in sorted order using a Red-Black Tree and performs operations in O(log n) time. Use `HashMap` for speed, `LinkedHashMap` for insertion order, and `TreeMap` when sorted keys are required.

---

## Quick Memory Trick

- **HashMap** → **Fastest**
- **LinkedHashMap** → **Linked to insertion order**
- **TreeMap** → **Tree keeps keys sorted**

# Difference Between Comparable and Comparator in Java

Both `Comparable` and `Comparator` are used for sorting objects in Java, but they differ in where and how the sorting logic is defined.

## Comparison Table

| Feature | Comparable | Comparator |
|----------|------------|------------|
| Package | `java.lang` | `java.util` |
| Purpose | Defines natural ordering | Defines custom ordering |
| Method | `compareTo()` | `compare()` |
| Modified Class | The class itself must implement it | No modification required in the class |
| Number of Sort Sequences | Only one natural ordering | Multiple sorting strategies possible |
| Sorting Logic Location | Inside the class | Outside the class |
| Functional Interface | No | Yes |
| Used By | `Collections.sort(list)` | `Collections.sort(list, comparator)` |

---

## Comparable Example

### Employee sorted by ID (Natural Ordering)

```java
class Employee implements Comparable<Employee> {
    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public int compareTo(Employee emp) {
        return this.id - emp.id;
    }

    @Override
    public String toString() {
        return id + " " + name;
    }
}
```

```java
List<Employee> list = new ArrayList<>();

list.add(new Employee(3, "Ketan"));
list.add(new Employee(1, "Amit"));
list.add(new Employee(2, "Rahul"));

Collections.sort(list);

System.out.println(list);
```

**Output**

```text
[1 Amit, 2 Rahul, 3 Ketan]
```

---

## Comparator Example

### Sort Employee by Name

```java
class EmployeeNameComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {
        return e1.getName().compareTo(e2.getName());
    }
}
```

```java
Collections.sort(list, new EmployeeNameComparator());
```

**Output**

```text
[1 Amit, 3 Ketan, 2 Rahul]
```

---

## Comparator Using Lambda (Java 8+)

```java
Collections.sort(list,
        (e1, e2) -> e1.getName().compareTo(e2.getName()));
```

Or

```java
list.sort(Comparator.comparing(Employee::getName));
```

---

## Real-World Example

Suppose an `Employee` class has:

```java
int id;
String name;
double salary;
```

### Comparable

Use when there is one default sorting order.

```java
public int compareTo(Employee e) {
    return this.id - e.id;
}
```

Sort by **ID**.

---

### Comparator

Use when multiple sorting orders are needed.

```java
Comparator<Employee> byName =
        Comparator.comparing(Employee::getName);

Comparator<Employee> bySalary =
        Comparator.comparingDouble(Employee::getSalary);
```

Sort by:
- Name
- Salary
- ID
- Joining Date

without modifying the `Employee` class.

---

## Interview Answer (Short)

`Comparable` is used to define the natural ordering of objects and requires the class itself to implement the `compareTo()` method. It supports only one sorting sequence. `Comparator` is used to define custom sorting logic through the `compare()` method and allows multiple sorting strategies without modifying the target class. Generally, use `Comparable` for default sorting and `Comparator` when multiple sorting criteria are required.

---

## Quick Memory Trick

- **Comparable** → "**Compare Myself**" (sorting logic inside the class)
- **Comparator** → "**Compare Others**" (sorting logic outside the class)

### Most Asked Interview Question

**Which is better: Comparable or Comparator?**

**Answer:** Neither is universally better.

- Use **Comparable** when a class has a single natural ordering.
- Use **Comparator** when multiple sorting criteria are needed.
- In modern Java projects, **Comparator** is used more frequently because it offers greater flexibility and works well with lambda expressions and Stream APIs.


# How Do You Implement a Custom Comparator for Sorting Objects in Java?

A **Comparator** is used when you want to define a custom sorting order for objects without modifying the class itself.

## Step 1: Create a Class

```java
class Employee {
    private int id;
    private String name;
    private double salary;

    public Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getSalary() {
        return salary;
    }

    @Override
    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

---

## Step 2: Create a Custom Comparator

### Sort by Name

```java
import java.util.Comparator;

class EmployeeNameComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {
        return e1.getName().compareTo(e2.getName());
    }
}
```

### Use It

```java
List<Employee> employees = new ArrayList<>();

employees.add(new Employee(101, "Rahul", 50000));
employees.add(new Employee(103, "Ketan", 70000));
employees.add(new Employee(102, "Amit", 60000));

Collections.sort(employees, new EmployeeNameComparator());

System.out.println(employees);
```

### Output

```text
[102 Amit 60000.0, 103 Ketan 70000.0, 101 Rahul 50000.0]
```

---

## Another Comparator: Sort by Salary

```java
class EmployeeSalaryComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {
        return Double.compare(e1.getSalary(), e2.getSalary());
    }
}
```

Usage:

```java
Collections.sort(employees, new EmployeeSalaryComparator());
```

---

## Java 8 Lambda Approach (Most Common)

Sort by Name:

```java
employees.sort(
    (e1, e2) -> e1.getName().compareTo(e2.getName())
);
```

Sort by Salary:

```java
employees.sort(
    (e1, e2) -> Double.compare(e1.getSalary(), e2.getSalary())
);
```

---

## Using Comparator Utility Methods (Recommended)

Sort by Name:

```java
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

Sort by Salary:

```java
employees.sort(
    Comparator.comparingDouble(Employee::getSalary)
);
```

Sort by ID:

```java
employees.sort(
    Comparator.comparingInt(Employee::getId)
);
```

---

## Multiple-Level Sorting

Sort by Salary, then by Name:

```java
employees.sort(
    Comparator.comparingDouble(Employee::getSalary)
              .thenComparing(Employee::getName)
);
```

Example:

```text
101 Rahul 50000
102 Amit 50000
103 Ketan 70000
```

Employees with the same salary are sorted by name.

---

## Interview Answer (Short)

A custom `Comparator` is implemented by creating a class that implements the `Comparator<T>` interface and overriding the `compare(T o1, T o2)` method. The method returns:
- Negative value if `o1` should come before `o2`
- Zero if both are equal
- Positive value if `o1` should come after `o2`

It is commonly used when multiple sorting criteria are required, such as sorting employees by name, salary, or ID.


# The containsKey(Object key) method in Java's HashMap checks whether a specified key exists within the map. It returns true if the key is present, and false -> used in two sum problem 
 map.put(1, 10);
map.get(1);
map.remove(1);
map.containsKey(1);