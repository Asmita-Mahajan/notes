**The Java Collection Framework is a unified architecture in Java that provides ready‑made data structures (like `List`, `Set`, `Map`, `Queue`) and algorithms (like sorting, searching) to manage groups of objects efficiently. It reduces coding effort, improves performance, and ensures interoperability across APIs.**

## 🔎 What is the Collection Framework?
- A **collection** is simply an object that groups multiple elements into a single unit (e.g., `ArrayList` groups integers or strings).  
- The **Collection Framework** provides:
  - **Interfaces** (contracts like `List`, `Set`, `Map`, `Queue`)  
  - **Implementations** (classes like `ArrayList`, `HashSet`, `HashMap`, `PriorityQueue`)  
  - **Algorithms** (utility methods like `Collections.sort()`, `Collections.shuffle()`)  

---

## 📚 Core Interfaces 
| **Interface**     | **Description** | **Examples** |
|-----------------  |-----------------------------|----------------|
| **List**          | Ordered collection, allows duplicates | `ArrayList`, `LinkedList`, `Vector` |
| **Set**           | No duplicates allowed | `HashSet`, `TreeSet`, `LinkedHashSet` |
| **Queue**         | FIFO structure, special insertion/removal | `PriorityQueue`, `ArrayDeque` |
| **Map**           | Key‑value pairs, keys unique | `HashMap`, `TreeMap`, `Hashtable` |

---

## ⚡ Key Benefits
- **Reduces programming effort**: No need to implement data structures manually.  
- **Improves performance**: Optimized implementations of common structures.  
- **Interoperability**: Standard interfaces allow APIs to exchange collections easily.  
- **Flexibility**: Multiple implementations (e.g., `HashSet` vs `TreeSet`) can be swapped depending on performance needs.  
- **Algorithms support**: Sorting, searching, shuffling, reversing, etc., via `Collections` utility class

---

## 🛠️ Common Implementations
- **ArrayList** → Dynamic array, fast random access.  
- **LinkedList** → Doubly linked list, efficient insert/delete.  
- **HashSet** → Stores unique elements, unordered.  
- **TreeSet** → Stores unique elements in sorted order.  
- **HashMap** → Key‑value pairs, fast lookup.  
- **TreeMap** → Key‑value pairs sorted by keys.  

---

## ⚠️ Risks & Trade‑offs
- **Choosing wrong implementation** can hurt performance (e.g., using `LinkedList` for frequent random access).  
- **Thread safety**: Most collections are not synchronized; use `Collections.synchronizedList()` or concurrent collections (`ConcurrentHashMap`) when needed.  
- **Memory overhead**: Some implementations (like `TreeMap`) use more memory due to balancing structures.  

---

Would you like me to also prepare a **diagram showing the hierarchy** of Collection interfaces and classes (like `Collection → List → ArrayList`), so you can visualize the framework better?
##
Here’s a clear visualization of the **Java Collection Framework hierarchy** so you can see how the interfaces and classes connect:

```
                Iterable
                   │
              Collection
         ┌─────────┼─────────┐
        List       Set      Queue
         │          │         │
   ArrayList   HashSet   PriorityQueue
   LinkedList  TreeSet   ArrayDeque
   Vector      LinkedHashSet
```

And separately:

```
                Map
         ┌─────────┼─────────┐
     HashMap     TreeMap   Hashtable
     LinkedHashMap
```

---

## 🔎 Key Interfaces
- **List** → Ordered, allows duplicates (`ArrayList`, `LinkedList`, `Vector`)  
- **Set** → No duplicates (`HashSet`, `TreeSet`, `LinkedHashSet`)  
- **Queue** → FIFO or priority-based (`PriorityQueue`, `ArrayDeque`)  
- **Map** → Key-value pairs (`HashMap`, `TreeMap`, `Hashtable`)  

---

## ⚡ Utility Class
- **Collections** → Provides static methods like `sort()`, `reverse()`, `shuffle()`, `binarySearch()`.

---


---

Would you like me to also highlight **real-world use cases** (like when to pick `HashMap` vs `TreeMap`, or `ArrayList` vs `LinkedList`) so you can connect this hierarchy to practical coding decisions?

##
**The `List` interface in Java is an ordered collection (sequence) that allows duplicate elements and provides positional access to elements using indexes. It is one of the core interfaces in the Java Collection Framework, implemented by classes like `ArrayList`, `LinkedList`, and `Vector`. 

---

## 🔑 Key Characteristics
- **Ordered collection** → Elements are stored in sequence and can be accessed by index.  
- **Allows duplicates** → Multiple identical elements can exist.  
- **Index-based access** → Zero-based indexing like arrays (`get(int index)`).  
- **Null elements** → Most implementations allow multiple `null` values.  
- **Positional control** → You can insert, update, or remove elements at specific positions.  

---

## 📚 Important Methods
- **`add(E e)` / `add(int index, E e)`** → Insert elements.  
- **`get(int index)`** → Retrieve element at a position.  
- **`set(int index, E e)`** → Replace element at a position.  
- **`remove(int index)` / `remove(Object o)`** → Delete elements.  
- **`indexOf(Object o)` / `lastIndexOf(Object o)`** → Search for elements.  
- **`listIterator()`** → Bidirectional iteration with `ListIterator`.  
- **`subList(int fromIndex, int toIndex)`** → Extract a portion of the list.    

---

## ⚡ Implementations
| **Implementation**     | **Description** | **Best Use Case** |
|----------------        |-----------------------------|----------------|
| **ArrayList**          | Dynamic array, fast random access  | Frequent reads, occasional inserts |
| **LinkedList**     | Doubly linked list, efficient insert/delete | Frequent insertions deletions |
| **Vector** | Synchronized dynamic array | Legacy thread-safe use cases |
| **CopyOnWriteArrayList** | Thread-safe, copy-on-write | Concurrent read-heavy scenarios |

---
| **Feature** | **ArrayList** | **LinkedList** | **Vector** |
| ---         | ---           | ---            | --- |
| **Internal Structure** | Dynamic Array | Doubly Linked List | Dynamic Array |
| **Access** | Fast (O(1)) | Slower (O(n)) | Fast (O(1)) |
| **Insert/Delete** | Slower (O(n)) | Fast (O(1)) | Slower (O(n)) |
| **Thread Safety** | Not Synchronized | Not Synchronized | Synchronized |
| **Use Case** | Frequent Access | Frequent Inserts/Deletes | Legacy, Thread-Safe Needs |


## ⚠️ Trade-offs
- **Performance** varies by implementation: `ArrayList` is O(1) for access but O(n) for insert/delete; `LinkedList` is O(1) for insert/delete but O(n) for access.  
- **Thread safety**: Most implementations are not synchronized; use `Collections.synchronizedList()` or concurrent alternatives when needed.  

---
##

**ArrayList in Java is a resizable array implementation of the `List` interface that allows dynamic storage, 
ordered elements, and duplicates. Unlike arrays, its size grows or shrinks automatically, 
making it one of the most commonly used data structures in Java.
---

## 🔑 Key Features of ArrayList
- **Dynamic resizing** → Automatically expands/shrinks as elements are added or removed.  
- **Ordered elements** → Maintains insertion order.  
- **Allows duplicates** → Multiple identical values can be stored.  
- **Random access** → Fast retrieval using index (`get()` runs in constant time).  
- **Not thread-safe** → Must be wrapped with `Collections.synchronizedList()` for concurrency.  
- **Wrapper classes required** → Cannot store primitives directly (use `Integer`, `Double`, etc.).

---

## ⚙️ Constructors
1. **`ArrayList()`** → Creates an empty list with default capacity.  
2. **`ArrayList(int initialCapacity)`** → Creates with specified capacity.  
3. **`ArrayList(Collection<? extends E> c)`** → Initializes with elements from another collection.   [GeeksForGeeks](https://www.geeksforgeeks.org/java/arraylist-in-java/)

---

## 📚 Common Operations
- **Add elements** → `add(E e)` or `add(int index, E e)`  
- **Remove elements** → `remove(int index)` or `remove(Object o)`  
- **Update elements** → `set(int index, E e)`  
- **Retrieve elements** → `get(int index)`  
- **Iterate** → Using `for-each`, `Iterator`, or `ListIterator`.

---

## 🖥️ Example Code
```java
import java.util.ArrayList;

public class Demo {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<>();
        list.add("Mumbai");
        list.add("Pune");
        list.add("Delhi");

        System.out.println("Cities: " + list);

        list.remove("Pune");
        list.set(1, "Bangalore");

        System.out.println("Updated Cities: " + list);
    }
}
```
**Output:**  
```
Cities: [Mumbai, Pune, Delhi]  
Updated Cities: [Mumbai, Bangalore]
```

---

## ⚡ Performance Notes
- **Access (`get`, `set`)** → O(1)  
- **Insertion/Deletion (middle)** → O(n)  
- **Insertion at end (`add`)** → Amortized O(1)  
- **Iteration** → O(n)   [docs.oracle.com](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/ArrayList.html)

---

## 📊 ArrayList vs Array
| **ArrayList**                     |**Array** |
|----------------                   |----------------|
| Dynamic size                      | Fixed size |
| Stores objects (no primitives)    | Stores primitives & objects |
| Provides built-in methods (`add`, `remove`) | Manual operations |
| Slower for frequent insert/delete | Faster for fixed-size access |

---

Would you like me to also show **real-world use cases** (like managing a todo list or caching data) so you can connect ArrayList to practical coding scenarios?



## ARRAYLIST

The **internal working of `ArrayList`** in Java revolves around how it manages its underlying dynamic array and resizes itself when needed. Let’s break it down:

---

## 🔎 How ArrayList Works Internally
- **Underlying structure** → Backed by a **dynamic array** (`Object[] elementData`).  
- **Default capacity** → Starts with capacity 10 (if no size is specified).  
- **Index-based access** → Elements are accessed directly using indexes, giving O(1) time for `get()` and `set()`.  
- **Resizing mechanism** → When the array is full and a new element is added, it creates a new array with **1.5x the old capacity** and copies elements over.  
- **Insertion/Deletion** → Adding/removing in the middle requires shifting elements, making it O(n).  
- **Allows duplicates & nulls** → Multiple identical values and `null` entries are permitted.  
- **Not synchronized** → Thread-unsafe by default; must be wrapped with `Collections.synchronizedList()` or use `CopyOnWriteArrayList` for concurrency.  

---


## SET
The **`Set` interface in Java** is part of the Collection Framework and represents a collection that **does not allow duplicate elements**. It models the mathematical concept of a set and is widely used when uniqueness of elements is required.  

---

## 🔑 Key Characteristics
- **No duplicates** → Each element must be unique.  
- **Unordered collection** → Most implementations do not guarantee order (except `LinkedHashSet` and `TreeSet`).  
- **Null handling** → Allows at most one `null` element (depending on implementation).  
- **Efficient lookup** → Optimized for membership tests (`contains()` method).  

---

## 📚 Common Implementations
| **Implementation** | **Description**              | **Best Use Case** |
|----------------    |-----------------------------|----------------|
| **HashSet**   | Stores elements in a hash table, no order | Fast lookups, uniqueness enforcement |
| **LinkedHashSet** | Hash table + linked list, maintains insertion order | Preserve order while ensuring uniqueness |
| **TreeSet** | Stores elements in a balanced tree, sorted order | Sorted unique elements, range queries |

---

## 📚 Important Methods
- **`add(E e)`** → Inserts element if not already present.  
- **`remove(Object o)`** → Deletes element if present.  
- **`contains(Object o)`** → Checks membership.  
- **`size()`** → Returns number of elements.  
- **`iterator()`** → Iterates through elements.  

---

## ⚡ Performance Notes
- **HashSet** → O(1) average for add, remove, contains.  
- **LinkedHashSet** → Slightly slower due to maintaining order.  
- **TreeSet** → O(log n) for add, remove, contains (sorted operations).  

---

## 🧠 Key Insight
Use `Set` when you need **unique elements**:
- **HashSet** for speed.  
- **LinkedHashSet** for predictable iteration order.  
- **TreeSet** for sorted collections.  


## HASHSET
**`HashSet` in Java** is a collection that implements the `Set` interface and stores unique elements using a **hash table**. It’s one of the most commonly used implementations when you need fast lookups and don’t care about ordering.  

---

## 🔑 Key Characteristics
- **No duplicates** → Automatically ignores duplicate entries.  
- **Unordered collection** → Does not guarantee insertion order.  
- **Null handling** → Allows one `null` element.  
- **Backed by HashMap** → Internally uses a `HashMap` to store elements as keys with a dummy value.  
- **Fast operations** → Average O(1) for add, remove, and contains.  

---

## 📚 Important Methods
- **`add(E e)`** → Inserts element if not already present.  
- **`remove(Object o)`** → Deletes element if present.  
- **`contains(Object o)`** → Checks membership.  
- **`size()`** → Returns number of elements.  
- **`iterator()`** → Iterates through elements.  

---

## ⚡ Performance Notes
| **Operation** | **Time Complexity** |
|---------------|----------------------|
| **Add** | O(1) average |
| **Remove** | O(1) average |
| **Contains** | O(1) average |
| **Iteration** | O(n) |

---

## 🧠 Key Insight
- Use **HashSet** when you need **fast uniqueness checks**.  
- If you need **order preservation**, use **LinkedHashSet**.  
- If you need **sorted elements**, use **TreeSet**.  


##

**In Java, `HashSet` works internally by leveraging a `HashMap` — every element you add becomes a key in the map, and a constant dummy object (`PRESENT`) is stored as its value. This design ensures uniqueness, because `HashMap` does not allow duplicate keys, and operations like `add`, `remove`, and `contains` run in average O(1) time.**   [GeeksForGeeks](https://www.geeksforgeeks.org/java/internal-working-of-sethashset-in-java/)  [codebegun.com](https://www.codebegun.com/learn/java/collections/hashset)  [prgrmmng.com](https://prgrmmng.com/hashset-in-java)  

---

## 🔎 Internal Structure
- **Backed by HashMap** → `HashSet` internally maintains a `HashMap<E, Object>`.  
- **Dummy value** → A static final object `PRESENT` is used as the value for all keys.  
- **Add operation** → `add(E e)` calls `map.put(e, PRESENT)`.  
  - If the key is new → `put()` returns `null`, and the element is added.  
  - If the key already exists → `put()` returns the old value, and the element is ignored (duplicate).  
- **Contains operation** → Delegates to `map.containsKey(o)`.  
- **Remove operation** → Delegates to `map.remove(o)`.

---

## 📚 Example Code
```java
import java.util.HashSet;

public class Demo {
    public static void main(String[] args) {
        HashSet<String> set = new HashSet<>();
        System.out.println(set.add("Java"));   // true
        System.out.println(set.add("Spring")); // true
        System.out.println(set.add("Java"));   // false (duplicate ignored)

        System.out.println(set); // [Java, Spring]
    }
}
```
**Output:**  
```
true  
true  
false  
[Java, Spring]
```

---

## ⚡ How Uniqueness is Ensured
1. **Hashing** → The object’s `hashCode()` is computed to determine the bucket.  
2. **Collision handling** → If multiple keys hash to the same bucket, `equals()` is used to check equality.  
3. **Duplicate rejection** → If `equals()` returns true, the element is not added.  

⚠️ **Important:** For custom objects, you must override both `equals()` and `hashCode()` correctly. Otherwise, `HashSet` may fail to detect duplicates.

---

## 📊 Performance
| **Operation** | **Average Time Complexity** | **Worst Case** |
|---------------|------------------------------|----------------|
| **Add**       | O(1)                          | O(n) (if many collisions) |
| **Remove**    | O(1)                          | O(n) |
| **Contains** | O(1) | O(n) |
| **Iteration** | O(n) | O(n) |

---

## 🧠 Key Insights
- **Fast membership checks** → Ideal for removing duplicates or tracking visited elements.  
- **No order guarantee** → Use **LinkedHashSet** if you need insertion order.  
- **No sorting** → Use **TreeSet** if you need sorted elements.  
- **Thread safety** → Not synchronized; wrap with `Collections.synchronizedSet()` or use `ConcurrentSkipListSet` for concurrency.  

---
## MAP

The **`Map` interface in Java** is part of the Collection Framework and represents a data structure that stores elements in **key–value pairs**. Unlike `List` or `Set`, a `Map` does not extend `Collection` because it deals with associations rather than individual elements.  

---

## 🔑 Key Characteristics
- **Key–value pairs** → Each key maps to exactly one value.  
- **Unique keys** → Keys must be unique; values can be duplicated.  
- **Null handling** → Depends on implementation: `HashMap` allows one `null` key and multiple `null` values, while `Hashtable` does not allow any `null`.  
- **Efficient lookup** → Optimized for retrieving values by key.  

---

## 📚 Common Implementations
| **Implementation** | **Description**             | **Best Use Case** |
|----------------    |-----------------------------|----------------|
| **HashMap**        | Stores entries in a hash table, unordered | Fast lookups, general use |
| **LinkedHashMap** | Hash table + linked list, maintains insertion order | Predictable iteration order |
| **TreeMap** | Stores entries in a Red-Black tree, sorted by keys | Sorted maps, range queries |
| **Hashtable** | Legacy synchronized map | Thread-safe legacy code |

---

## 📚 Important Methods
- **`put(K key, V value)`** → Adds or updates a key–value pair.  
- **`get(Object key)`** → Retrieves value for a given key.  
- **`remove(Object key)`** → Deletes entry by key.  
- **`containsKey(Object key)` / `containsValue(Object value)`** → Membership checks.  
- **`keySet()` / `values()` / `entrySet()`** → Views of keys, values, or entries.  

---

## ⚡ Performance Notes
- **HashMap** → O(1) average for put/get/remove.  
- **LinkedHashMap** → Slightly slower due to maintaining order.  
- **TreeMap** → O(log n) for put/get/remove (sorted operations).  
- **Hashtable** → Thread-safe but slower, legacy.  

---

**`HashMap` in Java** is a widely used implementation of the `Map` interface that stores data in **key–value pairs** using a **hash table**. It is designed for fast lookups, insertions, and deletions.  

---

## 🔑 Key Characteristics
- **Key–value storage** → Each key is unique, and maps to exactly one value.  
- **No order guarantee** → Iteration order is not predictable (use `LinkedHashMap` if you need insertion order).  
- **Null handling** → Allows one `null` key and multiple `null` values.  
- **Fast operations** → Average O(1) for `put`, `get`, and `remove`.  
- **Not synchronized** → Not thread-safe; use `ConcurrentHashMap` for concurrency.  

---

## 📚 Internal Working
- **Hashing** → When you call `put(key, value)`, the key’s `hashCode()` is computed.  
- **Buckets** → The hash code determines the bucket index in an internal array.  
- **Collision handling** → If two keys hash to the same bucket:
  - Before Java 8 → Stored in a linked list.  
  - Since Java 8 → If collisions exceed a threshold, converted into a balanced tree (Red-Black Tree) for faster lookups.  
- **Uniqueness** → If a key already exists, its value is replaced with the new one.  

---

## 🖥️ Example Code
```java
import java.util.HashMap;

public class Demo {
    public static void main(String[] args) {
        HashMap<Integer, String> map = new HashMap<>();
        map.put(1, "Mumbai");
        map.put(2, "Delhi");
        map.put(3, "Pune");
        map.put(2, "Bangalore"); // replaces value for key 2

        System.out.println("Cities Map: " + map);
        System.out.println("City with key 2: " + map.get(2));
    }
}
```

**Output:**  
```
Cities Map: {1=Mumbai, 2=Bangalore, 3=Pune}  
City with key 2: Bangalore
```

---

## 📊 Performance
| **Operation** | **Average Time Complexity** | **Worst Case** |
|---------------|------------------------------|----------------|
| **put/get/remove** | O(1) | O(n) (if many collisions) |
| **Iteration** | O(n) | O(n) |

---

## 🧠 Key Insights
- Use **HashMap** for fast lookups when order doesn’t matter.  
- Use **LinkedHashMap** if you need predictable iteration order.  
- Use **TreeMap** if you need sorted keys.  
- Use **ConcurrentHashMap** for thread-safe operations in multithreaded environments.  

## HASHTABLE

**`Hashtable` in Java** is a legacy implementation of the `Map` interface that stores data in **key–value pairs** using a **hash table**. It was part of the original Java collections before the modern `HashMap` was introduced.  

---

## 🔑 Key Characteristics
- **Key–value storage** → Each key is unique, and maps to exactly one value.  
- **Thread-safe** → All methods are synchronized, making it safe for multithreaded use.  
- **No nulls** → Does not allow `null` keys or `null` values.  
- **Legacy class** → Pre-dates the Java Collections Framework; replaced in most cases by `HashMap` or `ConcurrentHashMap`.  
- **Unordered collection** → Does not guarantee any order of keys or values.  

---

## 📚 Important Methods
- **`put(K key, V value)`** → Adds or updates a key–value pair.  
- **`get(Object key)`** → Retrieves value for a given key.  
- **`remove(Object key)`** → Deletes entry by key.  
- **`containsKey(Object key)` / `containsValue(Object value)`** → Membership checks.  
- **`keys()` / `elements()`** → Legacy enumeration methods for iterating.  

---

## 🖥️ Example Code
```java
import java.util.Hashtable;

public class Demo {
    public static void main(String[] args) {
        Hashtable<Integer, String> table = new Hashtable<>();
        table.put(1, "Mumbai");
        table.put(2, "Delhi");
        table.put(3, "Pune");

        System.out.println("Cities Table: " + table);

        System.out.println("City with key 2: " + table.get(2));

        table.remove(3);
        System.out.println("Updated Table: " + table);
    }
}
```

**Output:**  
```
Cities Table: {3=Pune, 2=Delhi, 1=Mumbai}  
City with key 2: Delhi  
Updated Table: {2=Delhi, 1=Mumbai}
```

---

## 📊 Performance
| **Operation** | **Average Time Complexity** |
|---------------|------------------------------|
| **put/get/remove** | O(1) |
| **Iteration** | O(n) |

---

## 🧠 Key Insights
- Use **Hashtable** only if you need **legacy synchronized maps**.  
- Prefer **HashMap** for modern, non-thread-safe use cases.  
- Prefer **ConcurrentHashMap** for modern, thread-safe use cases.  

---

The **internal working of `HashMap` in Java** is one of the most important concepts in the Collection Framework. It uses **hashing** to store and retrieve key–value pairs efficiently. Let’s break it down:

---

## 🔎 Core Mechanism
- **Underlying structure** → Backed by an array of **buckets** (`Node<K,V>[] table`).  
- **Hashing** → When you call `put(key, value)`, the key’s `hashCode()` is computed.  
- **Bucket index** → The hash code is processed (using bitwise operations) to find the index in the bucket array.  
- **Collision handling** → If two keys map to the same bucket:
  - Before Java 8 → Stored in a **linked list**.  
  - Since Java 8 → If collisions exceed a threshold (default 8), the list is converted into a **balanced tree (Red-Black Tree)** for faster lookups.  
- **Uniqueness** → If a key already exists, its value is replaced with the new one.  

---

## 📚 Important Operations
- **`put(K key, V value)`** → Inserts or updates a key–value pair.  
- **`get(Object key)`** → Retrieves value by computing the bucket index and traversing the list/tree if needed.  
- **`remove(Object key)`** → Deletes entry by locating the bucket and removing the node.  
- **`containsKey(Object key)`** → Checks if a key exists by hashing and searching in the bucket.  

---

## 🖥️ Example Code
```java
import java.util.HashMap;

public class Demo {
    public static void main(String[] args) {
        HashMap<Integer, String> map = new HashMap<>();
        map.put(1, "Mumbai");
        map.put(2, "Delhi");
        map.put(3, "Pune");
        map.put(2, "Bangalore"); // replaces value for key 2

        System.out.println("Cities Map: " + map);
        System.out.println("City with key 2: " + map.get(2));
    }
}
```

**Output:**  
```
Cities Map: {1=Mumbai, 2=Bangalore, 3=Pune}  
City with key 2: Bangalore
```

---

## 📊 Performance
| **Operation** | **Average Time Complexity** | **Worst Case** |
|---------------|------------------------------|----------------|
| **put/get/remove** | O(1) | O(n) (if many collisions) |
| **Iteration** | O(n) | O(n) |

---

## 🧠 Key Insights
- **Fast lookups** → Average O(1) due to hashing.  
- **Collision resolution** → Linked list or tree structure inside buckets.  
- **Null handling** → Allows one `null` key and multiple `null` values.  
- **Thread safety** → Not synchronized; use **ConcurrentHashMap** for multithreaded environments.  

## INTERNAL WORKING OF HASHMAP 

The **internal working of `HashMap` in Java** is one of the most important concepts in the Collection Framework. It uses **hashing** to store and retrieve key–value pairs efficiently. Let’s break it down:

---

## 🔎 Core Mechanism
- **Underlying structure** → Backed by an array of **buckets** (`Node<K,V>[] table`).  
- **Hashing** → When you call `put(key, value)`, the key’s `hashCode()` is computed.  
- **Bucket index** → The hash code is processed (using bitwise operations) to find the index in the bucket array.  
- **Collision handling** → If two keys map to the same bucket:
  - Before Java 8 → Stored in a **linked list**.  
  - Since Java 8 → If collisions exceed a threshold (default 8), the list is converted into a **balanced tree (Red-Black Tree)** for faster lookups.  
- **Uniqueness** → If a key already exists, its value is replaced with the new one.  

---

## 📚 Important Operations
- **`put(K key, V value)`** → Inserts or updates a key–value pair.  
- **`get(Object key)`** → Retrieves value by computing the bucket index and traversing the list/tree if needed.  
- **`remove(Object key)`** → Deletes entry by locating the bucket and removing the node.  
- **`containsKey(Object key)`** → Checks if a key exists by hashing and searching in the bucket.  

---

## 🖥️ Example Code
```java
import java.util.HashMap;

public class Demo {
    public static void main(String[] args) {
        HashMap<Integer, String> map = new HashMap<>();
        map.put(1, "Mumbai");
        map.put(2, "Delhi");
        map.put(3, "Pune");
        map.put(2, "Bangalore"); // replaces value for key 2

        System.out.println("Cities Map: " + map);
        System.out.println("City with key 2: " + map.get(2));
    }
}
```

**Output:**  
```
Cities Map: {1=Mumbai, 2=Bangalore, 3=Pune}  
City with key 2: Bangalore
```

---

## 📊 Performance
| **Operation** | **Average Time Complexity** | **Worst Case** |
|---------------|------------------------------|----------------|
| **put/get/remove** | O(1) | O(n) (if many collisions) |
| **Iteration** | O(n) | O(n) |

---

## 🧠 Key Insights
- **Fast lookups** → Average O(1) due to hashing.  
- **Collision resolution** → Linked list or tree structure inside buckets.  
- **Null handling** → Allows one `null` key and multiple `null` values.  
- **Thread safety** → Not synchronized; use **ConcurrentHashMap** for multithreaded environments.  

Let’s assume Hash Table as an array of buckets, where each bucket contains a list of entries. An entry consists of both keys-values.
We specify the key and the value that can be linked to that key.
The key is then hashed to generate a hash code that is furtherused as the index at which the value is stored within the table. The function that is used to get the location of the values from hashcode is known as Hash function.
It always returns a positive integer known as hash code. Multiple integer might get the same integer values after getting evaluated by an in-built method named equals(). But similar objects will have same hash code.