# Java Serialization Overview

## Definition
**Serialization** in Java is the process of converting a Java object's state into a stream of bytes. This byte stream can then be persisted to disk, saved in a database, or transmitted across a network to another system or process.

The reverse process—converting a byte stream back into an active Java object in memory—is known as **Deserialization**.

---

## Core Components

### 1. The `Serializable` Interface
- Located in `java.io.Serializable`.
- It is a **marker interface** (contains no methods or fields).
- Implementing this interface signals to the JVM that instances of the class are eligible to be flattened into a byte stream.

### 2. `serialVersionUID`
- A `private static final long` field that serves as a version identifier for a `Serializable` class.
- Used during deserialization to ensure that the class definition loaded locally is compatible with the serialized object.
- **Example:**
  ```java
  private static final long serialVersionUID = 1L;
  ```
- **Risk:** If omitted, the JVM generates one dynamically based on class structure. Any slight modification to the class will break compatibility and throw an `InvalidClassException`.

### 3. The `transient` Keyword
- Applied to fields that should **not** be serialized.
- Useful for sensitive data (e.g., passwords), temporary system states, or non-serializable object references (e.g., file streams, sockets).
- **Behavior:** Upon deserialization, `transient` variables revert to their default initial values (`null` for references, `0` for numeric types, `false` for booleans).

---

## Code Example

```java
import java.io.*;

// Class definition implementing Serializable
public class UserAccount implements Serializable {
    private static final long serialVersionUID = 1001L;

    private String username;
    private transient String password; // Will be skipped during serialization

    public UserAccount(String username, String password) {
        this.username = username;
        this.password = password;
    }

    public String getUsername() { return username; }
    public String getPassword() { return password; }
}

// Serialization & Deserialization Example
public class SerializationDemo {
    public static void main(String[] args) {
        String filename = "user.ser";
        UserAccount user = new UserAccount("admin", "secretPass123");

        // 1. Serialize Object
        try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream(filename))) {
            out.writeObject(user);
            System.out.println("Object serialized successfully.");
        } catch (IOException e) {
            e.printStackTrace();
        }

        // 2. Deserialize Object
        try (ObjectInputStream in = new ObjectInputStream(new FileInputStream(filename))) {
            UserAccount restoredUser = (UserAccount) in.readObject();
            System.out.println("Restored Username: " + restoredUser.getUsername());
            System.out.println("Restored Password: " + restoredUser.getPassword()); // Outputs: null
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

---

## Use Cases

1. **Persistence:** Saving application state or user sessions to file systems or databases.
2. **Distributed Systems / RMI:** Transmitting objects across network nodes using Remote Method Invocation (RMI) or socket protocols.
3. **Deep Copying:** Cloning complex object graphs by serializing and immediately deserializing them.

---

## Key Considerations & Best Practices

| Aspect | Recommendation / Details |
| :--- | :--- |
| **Security** | Standard Java deserialization of untrusted data is vulnerable to **Remote Code Execution (RCE)** attacks. Modern applications prefer data formats like JSON, Protocol Buffers, or XML for external APIs. |
| **Performance** | Native Java serialization overhead is higher than lightweight formats like JSON or Kryo due to metadata inclusion. |
| **Inheritance** | If a superclass implements `Serializable`, all subclasses inherit serializability automatically. If a superclass does *not* implement `Serializable`, it must have an accessible no-arg constructor during subclass deserialization. |


# Java Deserialization Overview

## Definition

**Deserialization** is the process of reading a stream of bytes (from a file, database, or network stream) and converting it back into a live, fully-formed Java object in memory.

It is the counterpart to **Serialization** (`ObjectOutputStream`), utilizing `java.io.ObjectInputStream`.

---

## Step-by-Step Internal Mechanism

When `ObjectInputStream.readObject()` is invoked, the Java Virtual Machine (JVM) executes the following sequence:

```
+--------------------+     +--------------------+     +------------------------+     +-------------------+
| 1. Read Header     | --> | 2. Resolve Class   | --> | 3. Validate           | --> | 4. Allocate Memory|
| Validate Stream ID |     | Locate in Classpath|     | serialVersionUID Match |     | (No Constructor)  |
+--------------------+     +--------------------+     +------------------------+     +-------------------+
                                                                                           |
                                                                                           v
                                                                                 +-------------------+
                                                                                 | 5. Restore State  |
                                                                                 | Populate Fields   |
                                                                                 +-------------------+
```

1. **Header Validation**: Verifies the stream header flags (`STREAM_MAGIC` and `STREAM_VERSION`).
2. **Class Resolution**: Maps class descriptors embedded in the byte stream to a loaded class in the current classpath.
3. **`serialVersionUID` Check**: Compares the stream's `serialVersionUID` against the target class.
   * *If mismatched:* Throws an `InvalidClassException`.
4. **Memory Allocation**: Allocates memory for the instance.
   * **Note:** The target class's constructor is **not** called. Only the no-arg constructor of the highest non-serializable superclass runs.
5. **Field Restoration**: Populates instance variables from the stream.
   * **`transient` and `static` fields**: Skipped during stream parsing. `transient` fields revert to default values (`null`, `0`, `false`).

---

## Code Example

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.ObjectInputStream;

public class DeserializationDemo {
    public static void main(String[] args) {
        String filePath = "user.ser";

        try (FileInputStream fileIn = new FileInputStream(filePath);
             ObjectInputStream in = new ObjectInputStream(fileIn)) {

            // Reconstruct the object from the stream
            UserAccount user = (UserAccount) in.readObject();

            System.out.println("Object restored successfully.");
            System.out.println("Username: " + user.getUsername());
            System.out.println("Password: " + user.getPassword()); // Returns null (transient)

        } catch (IOException e) {
            System.err.println("I/O failure during deserialization: " + e.getMessage());
        } catch (ClassNotFoundException e) {
            System.err.println("Target class not found in classpath: " + e.getMessage());
        }
    }
}
```

---

## Lifecycle Hooks & Customization

Java allows developers to intervene during the deserialization lifecycle by defining specific private/protected methods:

| Method Hook | Purpose / Usage |
| :--- | :--- |
| `private void readObject(ObjectInputStream in)` | Overrides default deserialization to decrypt fields, run custom logic, or enforce state invariants. |
| `protected Object readResolve()` | Called after object reconstruction to replace the deserialized object with another instance (crucial for preserving **Singletons** and **Enums**). |
| `ObjectInputFilter` *(Java 9+)* | Allows filtering incoming classes, array lengths, and graph depths **before** instantiation to mitigate deserialization attacks. |

---

## Key Exceptions

| Exception | Root Cause |
| :--- | :--- |
| `ClassNotFoundException` | The `.class` definition for the object being deserialized is missing from the application classpath. |
| `InvalidClassException` | Mismatch in `serialVersionUID`, or missing no-arg constructor in a non-serializable superclass. |
| `StreamCorruptedException` | The stream header or byte payload is altered, corrupt, or not a valid Java serialization stream. |
| `OptionalDataException` | Encountered primitive data in the stream when expecting an object descriptor. |

---

## Security Risks & Prevention

* **Remote Code Execution (RCE)**: Deserializing untrusted data can execute arbitrary code through **Gadget Chains** (chains of method calls triggered upon object creation).
* **Mitigation Strategies**:
  * Avoid Java native serialization for public APIs (use **JSON**, **Protocol Buffers**, or **Jackson** instead).
  * Enforce class filtering using JVM deserialization filters (`ObjectInputFilter`).
  * Avoid including vulnerable libraries on the application classpath.


  # Java NIO (New I/O)

## What is Java NIO?

**Java NIO (New I/O)** was introduced in Java 1.4 to provide faster and more scalable I/O operations compared to traditional Java IO (`java.io` package).

### Main Packages

```java
java.nio
java.nio.channels
java.nio.file
```

---

# Why NIO?

Traditional IO works with **Streams**:

```java
InputStream
OutputStream
Reader
Writer
```

NIO works with:

- Buffers
- Channels
- Selectors

This makes it more efficient for handling large amounts of data and multiple connections.

---

# Core Components of NIO

## 1. Buffer

A buffer is a container for data.

### Common Buffers

```java
ByteBuffer
CharBuffer
IntBuffer
LongBuffer
```

### Example

```java
ByteBuffer buffer = ByteBuffer.allocate(1024);

buffer.put((byte) 'A');
buffer.put((byte) 'B');

buffer.flip();

while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get());
}
```

### Output

```text
AB
```

### Important Buffer Methods

| Method | Purpose |
|----------|----------|
| `put()` | Write data |
| `get()` | Read data |
| `flip()` | Switch write → read mode |
| `clear()` | Reset buffer |
| `rewind()` | Read again from start |
| `remaining()` | Remaining data |

---

## 2. Channel

A channel represents a connection to an entity such as a file or socket.

### Unlike Streams

- Streams are one-way
- Channels are two-way (read/write)

### Examples

```java
FileChannel
SocketChannel
ServerSocketChannel
DatagramChannel
```

### Reading a File Using FileChannel

```java
Path path = Paths.get("test.txt");

FileChannel channel =
    FileChannel.open(path, StandardOpenOption.READ);

ByteBuffer buffer = ByteBuffer.allocate(1024);

channel.read(buffer);

buffer.flip();

while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get());
}

channel.close();
```

---

## 3. Selector

The most important NIO feature.

A **Selector** allows one thread to monitor multiple channels.

### Traditional Approach

```text
1000 Clients
      ↓
1000 Threads
```

### NIO Approach

```text
1000 Clients
      ↓
1 Thread + Selector
```

This is why NIO is heavily used in:

- Netty
- Spring WebFlux
- High-performance servers

### Selector Flow

```java
Selector selector = Selector.open();

ServerSocketChannel serverChannel =
        ServerSocketChannel.open();

serverChannel.configureBlocking(false);

serverChannel.register(
        selector,
        SelectionKey.OP_ACCEPT
);

while (true) {

    selector.select();

    Set<SelectionKey> keys =
            selector.selectedKeys();

    for (SelectionKey key : keys) {

        if (key.isAcceptable()) {
            // accept connection
        }

        if (key.isReadable()) {
            // read data
        }
    }
}
```

---

# NIO File API (Java 7+)

Java 7 introduced the `java.nio.file` package.

## Create File

```java
Path path = Paths.get("sample.txt");

Files.createFile(path);
```

## Read File

```java
List<String> lines =
        Files.readAllLines(path);
```

## Write File

```java
Files.write(
    path,
    Arrays.asList("Hello", "NIO")
);
```

## Copy File

```java
Files.copy(source, destination);
```

## Move File

```java
Files.move(source, destination);
```

## Delete File

```java
Files.delete(path);
```

---

# IO vs NIO

| Feature | IO | NIO |
|----------|----|----|
| Data Handling | Stream | Buffer |
| Blocking | Blocking | Blocking & Non-blocking |
| Performance | Lower | Higher |
| Multiple Connections | Thread per connection | Selector |
| Scalability | Limited | High |

---

# Blocking vs Non-Blocking

## Blocking IO

```java
int bytesRead = inputStream.read();
```

Thread waits until data arrives.

```text
Thread ---- Wait ---- Data ---- Continue
```

---

## Non-Blocking NIO

```java
SocketChannel channel = SocketChannel.open();

channel.configureBlocking(false);
```

Thread continues execution if data is unavailable.

```text
Check Data
    |
Available? --> Read
    |
   No
    |
Continue Other Work
```

---

# Memory-Mapped Files

One of the most powerful NIO features.

```java
FileChannel channel =
    FileChannel.open(path);

MappedByteBuffer buffer =
    channel.map(
        FileChannel.MapMode.READ_ONLY,
        0,
        channel.size()
    );
```

## Benefits

- Very fast file access
- Useful for huge files (GBs/TBs)
- OS manages file pages in memory

### Interview Question

**Why is `MappedByteBuffer` faster?**

Because it avoids multiple copies between kernel space and user space by mapping the file directly into memory.

---

# Important NIO Interview Questions

## 1. What is NIO?

NIO is a New I/O API that provides buffers, channels, and selectors for high-performance I/O operations.

---

## 2. Difference Between IO and NIO?

- IO → Stream-based, blocking.
- NIO → Buffer-based, supports non-blocking operations.

---

## 3. What is a Channel?

A Channel is a connection that can read and write data between a source and destination.

---

## 4. What is a Buffer?

A temporary storage area used to hold data during read and write operations.

---

## 5. Why is `flip()` Needed?

After writing to a buffer, `flip()` switches it to read mode.

```java
buffer.put((byte) 'A');

buffer.flip();

buffer.get();
```

Without `flip()`, reading will not work correctly.

---

## 6. What is a Selector?

A component that allows a single thread to manage multiple channels.

---

## 7. What are the Advantages of Non-Blocking IO?

- Fewer threads
- Better scalability
- Better resource utilisation
- Suitable for thousands of concurrent connections

---

## 8. Which Frameworks Use NIO?

- Netty
- Spring WebFlux
- Undertow
- Apache Mina
- Grizzly

---

# Must Know for Java Backend Interviews (2 Years Experience)

1. Buffer lifecycle (`put → flip → get → clear`)
2. Channel vs Stream
3. Blocking vs Non-Blocking IO
4. Selector concept
5. FileChannel
6. NIO File API (`Path`, `Paths`, `Files`)
7. Memory-Mapped Files
8. How Netty uses NIO internally
9. Why NIO scales better than the Thread-per-request model
10. Difference between NIO and NIO.2 (Java 7 enhancements)

---

# Frequently Asked Interview Question

### How does Spring WebFlux handle 10,000 requests with fewer threads?

Spring WebFlux uses a **non-blocking event-loop architecture** built on top of NIO.

Instead of assigning one thread per request, a small number of threads monitor many connections using selectors and callbacks. Threads do not remain blocked waiting for I/O operations, allowing the application to handle thousands of concurrent requests efficiently.