# Java Multithreading & Concurrency Interview Roadmap (2 Years Experience)

## Must Know Topics (High Priority)

### 1. Process vs Thread
- What is a process?
- What is a thread?
- Advantages of multithreading
- Context switching

**Interview Question:** Difference between Process and Thread?

### 2. Thread Creation
- Extending `Thread`
- Implementing `Runnable`
- Implementing `Callable`
- `Future`

```java
Runnable task = () -> System.out.println("Hello");
new Thread(task).start();
```

**Interview Question:** Why is Runnable preferred over extending Thread?

### 3. Thread Lifecycle
States:
- NEW
- RUNNABLE
- BLOCKED
- WAITING
- TIMED_WAITING
- TERMINATED

**Interview Question:** Explain thread lifecycle and state transitions.

### 4. Thread Methods
- `start()` - `Instance`Allocates underlying OS-level native thread resources and schedules the thread for execution.The JVM invokes the run() method in a new OS thread context. Calling start() moves the thread from NEW to RUNNABLE.
- `run()` -`Instance` Contains the entry-point code logic to be executed by the thread.
If called via t.start(), run() executes asynchronously inside a new native thread.
If called directly (t.run()), no new thread is created—it simply executes as a synchronous method call on the current calling thread.
- `sleep()`- `static`Pauses the currently executing thread for a specified period.dont release lock 
- `join()` -`Instance`The join() method in Java’s Thread class is a coordination mechanism that allows one thread to wait for another thread to complete its execution.Causes the calling thread to wait until the target thread terminates execution.Calling threadB.join() puts the calling thread into WAITING (or TIMED_WAITING if a timeout is passed) until threadB dies (TERMINATED).
- `yield()` -`static`Gives a voluntary hint to the OS thread scheduler that the current thread is willing to yield its current CPU time slice.Give other threads a chance to runs
- `interrupt()`-`Instance`Serves as a polite mechanism to signal a thread that it should stop its current work.

**Interview Question:** Difference between `start()` and `run()`?

### 5. Race Condition

```java
count++;
```

**Interview Question:** What is race condition? Give example.

### 6. Synchronization
- synchronized method
- synchronized block
- object lock
- class lock

```java
synchronized(this) {
    count++;
}
```

**Interview Question:** Object lock vs Class lock?

### 7. Deadlock
- What is deadlock?
- Causes
- Prevention techniques

```text
Thread1 -> Lock A -> Lock B
Thread2 -> Lock B -> Lock A
```

**Must Know:** How to identify deadlock.

### 8. Volatile Keyword

```java
private volatile boolean running = true;
```

Understand:
- Visibility
- Not atomicity

**Interview Question:** `volatile` vs `synchronized`?

### 9. Atomic Classes
Package: `java.util.concurrent.atomic`

- AtomicInteger
- AtomicLong
- AtomicReference

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

**Interview Question:** Why AtomicInteger instead of synchronized?

### 10. Executor Framework
- Executor
- ExecutorService
- ScheduledExecutorService

Methods:
- submit()
- execute()
- shutdown()
- shutdownNow()

```java
ExecutorService service = Executors.newFixedThreadPool(5);
```

**Interview Question:** Why not create threads manually?

### 11. Thread Pool Types
- newFixedThreadPool()
- newCachedThreadPool()
- newSingleThreadExecutor()
- newScheduledThreadPool()

**Interview Question:** Fixed Thread Pool vs Cached Thread Pool?

### 12. Callable & Future

```java
Future<Integer> future = executor.submit(() -> 100);
future.get();
```

**Interview Question:** Runnable vs Callable?

### 13. Concurrent Collections
- ConcurrentHashMap
- CopyOnWriteArrayList
- BlockingQueue

**Interview Question:** HashMap vs ConcurrentHashMap?

### 14. Locks API
Package: `java.util.concurrent.locks`

- ReentrantLock
- ReadWriteLock

**Interview Question:** ReentrantLock vs synchronized?

### 15. wait(), notify(), notifyAll()
- Monitor lock
- Producer Consumer problem

**Interview Question:** Difference between sleep() and wait()?

---

## Good To Know Topics (Medium Priority)

### 16. CountDownLatch
```java
latch.await();
latch.countDown();
```

### 17. CyclicBarrier
```java
barrier.await();
```

**Question:** CyclicBarrier vs CountDownLatch?

### 18. Semaphore
```java
Semaphore semaphore = new Semaphore(3);
```

Use Cases:
- Database connection pool
- Limited resource access

### 19. ForkJoinPool
- RecursiveTask
- RecursiveAction

### 20. CompletableFuture

```java
CompletableFuture.supplyAsync()
                 .thenApply()
                 .thenAccept();
```

### 21. Producer Consumer Problem
- wait()/notify()
- BlockingQueue

### 22. Java Memory Model (JMM)
- Heap
- Stack
- Visibility
- Happens-before relationship

### 23. ThreadLocal

```java
ThreadLocal<String> user = new ThreadLocal<>();
```

Used in:
- Spring Security
- Logging frameworks
- Request context

### 24. Starvation & Livelock
- Difference from deadlock

### 25. Parallel Streams

```java
list.parallelStream().forEach(System.out::println);
```

Know:
- Pros
- Cons
- When not to use

---

## Spring Boot Specific Topics

### @Async

```java
@Async
public CompletableFuture<String> process() {
}
```

### Thread Pool Configuration
- ThreadPoolTaskExecutor

### ConcurrentHashMap Use Cases
- Caching scenarios

### CompletableFuture + REST Calls

```java
CompletableFuture<User> userFuture;
CompletableFuture<Order> orderFuture;
```

---

## Top 15 Interview Questions

1. Process vs Thread
2. Thread vs Runnable
3. start() vs run()
4. sleep() vs wait()
5. wait() vs notify() vs notifyAll()
6. volatile vs synchronized
7. synchronized vs ReentrantLock
8. What is race condition?
9. What is deadlock?
10. How does ConcurrentHashMap work?
11. What is AtomicInteger?
12. Runnable vs Callable
13. Future vs CompletableFuture
14. CountDownLatch vs CyclicBarrier
15. Why use ExecutorService instead of creating threads directly?

---

## Recommended Priority Order

ExecutorService → Thread Pools → Synchronization → ConcurrentHashMap → CompletableFuture → AtomicInteger → volatile → Deadlock → CountDownLatch/CyclicBarrier → ReentrantLock

These are the most commonly discussed topics for Java Backend Engineers with 2-4 years of experience.


###
# Callable & Future

`Callable` and `Future` are commonly used together for **asynchronous task execution** when you need a result from a background thread.

## What is Callable?

`Callable` is similar to `Runnable`, but:

- Returns a value
- Can throw checked exceptions

```java
public interface Callable<V> {
    V call() throws Exception;
}
```

### Example

```java
Callable<Integer> task = () -> {
    return 100;
};
```

---

## What is Future?

`Future` acts as a placeholder for the result of an asynchronous computation.

```java
public interface Future<V> {
    V get() throws Exception;
}
```

The actual result may not be available immediately, so `Future` lets you retrieve it later.

---

## How Callable and Future Work Together

### Example

```java
ExecutorService executor =
        Executors.newFixedThreadPool(2);

Callable<Integer> task = () -> {
    Thread.sleep(2000);
    return 100;
};

Future<Integer> future = executor.submit(task);

System.out.println("Task submitted");

Integer result = future.get();

System.out.println("Result = " + result);

executor.shutdown();
```

### Output

```text
Task submitted
(wait 2 seconds)
Result = 100
```

---

## Execution Flow

```text
Main Thread
    |
    | submit(Callable)
    v
Thread Pool
    |
    | executes call()
    v
Returns Result
    |
    v
Future stores result
    |
    v
future.get()
```

---

## Important Future Methods

### get()

Waits until the task completes.

```java
Integer result = future.get();
```

### get(timeout)

Waits for a specific duration.

```java
future.get(5, TimeUnit.SECONDS);
```

Throws:

```java
TimeoutException
```

if the task does not complete in time.

### isDone()

Checks whether execution has finished.

```java
if (future.isDone()) {
    System.out.println("Completed");
}
```

### cancel()

Attempts to cancel the task.

```java
future.cancel(true);
```

---

## Runnable vs Callable

### Runnable

```java
Runnable r = () -> {
    System.out.println("Hello");
};
```

- No return value
- No checked exceptions

### Callable

```java
Callable<String> c = () -> {
    return "Hello";
};
```

- Returns value
- Can throw checked exceptions

---

## Real Spring Boot Example

Fetch data from database in a background thread:

```java
Future<User> future =
        executor.submit(() ->
            userRepository.findById(1L).orElse(null));

User user = future.get();
```

---

## Interview Questions

### 1. Why do we need Callable when Runnable already exists?

**Answer:**
Because `Runnable` cannot return a value or throw checked exceptions, while `Callable` can do both.

### 2. Why does submit() return Future?

**Answer:**
The task executes asynchronously. `Future` allows us to check status, wait for completion, retrieve the result, or cancel the task later.

### 3. Does future.get() block?

**Answer:**
Yes. If the task is not completed, `get()` blocks the calling thread until the result becomes available.

### 4. execute() vs submit()

```java
executor.execute(runnable);
executor.submit(callable);
```

#### execute()

- Returns nothing

#### submit()

- Returns `Future`
- Supports both `Runnable` and `Callable`

---

## Interview One-Liner

`Callable` represents a task that returns a result and may throw checked exceptions, while `Future` represents the pending result of that asynchronous task and provides methods such as `get()`, `cancel()`, and `isDone()`.



# What is a Race Condition?

A **race condition** occurs when **multiple threads access and modify shared data simultaneously**, and the final result depends on the order in which the threads execute.

Because thread scheduling is unpredictable, the output can be inconsistent.

---

## Simple Example

Consider a shared counter:

```java
class Counter {
    int count = 0;

    public void increment() {
        count++;
    }
}
```

Now two threads execute:

```java
Counter counter = new Counter();

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

t1.start();
t2.start();

t1.join();
t2.join();

System.out.println(counter.count);
```

### Expected Output

```text
2000
```

### Actual Output Might Be

```text
1875
1923
1988
2000
```

The result can vary each time.

---

## Why Does This Happen?

The statement:

```java
count++;
```

is **not atomic**.

Internally it performs three steps:

```text
1. Read count
2. Increment value
3. Write value back
```

Suppose:

```java
count = 5
```

Execution may happen like this:

```text
Thread-1 reads 5
Thread-2 reads 5

Thread-1 increments to 6
Thread-2 increments to 6

Thread-1 writes 6
Thread-2 writes 6
```

### Final Value

```text
6
```

### Expected Value

```text
7
```

One update is lost.

This is a classic **race condition**.

---

## How to Fix It?

### Using synchronized

```java
public synchronized void increment() {
    count++;
}
```

Only one thread can execute the method at a time.

### Using AtomicInteger

```java
AtomicInteger count = new AtomicInteger();

count.incrementAndGet();
```

Atomic classes provide thread-safe operations without explicit synchronization.

---

## Real-World Backend Example

Imagine two users transferring money from the same account:

```java
if (balance >= 1000) {
    balance = balance - 1000;
}
```

If two threads execute this code simultaneously:

```text
Balance = 1000

Thread-1 checks balance
Thread-2 checks balance

Both see 1000
Both withdraw 1000

Final balance = -1000
```

This is a race condition and can cause serious data inconsistency.

---

## Interview Answer (30 Seconds)

A race condition occurs when multiple threads access and modify shared data concurrently, and the final result depends on the order of execution. For example, two threads incrementing the same counter using `count++` may overwrite each other's updates because the operation is not atomic. Race conditions can be prevented using `synchronized`, locks, or atomic classes like `AtomicInteger`.

---

## Interview One-Liner

> A race condition occurs when multiple threads concurrently access and modify shared data, causing unpredictable results because the outcome depends on the execution order of the threads.


# Synchronization in Java

**Synchronization** is a mechanism that controls access to shared resources by multiple threads, ensuring that only one thread can execute a critical section at a time.

Its primary purpose is to:
- Prevent race conditions
- Maintain data consistency
- Ensure thread safety

---

## Why Do We Need Synchronization?

Consider:

```java
count++;
```

If two threads execute this statement simultaneously, updates may be lost because the operation is not atomic.

Synchronization ensures that only one thread modifies shared data at a time.

---

# 1. Synchronized Method

An entire method is locked.

```java
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

### What Happens?

- Thread acquires the object's lock before entering the method.
- Other threads wait until the lock is released.
- Only one thread can execute the synchronized method at a time.

### Lock Used

```java
this
```

(Current object lock)

---

# 2. Synchronized Block

Instead of locking the entire method, only a specific block is synchronized.

```java
class Counter {

    private int count = 0;

    public void increment() {

        synchronized (this) {
            count++;
        }

        // Non-critical code
        System.out.println("Increment completed");
    }
}
```

### Advantages

- Better performance
- Reduces lock scope
- Other code can execute without waiting

### Interview Tip

> Prefer synchronized blocks over synchronized methods when only a small portion of code requires synchronization.

---

# 3. Object Lock (Instance Lock)

Each object has its own monitor lock.

```java
class Printer {

    public synchronized void print() {
        System.out.println(Thread.currentThread().getName());
    }
}
```

```java
Printer p1 = new Printer();
Printer p2 = new Printer();
```

Since `p1` and `p2` are different objects:

```text
Thread-1 -> p1 lock
Thread-2 -> p2 lock
```

Both threads can execute simultaneously.

### Key Point

```text
One lock per object
```

Different objects → Different locks

---

# 4. Class Lock (Static Lock)

Used when synchronizing static resources.

```java
class Counter {

    private static int count = 0;

    public static synchronized void increment() {
        count++;
    }
}
```

Equivalent to:

```java
synchronized (Counter.class) {
    count++;
}
```

### Key Point

```text
One lock per class
```

Regardless of how many objects exist, all threads compete for the same class-level lock.

---

# Object Lock vs Class Lock

## Object Lock

```java
public synchronized void increment() {
}
```

or

```java
synchronized(this) {
}
```

### Characteristics

- Locks a specific object
- Different objects have different locks
- Used for instance variables

---

## Class Lock

```java
public static synchronized void increment() {
}
```

or

```java
synchronized(MyClass.class) {
}
```

### Characteristics

- Locks the class object
- Shared across all instances
- Used for static variables

---

# Example

```java
class Test {

    public synchronized void objectMethod() {
        System.out.println("Object Lock");
    }

    public static synchronized void classMethod() {
        System.out.println("Class Lock");
    }
}
```

```java
Test t1 = new Test();
Test t2 = new Test();
```

### Object Lock

```text
t1.objectMethod() -> Lock on t1

t2.objectMethod() -> Lock on t2
```

Can run concurrently because locks are different.

### Class Lock

```text
t1.classMethod()
t2.classMethod()
```

Both require:

```text
Test.class lock
```

Only one thread can execute at a time.

---

# Interview Questions

### 1. What is synchronization?

**Answer:**
Synchronization is a mechanism that allows only one thread at a time to access a critical section, preventing race conditions and ensuring thread safety.

---

### 2. Difference between synchronized method and synchronized block?

| Synchronized Method | Synchronized Block |
|----------|----------|
| Locks entire method | Locks only selected code |
| Easy to write | More flexible |
| Lower performance in some cases | Better performance |
| Less control | More control |

---

### 3. What lock is used by a synchronized method?

For an instance method:

```java
this
```

For a static method:

```java
ClassName.class
```

---

### 4. Object Lock vs Class Lock?

**Object Lock**
- One lock per object
- Used for instance data

**Class Lock**
- One lock per class
- Used for static data

---

# Interview One-Liner

> Synchronization ensures that only one thread accesses a critical section at a time. Java provides synchronization through synchronized methods and synchronized blocks, using either object-level locks (`this`) or class-level locks (`ClassName.class`).


# Deadlock in Java

A **deadlock** occurs when two or more threads are waiting indefinitely for locks held by each other, and none of them can proceed.

As a result, the application gets stuck forever unless the deadlock is resolved.

---

## Simple Definition

> Deadlock is a situation where two or more threads are permanently blocked because each thread is waiting for a resource held by another thread.

---

## Example

Consider two locks:

```java
Object lockA = new Object();
Object lockB = new Object();
```

### Thread 1

```java
synchronized (lockA) {

    System.out.println("Thread 1 acquired Lock A");

    synchronized (lockB) {
        System.out.println("Thread 1 acquired Lock B");
    }
}
```

### Thread 2

```java
synchronized (lockB) {

    System.out.println("Thread 2 acquired Lock B");

    synchronized (lockA) {
        System.out.println("Thread 2 acquired Lock A");
    }
}
```

---

## Deadlock Scenario

```text
Thread-1 acquires Lock A
Thread-2 acquires Lock B

Thread-1 waits for Lock B
Thread-2 waits for Lock A

Both threads keep waiting forever
```

```text
Thread1 -> Lock A -> Lock B
Thread2 -> Lock B -> Lock A
```

This is a **deadlock**.

---

## Visual Representation

```text
Thread-1
   |
   | holds
   v
 Lock A
   |
   | waiting for
   v
 Lock B

-------------------

Thread-2
   |
   | holds
   v
 Lock B
   |
   | waiting for
   v
 Lock A
```

Neither thread can continue.

---

# Causes of Deadlock

Deadlock generally occurs when all four conditions are true.

## 1. Mutual Exclusion

A resource can be used by only one thread at a time.

```text
Only one thread can hold a lock.
```

---

## 2. Hold and Wait

A thread holds one lock and waits for another.

```text
Thread-1 holds Lock A
Waiting for Lock B
```

---

## 3. No Preemption

A lock cannot be forcibly taken away from a thread.

```text
Thread releases lock voluntarily.
```

---

## 4. Circular Wait

Threads form a circular dependency.

```text
Thread-1 -> Lock B
Thread-2 -> Lock A
```

This is the most common deadlock scenario in interviews.

---

# How to Prevent Deadlock

## 1. Acquire Locks in Consistent Order

Always lock resources in the same order.

### Bad

```java
Thread1 : Lock A -> Lock B
Thread2 : Lock B -> Lock A
```

### Good

```java
Thread1 : Lock A -> Lock B
Thread2 : Lock A -> Lock B
```

No circular wait is possible.

---

## 2. Use tryLock()

`ReentrantLock` provides `tryLock()`.

```java
if(lock.tryLock()) {
    try {
        // critical section
    } finally {
        lock.unlock();
    }
}
```

Instead of waiting forever, the thread can retry later.

---

## 3. Reduce Nested Locks

Avoid:

```java
synchronized(lockA) {
    synchronized(lockB) {
    }
}
```

as much as possible.

---

## 4. Use Timeout Mechanisms

```java
lock.tryLock(5, TimeUnit.SECONDS);
```

If the lock is unavailable after 5 seconds, the thread can proceed with alternative logic.

---

# How to Identify Deadlock

## Using jstack

Find Java process:

```bash
jps
```

Get thread dump:

```bash
jstack <PID>
```

Deadlock output:

```text
Found one Java-level deadlock:
```

This is one of the most common approaches in production.

---

## Using Thread Dump

```bash
kill -3 <PID>
```

or

```text
jstack PID
```

Look for:

```text
BLOCKED
waiting to lock
Found one Java-level deadlock
```

---

## Using VisualVM

- Open VisualVM
- Connect to JVM
- Go to Threads tab
- Detect deadlocked threads

---

## Using JConsole

- Connect to JVM
- Open Threads section
- Detect deadlock

---

# Deadlock vs Starvation

| Deadlock | Starvation |
|-----------|------------|
| Threads wait forever | Thread keeps waiting for CPU/resources |
| Caused by lock dependency | Caused by unfair scheduling |
| No thread progresses | Some threads progress |
| Permanent blocking | Delayed execution |

---

# Interview Questions

### 1. What is a deadlock?

**Answer:**

A deadlock occurs when two or more threads are waiting for resources held by each other, causing all involved threads to block indefinitely.

---

### 2. What causes deadlock?

**Answer:**

The main causes are:
- Mutual exclusion
- Hold and wait
- No preemption
- Circular wait

---

### 3. How can deadlock be prevented?

**Answer:**

- Acquire locks in a fixed order
- Use `tryLock()`
- Avoid nested locking
- Use lock timeouts

---

### 4. How do you identify deadlock in production?

**Answer:**

The most common approach is generating a thread dump using:

```bash
jstack <PID>
```

and looking for:

```text
Found one Java-level deadlock
```

You can also use VisualVM or JConsole.

---

# Interview One-Liner

> A deadlock occurs when two or more threads hold resources and wait indefinitely for each other's locks, causing the application to stop making progress.


# Volatile Keyword in Java

The `volatile` keyword is used to ensure that changes made by one thread to a variable are immediately visible to other threads.

```java
private volatile boolean running = true;
```

---

# Why Do We Need volatile?

In a multithreaded environment, each thread may maintain its own local CPU cache.

Without `volatile`, one thread may update a variable, but other threads might continue reading an old cached value.

---

## Example Without volatile

```java
class Task {

    private boolean running = true;

    public void stop() {
        running = false;
    }

    public void run() {
        while (running) {
            // keep working
        }
        System.out.println("Stopped");
    }
}
```

### Problem

```text
Thread-1 executes run()
Thread-2 executes stop()
```

Thread-2 changes:

```java
running = false;
```

But Thread-1 may continue using a cached value:

```java
running = true
```

Result:

```text
Infinite loop
```

---

## Example With volatile

```java
class Task {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void run() {
        while (running) {
            // keep working
        }
        System.out.println("Stopped");
    }
}
```

Now when Thread-2 updates:

```java
running = false;
```

Thread-1 immediately sees the latest value.

---

# Key Concept 1: Visibility

`volatile` guarantees:

```text
Write by one thread
        ↓
Immediately visible to
all other threads
```

Example:

```java
private volatile boolean running;
```

When one thread modifies `running`, every other thread sees the updated value.

### Interview Point

> volatile provides visibility but not thread safety for compound operations.

---

# Key Concept 2: Not Atomicity

Many interview questions are based on this concept.

Consider:

```java
private volatile int count = 0;
```

and:

```java
count++;
```

Many developers think this is thread-safe because `count` is volatile.

It is NOT.

### Why?

`count++` is actually:

```text
1. Read count
2. Increment count
3. Write count
```

These are multiple operations.

Two threads can still interfere with each other.

Example:

```text
count = 5

Thread-1 reads 5
Thread-2 reads 5

Thread-1 writes 6
Thread-2 writes 6
```

Final value:

```text
6
```

Expected:

```text
7
```

A race condition still exists.

---

# How to Handle Atomic Operations?

Use:

```java
AtomicInteger count = new AtomicInteger();
```

```java
count.incrementAndGet();
```

or

```java
synchronized
```

or

```java
ReentrantLock
```

---

# volatile vs synchronized

| Feature | volatile | synchronized |
|----------|----------|-------------|
| Visibility | ✅ Yes | ✅ Yes |
| Atomicity | ❌ No | ✅ Yes |
| Locks Required | ❌ No | ✅ Yes |
| Thread Safety | Partial | Complete |
| Performance | Faster | Slower due to locking |
| Use Case | Status flags, configuration values | Critical sections, shared data updates |

---

## Example

### volatile

```java
private volatile boolean running = true;
```

Good for:

```text
Start/stop flags
Configuration switches
Shutdown signals
```

---

### synchronized

```java
public synchronized void increment() {
    count++;
}
```

Good for:

```text
Bank transactions
Counter updates
Inventory management
Shared resource modification
```

---

# When to Use volatile?

Use `volatile` when:

- Multiple threads read a variable
- One thread updates it occasionally
- No compound operations are performed

Examples:

```java
private volatile boolean shutdown;
private volatile boolean running;
private volatile int configVersion;
```

---

# When NOT to Use volatile?

Avoid using `volatile` for:

```java
count++;
balance -= 1000;
total += amount;
```

These operations require atomicity.

Use:

```java
AtomicInteger
synchronized
ReentrantLock
```

instead.

---

# Interview Questions

### 1. What is volatile?

**Answer:**

`volatile` is a keyword that guarantees visibility of changes to a variable across threads by forcing reads and writes from main memory.

---

### 2. Does volatile provide thread safety?

**Answer:**

No. It provides visibility but does not make compound operations atomic.

---

### 3. Is `count++` thread-safe if count is volatile?

**Answer:**

No. `count++` involves multiple steps (read, increment, write), so race conditions can still occur.

---

### 4. volatile vs synchronized?

**Answer:**

- `volatile` provides visibility only.
- `synchronized` provides both visibility and atomicity through locking.
atomicity means that an operation (or a sequence of operations) executes as a single, indivisible unit of work.The operation cannot be interrupted or paused midway by another thread.

---

# Interview One-Liner

> `volatile` ensures that changes made by one thread are immediately visible to other threads, but it does not make operations atomic. For thread-safe updates to shared data, use `synchronized`, `ReentrantLock`, or atomic classes like `AtomicInteger`.


# Atomic Classes in Java

Package:

```java
java.util.concurrent.atomic
```

Atomic classes provide **lock-free**, **thread-safe**, and **atomic operations** on variables.

They are designed to solve concurrency problems without using `synchronized` blocks or explicit locks.

---

# What is an Atomic Operation?

An atomic operation is performed as a **single, indivisible unit of work**.

```text
Either complete entirely
OR
Do not happen at all
```

No thread can observe the operation in a partially completed state.

---

# Common Atomic Classes

## 1. AtomicInteger

Thread-safe integer operations.

```java
AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

Methods:

```java
incrementAndGet()
decrementAndGet()
getAndIncrement()
getAndDecrement()
addAndGet()
get()
set()
```

---

## 2. AtomicLong

Thread-safe long operations.

```java
AtomicLong total = new AtomicLong(100);

total.incrementAndGet();
```

Useful when dealing with:

- Counters
- Metrics
- Request counts
- Large numeric values

---

## 3. AtomicReference

Provides atomic updates for object references.

```java
AtomicReference<String> ref =
        new AtomicReference<>("Java");

ref.set("Spring Boot");
```

Example:

```java
AtomicReference<User> currentUser =
        new AtomicReference<>();
```

Useful when multiple threads need to update a shared object reference safely.

---

# Example Using AtomicInteger

```java
AtomicInteger count = new AtomicInteger();

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        count.incrementAndGet();
    }
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        count.incrementAndGet();
    }
});

t1.start();
t2.start();

t1.join();
t2.join();

System.out.println(count.get());
```

### Output

```text
2000
```

Always correct because the operation is atomic.

---

# How AtomicInteger Works Internally?

Atomic classes use a hardware-level mechanism called:

```text
CAS (Compare-And-Swap)
```

### CAS Workflow

```text
1. Read current value
2. Compare with expected value
3. Update if value matches
4. Retry if another thread changed it
```

Example:

```text
Current Value = 5

Thread wants:
5 -> 6

If current value is still 5
    Update to 6
Else
    Retry
```

This avoids traditional locking.

---

# AtomicInteger vs synchronized

## Using synchronized

```java
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

### Pros

- Easy to understand
- Works for complex operations

### Cons

- Uses locking
- Threads may block
- More context switching
- Lower performance under heavy contention

---

## Using AtomicInteger

```java
AtomicInteger count = new AtomicInteger();

count.incrementAndGet();
```

### Pros

- Lock-free
- Faster
- Better scalability
- No thread blocking

### Cons

- Suitable only for simple atomic operations

---

# AtomicInteger vs synchronized

| Feature | AtomicInteger | synchronized |
|----------|---------------|-------------|
| Thread Safe | ✅ Yes | ✅ Yes |
| Uses Lock | ❌ No | ✅ Yes |
| Blocking | ❌ No | ✅ Yes |
| Performance | Faster | Slower |
| Uses CAS | ✅ Yes | ❌ No |
| Complex Operations | ❌ Limited | ✅ Yes |

---

# When to Use AtomicInteger?

Use AtomicInteger for:

```text
Counters
Request counts
Page views
Metrics
Sequence generators
Rate limiting
```

Example:

```java
AtomicInteger requestCount =
        new AtomicInteger();
```

---

# When NOT to Use AtomicInteger?

Suppose:

```java
if(balance >= amount) {
    balance -= amount;
}
```

This is a multi-step business operation.

For such scenarios use:

```java
synchronized
ReentrantLock
Database locking
```

because multiple values and checks need to remain consistent.

---

# Real Spring Boot Example

API request counter:

```java
@RestController
public class UserController {

    private AtomicInteger requestCount =
            new AtomicInteger();

    @GetMapping("/users")
    public List<User> getUsers() {

        requestCount.incrementAndGet();

        return userService.getUsers();
    }
}
```

Every request safely increments the counter.

---

# Interview Question

## Why AtomicInteger instead of synchronized?

### Answer

`AtomicInteger` provides thread-safe operations without using locks. It uses the CAS (Compare-And-Swap) mechanism internally, which avoids thread blocking and context switching. As a result, it generally performs better than `synchronized` for simple atomic operations such as counters and sequence numbers.

---

# Interview Questions

### 1. What are Atomic Classes?

**Answer:**

Atomic classes provide thread-safe, lock-free operations on variables using CAS (Compare-And-Swap).

---

### 2. What package contains Atomic Classes?

```java
java.util.concurrent.atomic
```

---

### 3. Is AtomicInteger thread-safe?

**Answer:**

Yes, AtomicInteger performs atomic updates using CAS and is thread-safe.

---

# Executor Framework in Java

The **Executor Framework** is a high-level API provided by Java to manage and execute threads efficiently.

Package:

```java
java.util.concurrent
```

Instead of creating and managing threads manually, we submit tasks to an executor, which handles thread creation, scheduling, reuse, and lifecycle management.

---

# Why Executor Framework?

Without Executor Framework:

```java
Thread t1 = new Thread(task);
t1.start();

Thread t2 = new Thread(task);
t2.start();

Thread t3 = new Thread(task);
t3.start();
```

Problems:

- Too many threads created
- High memory usage
- Expensive thread creation
- Difficult lifecycle management
- Poor scalability

Executor Framework solves these issues using **thread pools**.

---

# Core Interfaces

## 1. Executor

The simplest interface.

```java
public interface Executor {
    void execute(Runnable command);
}
```

Example:

```java
Executor executor =
        Executors.newSingleThreadExecutor();

executor.execute(() ->
        System.out.println("Task executed"));
```

### Purpose

- Executes tasks
- Hides thread management

---

## 2. ExecutorService

Extends `Executor`.

```java
ExecutorService service =
        Executors.newFixedThreadPool(5);
```

Provides:

- Task submission
- Thread pool management
- Shutdown methods
- Future support

---

## 3. ScheduledExecutorService

Used for delayed and periodic tasks.

```java
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(2);
```

Example:

```java
scheduler.schedule(
        () -> System.out.println("Executed"),
        5,
        TimeUnit.SECONDS);
```

Runs after 5 seconds.

---

# Common Thread Pools

## Fixed Thread Pool

```java
ExecutorService service =
        Executors.newFixedThreadPool(5);
```

Characteristics:

```text
Fixed number of threads
Reusable threads
Extra tasks wait in queue
```

Best for:

```text
REST APIs
Database operations
Backend services
```

---

## Cached Thread Pool

```java
ExecutorService service =
        Executors.newCachedThreadPool();
```

Characteristics:

```text
Creates threads as needed
Reuses idle threads
Can create many threads
```

Best for:

```text
Short-lived tasks
Sporadic workloads
```

---

## Single Thread Executor

```java
ExecutorService service =
        Executors.newSingleThreadExecutor();
```

Characteristics:

```text
Only one worker thread
Tasks execute sequentially
```

Best for:

```text
Ordered processing
Logging
File writing
```

---

## Scheduled Thread Pool

```java
ScheduledExecutorService service =
        Executors.newScheduledThreadPool(2);
```

Best for:

```text
Cron-like jobs
Delayed execution
Periodic tasks
```

---

# Important Methods

## execute()

Used for `Runnable`.

```java
service.execute(() -> {
    System.out.println("Task");
});
```

### Characteristics

- Returns nothing
- Suitable when result is not required

---

## submit()

Used for `Runnable` or `Callable`.

```java
Future<Integer> future =
        service.submit(() -> 100);
```

### Characteristics

- Returns `Future`
- Supports asynchronous result retrieval

---

## execute() vs submit()

### execute()

```java
service.execute(task);
```

- No return value
- Runnable only

### submit()

```java
Future<Integer> future =
        service.submit(task);
```

- Returns `Future`
- Supports Runnable and Callable

---

# shutdown()

Gracefully shuts down the executor.

```java
service.shutdown();
```

Behavior:

```text
Stops accepting new tasks
Completes already submitted tasks
```

---

# shutdownNow()

Forcefully shuts down the executor.

```java
service.shutdownNow();
```

Behavior:

```text
Attempts to stop running tasks
Returns pending tasks
Interrupts worker threads
```

---

# Complete Example

```java
ExecutorService service =
        Executors.newFixedThreadPool(5);

service.submit(() -> {
    System.out.println(
            Thread.currentThread().getName());
});

service.shutdown();
```

Output:

```text
pool-1-thread-1
```

---

# How Thread Pool Works

```text
Task 1 ----\
Task 2 -----\
Task 3 -------> Queue
Task 4 -----/
Task 5 ----/

         |
         v

    Thread Pool
   -------------
   Worker-1
   Worker-2
   Worker-3
   Worker-4
   Worker-5
```

Threads are reused instead of being created repeatedly.

---

# Interview Question

## Why Not Create Threads Manually?

### Answer

Creating threads manually is expensive because thread creation, scheduling, and destruction consume CPU and memory. The Executor Framework uses thread pools to reuse existing threads, improving performance, scalability, and resource utilisation while simplifying thread management.

---

# Benefits of Executor Framework

- Thread reuse
- Better performance
- Improved scalability
- Centralised thread management
- Supports Callable and Future
- Graceful shutdown support
- Easier maintenance

---

# Real Spring Boot Example

```java
@Service
public class UserService {

    private final ExecutorService executor =
            Executors.newFixedThreadPool(10);

    public Future<User> getUser(Long id) {

        return executor.submit(
                () -> userRepository.findById(id)
                                    .orElse(null));
    }
}
```

---

# Interview Questions

### 1. What is Executor Framework?

**Answer:**

Executor Framework is a Java concurrency framework that manages and executes asynchronous tasks using thread pools.

---

### 2. Executor vs ExecutorService?

**Answer:**

- `Executor` only executes tasks.
- `ExecutorService` executes tasks and provides lifecycle management, shutdown support, and Future integration

# Thread Pool Types in Java

A **Thread Pool** is a collection of reusable worker threads managed by the Executor Framework.

Instead of creating a new thread for every task, tasks are submitted to a thread pool, which reuses existing threads.

---

# 1. Fixed Thread Pool

Creates a fixed number of threads.

```java
ExecutorService service =
        Executors.newFixedThreadPool(5);
```

### Characteristics

```text
Fixed number of worker threads
Threads are reused
Extra tasks wait in a queue
```

### Example

```java
ExecutorService service =
        Executors.newFixedThreadPool(3);

for(int i = 1; i <= 10; i++) {
    int id = i;

    service.submit(() ->
        System.out.println(
            "Task " + id +
            " executed by " +
            Thread.currentThread().getName()));
}

service.shutdown();
```

### Use Cases

- REST APIs
- Database operations
- Backend services
- Microservices

### Advantages

- Predictable resource usage
- Prevents excessive thread creation
- Better system stability

### Disadvantages

- Tasks may wait if all threads are busy

---

# 2. Cached Thread Pool

Creates threads as needed.

```java
ExecutorService service =
        Executors.newCachedThreadPool();
```

### Characteristics

```text
No fixed size
Creates new threads when required
Reuses idle threads
Idle threads removed after 60 seconds
```

### Example

```java
ExecutorService service =
        Executors.newCachedThreadPool();

for(int i = 1; i <= 100; i++) {
    service.submit(() ->
        System.out.println(
            Thread.currentThread().getName()));
}

service.shutdown();
```

### Use Cases

- Short-lived tasks
- Lightweight asynchronous jobs
- Sporadic workloads

### Advantages

- Highly flexible
- No task queue waiting

### Disadvantages

```text
Can create too many threads
High memory usage
Risk of OutOfMemoryError
```

---

# 3. Single Thread Executor

Uses exactly one worker thread.

```java
ExecutorService service =
        Executors.newSingleThreadExecutor();
```

### Characteristics

```text
Only one thread executes tasks
Tasks run sequentially
Order is preserved
```

### Example

```java
ExecutorService service =
        Executors.newSingleThreadExecutor();

service.submit(() -> System.out.println("Task 1"));
service.submit(() -> System.out.println("Task 2"));
service.submit(() -> System.out.println("Task 3"));
```

### Output

```text
Task 1
Task 2
Task 3
```

### Use Cases

- File writing
- Logging
- Sequential processing

---

# 4. Scheduled Thread Pool

Used for delayed and recurring tasks.

```java
ScheduledExecutorService service =
        Executors.newScheduledThreadPool(2);
```

### Run Once After Delay

```java
service.schedule(
        () -> System.out.println("Executed"),
        5,
        TimeUnit.SECONDS);
```

### Run Periodically

```java
service.scheduleAtFixedRate(
        () -> System.out.println("Heartbeat"),
        0,
        10,
        TimeUnit.SECONDS);
```

### Use Cases

- Scheduler jobs
- Cache cleanup
- Health checks
- Periodic reports

---

# Comparison of Thread Pool Types

| Thread Pool | Size | Queue | Use Case |
|------------|------|--------|----------|
| FixedThreadPool | Fixed | Yes | REST APIs, DB calls |
| CachedThreadPool | Dynamic | No | Short-lived tasks |
| SingleThreadExecutor | 1 | Yes | Sequential processing |
| ScheduledThreadPool | Fixed | Yes | Scheduled jobs |

---

# Fixed Thread Pool vs Cached Thread Pool

This is a very common interview question.

## Fixed Thread Pool

```java
Executors.newFixedThreadPool(5);
```

### Characteristics

```text
Fixed number of threads
Tasks wait in queue
Predictable memory usage
```

Example:

```text
Pool Size = 5

10 tasks submitted

5 execute immediately
5 wait in queue
```

---

## Cached Thread Pool

```java
Executors.newCachedThreadPool();
```

### Characteristics

```text
Creates threads on demand
No upper limit
No queue waiting
```

Example:

```text
100 tasks submitted

100 threads may be created
```

---

## Difference

| Feature | Fixed Thread Pool | Cached Thread Pool |
|----------|------------------|-------------------|
| Thread Count | Fixed | Dynamic |
| Task Queue | Yes | No |
| Memory Usage | Predictable | Unpredictable |
| Scalability | Controlled | Aggressive |
| Risk of Too Many Threads | Low | High |
| Best Use Case | Backend APIs | Short-lived tasks |

---

# Which One is Preferred in Spring Boot Applications?

Most backend systems use:

```java
Executors.newFixedThreadPool()
```

or custom:

```java
ThreadPoolTaskExecutor
```

because:

- Better resource control
- Predictable performance
- Prevents thread explosion
- Suitable for API and database workloads

---

# Interview Questions

### 1. What are the different thread pool types in Java?

**Answer:**

- FixedThreadPool
- CachedThreadPool
- SingleThreadExecutor
- ScheduledThreadPool

---

### 2. Fixed Thread Pool vs Cached Thread Pool?

**Answer:**

FixedThreadPool has a fixed number of threads and queues extra tasks, providing predictable resource usage. CachedThreadPool creates threads dynamically as needed, offering flexibility but potentially creating too many threads and consuming more resources.

---

### 3. Which thread pool is commonly used in Spring Boot?

**Answer:**

FixedThreadPool or `ThreadPoolTaskExecutor` because they provide controlled concurrency and better resource management.

---

### 4. When should we use ScheduledThreadPool?

**Answer:**

For delayed and periodic tasks such as scheduled jobs, health checks, report generation, and cache cleanup.

---

# Interview One-Liner

> A thread pool reuses worker threads to execute tasks efficiently. FixedThreadPool provides controlled concurrency, CachedThreadPool creates threads dynamically, SingleThreadExecutor executes tasks sequentially, and ScheduledThreadPool is used for delayed or periodic execution.


# Locks API in Java

Package:

```java
java.util.concurrent.locks
```

The Locks API provides more advanced and flexible locking mechanisms than the `synchronized` keyword.

It is commonly used in high-concurrency applications where greater control over locking is required.

---

# Why Locks API?

Using `synchronized`:

```java
public synchronized void increment() {
    count++;
}
```

works well for simple cases but provides limited control.

The Locks API offers additional features such as:

- Explicit lock management
- Fair locking
- Interruptible locking
- Timeout support
- Read-write locking

---

# 1. ReentrantLock

`ReentrantLock` is the most commonly used lock implementation.

```java
Lock lock = new ReentrantLock();
```

Example:

```java
Lock lock = new ReentrantLock();

lock.lock();

try {
    count++;
} finally {
    lock.unlock();
}
```

### Why "Reentrant"?

A thread that already owns the lock can acquire it again.

```java
class Example {

    private Lock lock = new ReentrantLock();

    public void method1() {
        lock.lock();

        try {
            method2();
        } finally {
            lock.unlock();
        }
    }

    public void method2() {
        lock.lock();

        try {
            System.out.println("Inside method2");
        } finally {
            lock.unlock();
        }
    }
}
```

The same thread can enter multiple locked sections without deadlocking itself.

---

## Important Methods

### lock()

Acquires the lock.

```java
lock.lock();
```

If the lock is unavailable, the thread waits.

---

### unlock()

Releases the lock.

```java
lock.unlock();
```

Always use inside a `finally` block.

---

### tryLock()

Attempts to acquire the lock immediately.

```java
if(lock.tryLock()) {
    try {
        // critical section
    } finally {
        lock.unlock();
    }
}
```

If lock is unavailable:

```text
Returns false
```

instead of blocking.

---

### tryLock(timeout)

Waits for a specific time.

```java
lock.tryLock(5, TimeUnit.SECONDS);
```

Useful for avoiding deadlocks.

---

### lockInterruptibly()

Allows interruption while waiting.

```java
lock.lockInterruptibly();
```

Unlike `synchronized`, a waiting thread can be interrupted.

---

# 2. ReadWriteLock

Used when:

```text
Many reads
Few writes
```

Package:

```java
java.util.concurrent.locks.ReadWriteLock
```

Implementation:

```java
ReadWriteLock lock =
        new ReentrantReadWriteLock();
```

---

## Read Lock

Multiple threads can read simultaneously.

```java
lock.readLock().lock();

try {
    return data;
} finally {
    lock.readLock().unlock();
}
```

---

## Write Lock

Only one thread can write.

```java
lock.writeLock().lock();

try {
    data = newValue;
} finally {
    lock.writeLock().unlock();
}
```

---

## Example

```java
ReadWriteLock rwLock =
        new ReentrantReadWriteLock();
```

### Multiple Readers

```text
Reader-1 → Allowed
Reader-2 → Allowed
Reader-3 → Allowed
```

All can execute simultaneously.

### Writer

```text
Writer-1 → Gets exclusive access
```

No readers or writers are allowed during writing.

---

## Use Cases

- Caching systems
- Configuration data
- Product catalog services
- Reference data lookup

---

# ReentrantLock vs synchronized

This is one of the most frequently asked interview questions.

## synchronized

```java
public synchronized void increment() {
    count++;
}
```

### Characteristics

- Built into Java language
- Automatic lock release
- Easy to use
- Less flexible

---

## ReentrantLock

```java
Lock lock = new ReentrantLock();

lock.lock();

try {
    count++;
} finally {
    lock.unlock();
}
```

### Characteristics

- Explicit lock management
- More flexible
- Supports timeout
- Supports fairness
- Supports interruption

---

# Comparison

| Feature | synchronized | ReentrantLock |
|----------|-------------|---------------|
| Lock Acquisition | Automatic | Manual |
| Lock Release | Automatic | Manual |
| tryLock() | ❌ No | ✅ Yes |
| Timeout Support | ❌ No | ✅ Yes |
| Interruptible Locking | ❌ No | ✅ Yes |
| Fairness Policy | ❌ No | ✅ Yes |
| Read/Write Support | ❌ No | ✅ With ReadWriteLock |
| Simplicity | ✅ Easy | ❌ More Code |

---

# When to Use synchronized?

Use for:

```text
Simple thread-safety requirements
Small critical sections
Basic shared data protection
```

Example:

```java
public synchronized void increment() {
    count++;
}
```

---

# When to Use ReentrantLock?

Use when you need:

```text
Timeout support
tryLock()
Fair locking
Interruptible locks
Advanced concurrency control
```

Example:

```java
if(lock.tryLock()) {
    try {
        process();
    } finally {
        lock.unlock();
    }
}
```

---

# Real Spring Boot Example

Protecting an in-memory cache:

```java
private final Lock lock =
        new ReentrantLock();

public void updateCache() {

    lock.lock();

    try {
        cache.put("key", "value");
    } finally {
        lock.unlock();
    }
}
```

---

# Interview Questions

### 1. What is ReentrantLock?

**Answer:**

`ReentrantLock` is an explicit lock implementation that provides all capabilities of `synchronized` along with advanced features such as `tryLock()`, fairness policies, timeout support, and interruptible locking.

---

### 2. What is ReadWriteLock?

**Answer:**

`ReadWriteLock` separates read and write operations. Multiple threads can read simultaneously, but only one thread can write at a time.

---

### 3. Why is it called ReentrantLock?

**Answer:**

Because a thread that already owns the lock can acquire it again without causing a deadlock.

---

### 4. ReentrantLock vs synchronized?

**Answer:**

Both provide thread safety. However, `ReentrantLock` offers additional features such as `tryLock()`, timeout support, fairness control, and interruptible locking, making it more flexible than `synchronized`.

---

### 5. Why must unlock() be placed inside finally?

**Answer:**

To ensure the lock is released even if an exception occurs, preventing lock leaks and potential deadlocks.

---

# Interview One-Liner

> `ReentrantLock` is a more flexible alternative to `synchronized`, providing advanced features such as `tryLock()`, timeout support, interruptible locking, and fairness policies, while `ReadWriteLock` improves performance by allowing multiple concurrent readers and exclusive writers.


# wait(), notify(), notifyAll() in Java

These methods are used for **inter-thread communication**.

They allow threads to coordinate with each other when working on shared resources.

All three methods belong to the `Object` class.

```java
wait()
notify()
notifyAll()
```

---

# Monitor Lock

Every Java object has an associated **monitor lock** (unique lock).

Before calling:

```java
wait()
notify()
notifyAll()
```

a thread must own the object's monitor lock.

Otherwise:

```java
IllegalMonitorStateException
```

will occur.

Example:

```java
synchronized (lock) {
    lock.wait();
}
```

---

# 1. wait()

The `wait()` method causes the current thread to:

- Release the monitor lock
- Enter WAITING state
- Wait until another thread notifies it

Example:

```java
synchronized (lock) {

    while (!condition) {
        lock.wait();
    }

    // continue execution
}
```

---

## What Happens Internally?

```text
Thread acquires lock
        ↓
Calls wait()
        ↓
Releases lock
        ↓
Moves to WAITING state
        ↓
Another thread calls notify()
        ↓
Thread becomes RUNNABLE
        ↓
Re-acquires lock
        ↓
Continues execution
```

---

# 2. notify()

Wakes up **one waiting thread**.

```java
synchronized (lock) {
    lock.notify();
}
```

### Important

```text
Only one waiting thread is selected
Selection is JVM dependent
```

No guarantee about which thread will wake up.

---

# 3. notifyAll()

Wakes up **all waiting threads**.

```java
synchronized (lock) {
    lock.notifyAll();
}
```

### Important

```text
All threads wake up
Only one can acquire the lock at a time
Others wait for the lock
```

---

# Producer Consumer Problem

This is the most common interview use case.

---

## Scenario

### Producer

Adds items to a buffer.

### Consumer

Removes items from the buffer.

Rules:

```text
If buffer is full
    Producer waits

If buffer is empty
    Consumer waits
```

---

## Example

```java
class SharedResource {

    private boolean available = false;

    public synchronized void produce()
            throws InterruptedException {

        while (available) {
            wait();
        }

        System.out.println("Produced");

        available = true;

        notify();
    }

    public synchronized void consume()
            throws InterruptedException {

        while (!available) {
            wait();
        }

        System.out.println("Consumed");

        available = false;

        notify();
    }
}
```

---

## Flow

```text
Producer creates item
        ↓
notify()
        ↓
Consumer wakes up
        ↓
Consumes item
        ↓
notify()
        ↓
Producer wakes up
```

---

# wait() vs notify()

### wait()

```java
lock.wait();
```

- Releases lock
- Moves thread to WAITING state

### notify()

```java
lock.notify();
```

- Wakes one waiting thread
- Does not release lock immediately

---

# notify() vs notifyAll()

## notify()

```java
notify();
```

```text
Wakes one thread
```

Example:

```text
Waiting Threads:
T1
T2
T3

notify()

Only one thread wakes up
```

---

## notifyAll()

```java
notifyAll();
```

```text
Wakes all waiting threads
```

Example:

```text
Waiting Threads:
T1
T2
T3

notifyAll()

T1 wakes up
T2 wakes up
T3 wakes up
```

---

# sleep() vs wait()

This is an extremely common interview question.

## sleep()

```java
Thread.sleep(5000);
```

### Characteristics

- Belongs to `Thread` class
- Does NOT release lock
- Used for pausing execution
- Time-based

Example:

```java
synchronized (lock) {

    Thread.sleep(5000);
}
```

The lock is still held for 5 seconds.

---

## wait()

```java
lock.wait();
```

### Characteristics

- Belongs to `Object` class
- Releases the lock
- Used for inter-thread communication
- Requires notification

Example:

```java
synchronized (lock) {

    lock.wait();
}
```

The lock is released immediately.

---

# sleep() vs wait() Comparison

| Feature | sleep() | wait() |
|----------|----------|---------|
| Class | Thread | Object |
| Releases Lock | ❌ No | ✅ Yes |
| Purpose | Pause thread | Inter-thread communication |
| Requires synchronized | ❌ No | ✅ Yes |
| Wake-up Mechanism | Time-based | notify()/notifyAll() |
| Thread State | TIMED_WAITING | WAITING/TIMED_WAITING |

---

# Interview Questions

### 1. Why are wait(), notify(), and notifyAll() in Object instead of Thread?

**Answer:**

Because they operate on an object's monitor lock. Every object has a monitor, whereas a thread does not own every lock.

---

### 2. Can wait() be called outside a synchronized block?

**Answer:**

No.

Otherwise:

```java
IllegalMonitorStateException
```

is thrown.

---

### 3. Does wait() release the lock?

**Answer:**

Yes. The thread releases the monitor lock and enters the waiting state.

---

### 4. Does sleep() release the lock?

**Answer:**

No. The thread pauses execution but continues holding the lock.

---

### 5. notify() vs notifyAll()?

**Answer:**

- `notify()` wakes one waiting thread.
- `notifyAll()` wakes all waiting threads.

---

# Interview One-Liner

> `wait()`, `notify()`, and `notifyAll()` are Object-level methods used for inter-thread communication

# CountDownLatch in Java Concurrency

`CountDownLatch` is a synchronization aid from the `java.util.concurrent` package introduced in Java 5. It enables one or more threads to pause execution and wait until a set of operations being performed by other threads complete.

---

## 1. Core Mechanics

A `CountDownLatch` is initialized with a specific **count**. 

```java
CountDownLatch latch = new CountDownLatch(3);
```

The core operations are based on three main behaviors:

1. **`await()`**: Calling this method causes the calling thread to block until the internal count reaches zero (or until the thread is interrupted).
2. **`countDown()`**: Each call to this method decrements the internal counter by `1`. Calling `countDown()` does **not** block the worker thread; it continues its execution immediately.
3. **Release**: When the counter reaches `0`, all waiting threads blocked by `await()` are unblocked and can continue execution.

> **Important:** A `CountDownLatch` is a **one-time use barrier**. The counter cannot be reset or reused. If you need a reusable synchronization barrier, consider `CyclicBarrier` or `Phaser`.

---

## 2. Internal Implementation (AQS)

`CountDownLatch` is implemented using **AbstractQueuedSynchronizer (AQS)**, Java's foundation for synchronized constructs.

* **State Representation**: The initial count passed to the constructor is stored in the AQS state variable (`setState(count)`).
* **`countDown()` Mechanism**: It invokes `releaseShared(1)`, which uses Atomic CAS (Compare-And-Swap) operations to safely decrement the AQS state without locking.
* **`await()` Mechanism**: It calls `acquireSharedInterruptibly(1)`. If state $> 0$, the thread is added to the AQS sync queue and parked using `LockSupport.park()`.
* **Unparking**: When the count reaches `0`, the thread executing the final `countDown()` calls `releaseShared()`, which unparks all queued threads in sequence.

---

## 3. Key Use Cases

1. **Application Startup / Parallel Initialization**: Ensuring dependent subsystems (database connection pool, cache warmup, message broker listener) finish initializing before the HTTP server starts accepting traffic.
2. **Parallel Task Decomposition**: Dividing a large task across multiple worker threads and waiting for all sub-tasks to complete before aggregating results.
3. **Simultaneous Task Execution (Start Signal)**: Initializing a `CountDownLatch(1)` as a "starting gun" so multiple worker threads block at `await()` and start execution simultaneously when `countDown()` is called once.

---



---

## 5. Summary & Best Practices

* **Always put `countDown()` in `finally`**: If a worker thread throws an unhandled exception before calling `countDown()`, the waiting thread may block forever.
* **Prefer Overloaded `await(timeout, unit)`**: Avoid using indefinite `await()` calls in production to prevent threads from hanging indefinitely when tasks fail silenty.
* **Latch Count vs Thread Count**: The count does not necessarily equal the number of threads. A single thread can call `countDown()` multiple times, or $N$ threads can each call it once.

# CyclicBarrier in Java Concurrency

`CyclicBarrier` is a synchronization construct from the `java.util.concurrent` package introduced in Java 5. It allows a set of threads to wait for each other to reach a common barrier point before continuing execution. 

Unlike `CountDownLatch`, which is designed for one thread waiting for $N$ completion events, `CyclicBarrier` is designed for $N$ threads waiting for **each other**.

---

## 1. Core Mechanics

A `CyclicBarrier` is initialized with the number of participating threads ("parties"):

```java
// Barrier for 3 threads without a barrier action
CyclicBarrier barrier = new CyclicBarrier(3);

// Barrier with an optional action executed once all threads arrive
CyclicBarrier barrierWithAction = new CyclicBarrier(3, () -> {
    System.out.println("All threads reached barrier. Executing barrier action...");
});
```

### Core Operations

1. **`await()`**: Each thread calls `barrier.await()` upon completing its portion of work. This call blocks the thread until all parties have invoked `await()`.
2. **Tripping**: When the last required thread calls `await()`, the barrier "trips":
   * If a barrier action `Runnable` was provided, the last thread to arrive executes it.
   * All waiting threads are unblocked simultaneously.
3. **Automatic Reset (Cyclic)**: Once tripped, the internal count resets back to its initial value. The same `CyclicBarrier` instance can be reused across multiple iterations or pipeline phases.

---

## 2. Internal Implementation Details

Unlike `CountDownLatch` (which directly relies on AQS shared state), `CyclicBarrier` uses explicit locks and conditions:

* **Locking Mechanism**: Internally guarded by a `ReentrantLock` and a single `Condition` variable (`trip`).
* **Generation Counter**: Tracks barrier cycles via a `Generation` inner class. Each time the barrier trips or resets, a new generation is created.
* **Broken Barrier Handling**: If any waiting thread is interrupted or experiences a timeout during `await()`, the current generation is marked as "broken", and a `BrokenBarrierException` is thrown to all other waiting threads to prevent indefinite deadlocks.

---

## 3. Production Code Example: Multi-Phase Processing Pipeline

Below is a complete Java example demonstrating how $N$ worker threads synchronize across multiple phases using a single `CyclicBarrier`.

```java
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class ParallelPipelineDemo {

    public static void main(String[] args) {
        int workerCount = 3;

        // Post-barrier action executed whenever all workers complete a phase
        Runnable barrierAction = () -> 
            System.out.println("===> [Barrier Action] Phase complete. Merging intermediate state...\n");

        CyclicBarrier barrier = new CyclicBarrier(workerCount, barrierAction);
        ExecutorService executor = Executors.newFixedThreadPool(workerCount);

        for (int i = 1; i <= workerCount; i++) {
            executor.submit(new WorkerTask("Worker-" + i, barrier));
        }

        executor.shutdown();
    }
}

class WorkerTask implements Runnable {
    private final String workerName;
    private final CyclicBarrier barrier;

    public WorkerTask(String workerName, CyclicBarrier barrier) {
        this.workerName = workerName;
        this.barrier = barrier;
    }

    @Override
    public void run() {
        try {
            // --- PHASE 1 ---
            System.out.println(workerName + " starting Phase 1: Reading chunk...");
            Thread.sleep((long) (Math.random() * 1000 + 500));
            System.out.println(workerName + " finished Phase 1. Waiting at barrier...");
            
            // Block until all workers finish Phase 1
            barrier.await();

            // --- PHASE 2 (Reusing the same barrier) ---
            System.out.println(workerName + " starting Phase 2: Transforming data...");
            Thread.sleep((long) (Math.random() * 1000 + 500));
            System.out.println(workerName + " finished Phase 2. Waiting at barrier...");
            
            // Block until all workers finish Phase 2
            barrier.await();

            System.out.println(workerName + " completed processing!");

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            System.err.println(workerName + " was interrupted.");
        } catch (Exception e) {
            System.err.println(workerName + " encountered barrier failure: " + e.getMessage());
        }
    }
}
```

---

## 4. CyclicBarrier vs CountDownLatch

| Feature | `CyclicBarrier` | `CountDownLatch` |
| :--- | :--- | :--- |
| **Primary Intent** | $N$ threads wait for each other | One thread waits for $N$ operations |
| **Reusability** | **Reusable** (resets automatically) | **One-time use** (cannot be reset) |
| **Worker Behavior** | Threads **block** at `await()` | Threads call `countDown()` and **continue** |
| **Barrier Action** | Optional `Runnable` runs on trip | No native support |
| **Internal Guard** | `ReentrantLock` + `Condition` | AQS Shared Acquire/Release |

---

## 5. Best Practices & Pitfalls

* **Match Party Count to Threads**: Ensure the number of threads reaching the barrier equals or exceeds `parties`. If fewer threads call `await()`, all waiting threads will block indefinitely.
* **Always Handle `BrokenBarrierException`**: If one thread fails or aborts, catch `BrokenBarrierException` in remaining threads to perform cleanup gracefully.
* **Use Timeouts for Safety**: Prefer `barrier.await(timeout, timeUnit)` in production code to avoid permanent thread exhaustion in failure scenarios.

# Semaphore in Java

A **Semaphore** is a synchronization mechanism used to control access to a limited number of resources. It maintains a set of permits, and threads must acquire a permit before accessing the resource.

## Creating a Semaphore

```java
Semaphore semaphore = new Semaphore(3);
```

Here, the semaphore has **3 permits**, meaning at most **3 threads** can access the shared resource simultaneously. Any additional threads will wait until a permit is released.

---

## Example

```java
import java.util.concurrent.Semaphore;

public class SemaphoreExample {

    static Semaphore semaphore = new Semaphore(3);

    public static void main(String[] args) {

        for (int i = 1; i <= 6; i++) {
            int id = i;

            new Thread(() -> {
                try {
                    semaphore.acquire(); // take permit

                    System.out.println("Thread " + id + " acquired permit");

                    Thread.sleep(3000);

                    System.out.println("Thread " + id + " releasing permit");

                    semaphore.release(); // return permit

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }).start();
        }
    }
}
```

---

## Use Cases

### 1. Database Connection Pool
- If a pool contains 10 database connections, a semaphore with 10 permits ensures no more than 10 threads use connections at the same time.

### 2. Limited Resource Access
- Control access to printers, scanners, API rate-limited resources, or hardware devices.

### 3. Thread Throttling
- Limit the number of concurrent threads performing expensive operations.

### 4. API Request Limiting
- Restrict the number of simultaneous calls to an external service.

### 5. Producer-Consumer Systems
- Coordinate producers and consumers when a bounded resource or buffer is involved.

---

## Key Methods

| Method | Description |
|----------|-------------|
| `acquire()` | Acquires a permit and blocks if none are available |
| `release()` | Releases a permit |
| `tryAcquire()` | Attempts to acquire a permit without blocking |
| `tryAcquire(timeout, unit)` | Waits for a specified time to acquire a permit |
| `availablePermits()` | Returns the number of available permits |

---

## Semaphore vs Mutex

| Semaphore | Mutex |
|------------|--------|
| Can allow multiple threads simultaneously | Allows only one thread at a time |
| Uses permits (`n > 1`) | Single permit (`1`) |
| Suitable for resource pools | Suitable for critical sections |

### Semaphore as a Mutex

A semaphore with **1 permit** behaves similarly to a mutex:

```java
Semaphore mutex = new Semaphore(1);
```

This allows only one thread to enter the critical section at a time.

---

## Summary

- A semaphore controls access to a limited number of resources using permits.
- Threads call `acquire()` to obtain a permit and `release()` to return it.
- Useful for connection pools, resource management, throttling, and rate limiting.
- A semaphore with a single permit behaves like a mutex.

# Difference Between Semaphore and CountDownLatch

Both **Semaphore** and **CountDownLatch** are synchronization utilities from the `java.util.concurrent` package, but they serve different purposes.

## Key Difference

- **Semaphore** controls access to a limited number of resources using permits.
- **CountDownLatch** allows one or more threads to wait until a set of operations being performed by other threads completes.

---

## Comparison Table

| Feature | Semaphore | CountDownLatch |
|----------|-----------|----------------|
| Purpose | Control access to limited resources | Wait for tasks/events to complete |
| Mechanism | Permits | Counter |
| Initial Value | Number of permits | Count value |
| Can Be Reset | Permits can be released and reused | No, cannot be reset |
| Reusable | Yes | No (one-time use) |
| Main Methods | `acquire()`, `release()` | `await()`, `countDown()` |
| Thread Blocking | Blocks when no permits are available | Blocks until count reaches zero |
| Typical Use Case | Resource pool, rate limiting | Waiting for worker threads to finish |

---

## Semaphore Example

Allow only 3 threads to access a resource simultaneously.

```java
Semaphore semaphore = new Semaphore(3);

semaphore.acquire();  // Get permit

// Access shared resource

semaphore.release();  // Return permit
```

### Use Cases
- Database connection pool
- Printer pool
- API rate limiting
- Limiting concurrent requests

---

## CountDownLatch Example

Wait for 3 worker threads to complete before proceeding.

```java
CountDownLatch latch = new CountDownLatch(3);

new Thread(() -> {
    // Task
    latch.countDown();
}).start();

new Thread(() -> {
    // Task
    latch.countDown();
}).start();

new Thread(() -> {
    // Task
    latch.countDown();
}).start();

latch.await(); // Wait until count becomes 0
System.out.println("All tasks completed");
```

### Use Cases
- Waiting for multiple services to start
- Waiting for worker threads to finish
- Coordinating parallel processing tasks
- Integration and performance testing

---

## When Would You Choose One Over the Other?

### Choose Semaphore When:
You want to **limit concurrent access** to a resource.

Example:
- Only 10 database connections are available.
- Only 5 users can access a service simultaneously.
- Limit API calls to avoid overloading a system.

```java
Semaphore dbConnections = new Semaphore(10);
```

---

### Choose CountDownLatch When:
You want one thread to **wait until other threads complete their work**.

Example:
- Main thread should wait

# 19. ForkJoinPool

`ForkJoinPool` is a specialised thread pool introduced in Java 7 for parallel processing. It follows the **Divide and Conquer** approach, where a large task is recursively split into smaller subtasks, processed in parallel, and then combined to produce the final result.

The Fork/Join framework uses **work-stealing** to improve performance. If a worker thread becomes idle, it can steal tasks from other busy threads.

---

## How ForkJoinPool Works

1. **Fork**: Split a large task into smaller subtasks.
2. **Execute**: Run subtasks in parallel.
3. **Join**: Combine results from completed subtasks.

---

## Main Components

### 1. RecursiveTask<V>

Used when the task **returns a result**.

```java
import java.util.concurrent.RecursiveTask;

class SumTask extends RecursiveTask<Integer> {

    private int start;
    private int end;

    public SumTask(int start, int end) {
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= 5) {
            int sum = 0;
            for (int i = start; i <= end; i++) {
                sum += i;
            }
            return sum;
        }

        int mid = (start + end) / 2;

        SumTask leftTask = new SumTask(start, mid);
        SumTask rightTask = new SumTask(mid + 1, end);

        leftTask.fork();
        int rightResult = rightTask.compute();
        int leftResult = leftTask.join();

        return leftResult + rightResult;
    }
}
```

### Execution

```java
import java.util.concurrent.ForkJoinPool;

public class Main {
    public static void main(String[] args) {

        ForkJoinPool pool = new ForkJoinPool();

        SumTask task = new SumTask(1, 100);

        int result = pool.invoke(task);

        System.out.println("Sum = " + result);
    }
}
```

---

### 2. RecursiveAction

Used when the task **does not return a result**.

```java
import java.util.concurrent.RecursiveAction;

class PrintTask extends RecursiveAction {

    private int start;
    private int end;

    public PrintTask(int start, int end) {
        this.start = start;
        this.end = end;
    }

    @Override
    protected void compute() {

        if (end - start <= 5) {
            for (int i = start; i <= end; i++) {
                System.out.println(i);
            }
        } else {

            int mid = (start + end) / 2;

            PrintTask left = new PrintTask(start, mid);
            PrintTask right = new PrintTask(mid + 1, end);

            invokeAll(left, right);
        }
    }
}
```

### Execution

```java
ForkJoinPool pool = new ForkJoinPool();
pool.invoke(new PrintTask(1, 20));
```

---

## RecursiveTask vs RecursiveAction

| Feature | RecursiveTask | RecursiveAction |
|----------|--------------|----------------|
| Returns Result | Yes | No |
| Generic Type | `RecursiveTask<V>` | `RecursiveAction` |
| `compute()` Return Type | `V` | `void` |
| Use Case | Sum, Search, Calculations | Printing, File Processing, Updates |

---

## Key Methods

| Method | Description |
|----------|-------------|
| `fork()` | Asynchronously executes a subtask |
| `join()` | Waits for task completion and returns result |
| `invoke()` | Submits task and waits for completion |
| `invokeAll()` | Executes multiple tasks in parallel |
| `compute()` | Contains the task logic |

---

## Work-Stealing Algorithm

ForkJoinPool uses a **work-stealing algorithm**:

- Every worker thread maintains its own task queue.
- Busy threads execute tasks from their queue.
- Idle threads steal tasks from other worker queues.
- This improves CPU utilisation and reduces thread contention.

Example:

```text
Thread-1 Queue: [Task1, Task2, Task3]
Thread-2 Queue: []

Thread-2 steals Task3 from Thread-1
```

---

## Advantages

- Efficient parallel processing.
- Better CPU utilisation through work-stealing.
- Suitable for recursive divide-and-conquer algorithms.
- Reduces overhead compared to creating many threads.

---

## Use Cases

1. Parallel array processing
2. Merge Sort
3. Quick Sort
4. Searching large datasets
5. Image processing
6. File system scanning
7. Mathematical computations

---

## Interview Answer (Short)

`ForkJoinPool` is a specialised thread pool designed for divide-and-conquer algorithms. It recursively splits large tasks into smaller subtasks, executes them in parallel, and combines the results. It uses a work-stealing algorithm for efficient CPU utilisation. `RecursiveTask` is used when a result is required, while `RecursiveAction` is used when no result needs to be returned.


# 22. Java Memory Model (JMM)

The **Java Memory Model (JMM)** defines how threads interact through memory and ensures consistency and visibility of shared data in a multithreaded environment.

JMM specifies:
- How variables are stored in memory
- How threads access shared variables
- Visibility guarantees between threads
- Ordering of operations through the **happens-before** relationship

---

## Memory Structure in Java

### 1. Heap Memory

The **Heap** is shared among all threads.

- Stores objects and instance variables
- Managed by the Garbage Collector (GC)
- Accessible by multiple threads

```java
class Employee {
    String name;
}
```

```java
Employee emp = new Employee();
```

The `Employee` object is stored in the **Heap**.

### Characteristics

- Shared across threads
- Stores objects and arrays
- Larger memory area
- Garbage collected automatically

---

### 2. Stack Memory

Each thread has its own **Stack**.

- Stores local variables
- Stores method calls and execution frames
- Not shared between threads

```java
public void display() {
    int count = 10;
}
```

`count` is stored in the thread's stack frame.

### Characteristics

- Thread-specific
- Stores local variables
- Faster access than heap
- Automatically cleaned when method exits

---

## Heap vs Stack

| Heap | Stack |
|--------|--------|
| Shared among threads | Private to each thread |
| Stores objects and arrays | Stores local variables |
| Managed by GC | Automatically managed |
| Larger memory area | Smaller memory area |
| Slower access | Faster access |

---

## Visibility Problem

In a multithreaded environment, one thread's changes may not be immediately visible to other threads.

### Example

```java
class SharedData {
    boolean flag = false;
}
```

```java
Thread-1:
flag = true;
```

```java
Thread-2:
while (!flag) {
    // waiting
}
```

Without proper

# 23. ThreadLocal

`ThreadLocal` is a utility class that provides **thread-local variables**. Each thread gets its own independent copy of the variable, ensuring that changes made by one thread are not visible to other threads.

---

## Creating a ThreadLocal

```java
ThreadLocal<String> user = new ThreadLocal<>();
```

You can also initialize it with a default value:

```java
ThreadLocal<String> user =
        ThreadLocal.withInitial(() -> "Guest");
```

---

## Why Use ThreadLocal?

Normally, instance variables are shared between threads.

```java
class UserContext {
    String userName;
}
```

If multiple threads access `userName`, race conditions can occur.

With `ThreadLocal`, each thread gets its own copy:

```java
ThreadLocal<String> user = new ThreadLocal<>();
```

```java
user.set("Ketan");
```

Only the current thread can access this value.

---

## Common Methods

| Method | Description |
|----------|-------------|
| `set(value)` | Stores a value for the current thread |
| `get()` | Retrieves the current thread's value |
| `remove()` | Removes the current thread's value |
| `withInitial()` | Creates a ThreadLocal with an initial value |

---

## Example

```java
public class ThreadLocalExample {

    private static final ThreadLocal<String> user =
            new ThreadLocal<>();

    public static void main(String[] args) {

        Runnable task = () -> {
            user.set(Thread.currentThread().getName());

            System.out.println(
                    Thread.currentThread().getName()
                    + " -> " + user.get());

            user.remove();
        };

        new Thread(task, "User-1").start();
        new Thread(task, "User-2").start();
    }
}
```

### Possible Output

```text
User-1 -> User-1
User-2 -> User-2
```

Each thread accesses its own value.

---

## How ThreadLocal Works

Internally, each thread maintains a **ThreadLocalMap**.

```text
Thread-1
   └── ThreadLocalMap
         └── user = "Alice"

Thread-2
   └── ThreadLocalMap
         └── user = "Bob"
```

Although the same `ThreadLocal` object is used, each thread stores a separate value.

---

## Use Cases

### 1. Spring Security

Spring Security stores authentication information per request/thread.

```java
SecurityContextHolder.getContext()
                     .getAuthentication();
```

Internally, it uses `ThreadLocal` to maintain user-specific security data.

---

### 2. Logging Frameworks

Logging frameworks use `ThreadLocal` or MDC (Mapped Diagnostic Context) to store request identifiers.

```java
MDC.put("requestId", "REQ-123");
```

This helps track logs belonging to a specific request.

---

### 3. Request Context

Web applications store request-specific information.

```java
ThreadLocal<RequestContext> context =
        new ThreadLocal<>();
```

Examples:
- Current user
- Request ID
- Locale information
- Tenant information

---

### 4. Database Transactions

Transaction information can be maintained per thread.

```java
ThreadLocal<Connection> connection =
        new ThreadLocal<>();
```

---

### 5. Date Formatting (Pre-Java 8)

`SimpleDateFormat` is not thread-safe.

```java
ThreadLocal<SimpleDateFormat> formatter =
    ThreadLocal.withInitial(
        () -> new SimpleDateFormat("yyyy-MM-dd")
    );
```

Each thread gets its own formatter instance.

---

## Important: Prevent Memory Leaks

Always remove the value when the work is completed.

```java
try {
    user.set("Ketan");

    // business logic

} finally {
    user.remove();
}
```

This is especially important in:
- Thread pools
- Web servers
- Spring applications

Otherwise, stale values may remain associated with reused threads.

---

## ThreadLocal vs Shared Variable

| Shared Variable | ThreadLocal |
|----------------|-------------|
| Shared by all threads | Separate copy for each thread |
| Requires synchronization | No synchronization required |
| Can cause race conditions | Thread-safe by design |
| Suitable for shared state | Suitable for per-thread state |

---

## Advantages

- Thread-safe data storage
- No locking required
- Better performance than synchronization for thread-specific data
- Simplifies passing contextual information

---

## Limitations

- Not suitable for sharing data between threads
- Can cause memory leaks if `remove()` is not called
- Makes data flow harder to track
- Does not work well with asynchronous thread switching unless context propagation is handled explicitly

---

## Interview Answer (Short)

`ThreadLocal` provides thread-specific storage where each thread maintains its own copy of a variable. It is commonly used for storing user context, security information, request metadata, transaction details, and logging data. Since values are isolated per thread, no synchronization is required. However, values should be removed after use, especially in thread pools, to avoid memory leaks.

# 24. Starvation & Livelock

Both **Starvation** and **Livelock** are concurrency problems that can occur in multithreaded applications. Unlike deadlock, threads are not necessarily blocked forever, but progress is not made as expected.

---

## 1. Starvation

**Starvation** occurs when a thread is continuously denied access to resources and is unable to make progress because other threads keep getting priority.

### Characteristics

- Thread remains waiting indefinitely.
- Other threads continue executing normally.
- Usually caused by unfair scheduling or resource allocation.
- The starved thread never gets CPU time or a required lock.

---

## Example of Starvation

```java
class Worker {

    public synchronized void work() {
        while (true) {
            System.out.println(
                Thread.currentThread().getName()
            );
        }
    }
}
```

```java
Thread t1 = new Thread(worker::work);
Thread t2 = new Thread(worker::work);

t1.setPriority(Thread.MAX_PRIORITY);
t2.setPriority(Thread.MIN_PRIORITY);
```

If the scheduler repeatedly favors `t1`, `t2` might not get enough CPU time and can experience starvation.

---

## Real-World Example

Imagine a printer queue where:

- VIP users always get priority.
- Normal users' requests remain waiting indefinitely.

The normal users are experiencing starvation.

---

## Causes of Starvation

### 1. Thread Priorities

```java
thread.setPriority(Thread.MAX_PRIORITY);
```

High-priority threads may continuously dominate CPU time.

### 2. Unfair Locks

Some threads repeatedly acquire locks before others get a chance.

### 3. Resource Contention

A thread never gets access to required resources because other threads keep using them.

---

## Preventing Starvation

- Use fair locking mechanisms.
- Avoid excessive thread priorities.
- Reduce lock holding time.
- Use fair semaphores.

```java
Semaphore semaphore =
        new Semaphore(3, true);
```

`true` enables FIFO fairness.

---

# 2. Livelock

**Livelock** occurs when threads are not blocked but continuously react to each other in a way that prevents progress.

In other words:

> Threads are active, but no useful work is completed.

---

## Characteristics

- Threads keep running.
- Threads keep changing state.
- No thread makes actual progress.
- CPU utilisation may remain high.

---

## Example of Livelock

Imagine two people meeting in a hallway:

```text
Person A moves left.
Person B moves right.

Person A moves right.
Person B moves left.

Repeat forever...
```

Neither person is blocked, but neither can pass.

---

## Java Example

```java
class Worker {

    private boolean active;

    public Worker(boolean active) {
        this.active = active;
    }

    public void work(Worker other) {

        while (active) {

            if (other.active) {
                System.out.println(
                    Thread.currentThread().getName()
                    + ": You go first"
                );

                continue;
            }

            active = false;
            System.out.println("Working...");
        }
    }
}
```

Both workers keep yielding to each other, resulting in livelock.

---

## Causes of Livelock

- Overly polite resource-sharing logic
- Continuous retries
- Excessive conflict avoidance
- Incorrect coordination between threads

---

## Preventing Livelock

### 1. Random Backoff

Wait for a random period before retrying.

```java
Thread.sleep(
    ThreadLocalRandom.current()
                     .nextInt(100)
);
```

### 2. Retry Limits

Stop retrying after a certain number of attempts.

### 3. Better Coordination Logic

Ensure one thread eventually proceeds.

---

# Starvation vs Livelock vs Deadlock

| Feature | Starvation | Livelock | Deadlock |
|----------|-----------|----------|---------|
| Thread Blocked? | Waiting indefinitely | No | Yes |
| Thread Active? | Usually no | Yes | No |
| Progress Made? | No | No | No |
| Resource Available? | May be available | Yes | No |
| CPU Usage | Low | High | Low |
| Typical Cause | Unfair scheduling | Continuous retrying | Circular dependency |

---

## Visual Understanding

### Starvation

```text
Thread-1 -> Resource
Thread-2 -> Resource
Thread-3 -> Resource

Thread-4 -> Waiting forever
```

---

### Livelock

```text
Thread-1: After you
Thread-2: No, after you

Thread-1: After you
Thread-2: No, after you

(Repeats forever)
```

---

### Deadlock

```text
Thread-1 holds Lock-A
Waiting for Lock-B

Thread-2 holds Lock-B
Waiting for Lock-A
```

Neither thread can proceed.

---

## Interview Answer (Short)

**Starvation** occurs when a thread is indefinitely denied access to resources because other threads continuously get preference. **Livelock** occurs when threads remain active and keep responding to each other, but no useful work is completed. Unlike **deadlock**, livelock threads are not blocked; they keep running but fail to make progress.

# Spring Boot Specific Topics

---

# 25. @Async

The `@Async` annotation is used to execute a method asynchronously in a separate thread, allowing the caller thread to continue without waiting for the method to complete.

## Enable Async Support

```java
@SpringBootApplication
@EnableAsync
public class Application {
}
```

---

## Example

```java
@Service
public class UserService {

    @Async
    public CompletableFuture<String> process() {

        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        return CompletableFuture.completedFuture("Completed");
    }
}
```

---

## Calling Async Method

```java
CompletableFuture<String> future =
        userService.process();

System.out.println("Request submitted");

// Do other work

String result = future.get();
```

### Output

```text
Request submitted
Completed
```

The main thread does not wait for the async task to finish.

---

## Return Types Supported

### No Return Value

```java
@Async
public void sendEmail() {
}
```

### Future

```java
@Async
public Future<User> getUser() {
}
```

### CompletableFuture (Recommended)

```java
@Async
public CompletableFuture<User> getUser() {
}
```

---

## Common Use Cases

- Sending emails
- Notifications
- Report generation
- External service calls
- Background processing

---

## Important Limitation

`@Async` works through Spring AOP proxies.

This will **NOT** work:

```java
public void methodA() {
    methodB(); // same class call
}

@Async
public void methodB() {
}
```

Self-invocation bypasses the proxy.

---

# 26. Thread Pool Configuration

By default, Spring creates a simple async executor. In production, a custom `ThreadPoolTaskExecutor` should be configured.

---

## Configuration Example

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor taskExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("async-");

        executor.initialize();

        return executor;
    }
}
```

---

## Configuration Parameters

| Parameter | Description |
|------------|-------------|
| `corePoolSize` | Minimum threads kept alive |
| `maxPoolSize` | Maximum threads allowed |
| `queueCapacity` | Pending task queue size |
| `threadNamePrefix` | Custom thread name prefix |

---

## Using a Named Executor

```java
@Bean("userExecutor")
public Executor userExecutor() {
    return new ThreadPoolTaskExecutor();
}
```

```java
@Async("userExecutor")
public CompletableFuture<User> getUser() {
}
```

---

## Why Configure a Thread Pool?

Without thread pools:

```text
Request → Create new Thread
Request → Create new Thread
Request → Create new Thread
```

This is expensive.

With a thread pool:

```text
Request → Reuse existing thread
```

Benefits:

- Better performance
- Controlled resource usage
- Reduced thread creation overhead

---

# 27. ConcurrentHashMap Use Cases

`ConcurrentHashMap` is a thread-safe implementation of `Map` designed for high-concurrency environments.

```java
ConcurrentHashMap<String, User> cache =
        new ConcurrentHashMap<>();
```

---

## Why Not HashMap?

```java
HashMap<String, User> cache =
        new HashMap<>();
```

Multiple threads modifying a `HashMap` can lead to inconsistent data.

`ConcurrentHashMap` safely supports concurrent reads and writes.

---

## Basic Example

```java
ConcurrentHashMap<String, String> map =
        new ConcurrentHashMap<>();

map.put("1", "Ketan");

String value = map.get("1");
```

---

## Caching Scenario

```java
private final ConcurrentHashMap<Long, User> userCache =
        new ConcurrentHashMap<>();
```

```java
public User getUser(Long id) {

    return userCache.computeIfAbsent(
            id,
            this::loadUserFromDatabase
    );
}
```

### Benefits

- Avoids duplicate database calls
- Thread-safe
- High read performance

---

## Other Use Cases

### User Session Storage

```java
ConcurrentHashMap<String, Session> sessions;
```

### Rate Limiting

```java
ConcurrentHashMap<String, Integer> requestCount;
```

### In-Memory Lookup Tables

```java
ConcurrentHashMap<Long, Product> products;
```

### Shared Application Cache

```java
ConcurrentHashMap<String, Object> cache;
```

---

## Important Methods

| Method | Description |
|----------|-------------|
| `put()` | Add entry |
| `get()` | Retrieve entry |
| `remove()` | Remove entry |
| `computeIfAbsent()` | Compute only if key is missing |
| `compute()` | Recalculate value |
| `putIfAbsent()` | Insert only if key does not exist |

---

# 28. CompletableFuture + REST Calls

`CompletableFuture` is commonly used to execute multiple REST calls in parallel and combine the results.

---

## Problem

Sequential execution:

```java
User user = userService.getUser(id);
Order order = orderService.getOrder(id);
```

Total Time:

```text
User API  = 2 sec
Order API = 2 sec

Total = 4 sec
```

---

## Parallel Execution

```java
CompletableFuture<User> userFuture;
CompletableFuture<Order> orderFuture;
```

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
                () -> userService.getUser(id)
        );

CompletableFuture<Order> orderFuture =
        CompletableFuture.supplyAsync(
                () -> orderService.getOrder(id)
        );
```

---

## Waiting for Both Calls

```java
CompletableFuture.allOf(
        userFuture,
        orderFuture
).join();
```

```java
User user = userFuture.join();
Order order = orderFuture.join();
```

---

## Combining Results

```java
UserOrderResponse response =
        new UserOrderResponse(
                userFuture.join(),
                orderFuture.join()
        );
```

---

## Using thenCombine()

```java
CompletableFuture<UserOrderResponse> responseFuture =
        userFuture.thenCombine(
                orderFuture,
                UserOrderResponse::new
        );
```

---

## Spring Service Example

```java
@Service
public class AggregationService {

    @Async
    public CompletableFuture<User> getUser(Long id) {
        return CompletableFuture.completedFuture(
                userClient.getUser(id)
        );
    }

    @Async
    public CompletableFuture<Order> getOrder(Long id) {
        return CompletableFuture.completedFuture(
                orderClient.getOrder(id)
        );
    }
}
```

---

## Benefits

- Reduced response time
- Better CPU utilisation
- Parallel service calls
- Improved scalability

---

## Interview Answer (Short)

- `@Async` executes methods asynchronously using separate threads.
- `ThreadPoolTaskExecutor` is used to configure and manage thread pools in Spring Boot.
- `ConcurrentHashMap` provides thread-safe, high-performance access to shared data and is commonly used for caching.
- `CompletableFuture` enables parallel execution of REST calls and allows combining results using methods such as `allOf()`, `thenCombine()`, and `join()`.

# 20. CompletableFuture

`CompletableFuture` is an advanced asynchronous programming feature introduced in Java 8. It allows you to execute tasks asynchronously, chain operations, combine multiple tasks, and handle exceptions without blocking the main thread.

It is an enhancement over the traditional `Future` interface.

---

## Why CompletableFuture?

Traditional `Future` has limitations:

```java
Future<String> future = executor.submit(task);

String result = future.get(); // Blocking call
```

Problems:

- Blocks the calling thread
- Difficult to combine multiple tasks
- No callback mechanism
- Limited exception handling

`CompletableFuture` solves these issues.

---

## Basic Example

```java
CompletableFuture.supplyAsync(() -> "Java")
                 .thenApply(String::toUpperCase)
                 .thenAccept(System.out::println);
```

### Output

```text
JAVA
```

---

## Common Workflow

```java
CompletableFuture.supplyAsync()
                 .thenApply()
                 .thenAccept();
```

### Step 1: supplyAsync()

Produces a result asynchronously.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "Java";
        });
```

Equivalent to:

```java
String result = "Java";
```

but executed in a separate thread.

---

### Step 2: thenApply()

Transforms the result.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Java")
                         .thenApply(String::toUpperCase);
```

Result:

```text
JAVA
```

Similar to Stream's `map()`.

---

### Step 3: thenAccept()

Consumes the result.

```java
CompletableFuture.supplyAsync(() -> "Java")
                 .thenApply(String::toUpperCase)
                 .thenAccept(System.out::println);
```

Output:

```text
JAVA
```

No value is returned after `thenAccept()`.

---

## Complete Example

```java
CompletableFuture.supplyAsync(() -> {
    return "Ketan";
})
.thenApply(name -> "Hello " + name)
.thenAccept(System.out::println);
```

Output:

```text
Hello Ketan
```

---

## Creating CompletableFuture

### supplyAsync()

Used when a result is returned.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "Data";
        });
```

---

### runAsync()

Used when no result is returned.

```java
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> {
            System.out.println("Running task");
        });
```

---

## Combining Multiple Futures

### thenCombine()

Combine results from two futures.

```java
CompletableFuture<String> userFuture =
        CompletableFuture.supplyAsync(() -> "Ketan");

CompletableFuture<String> cityFuture =
        CompletableFuture.supplyAsync(() -> "Mumbai");

CompletableFuture<String> result =
        userFuture.thenCombine(
                cityFuture,
                (user, city) -> user + " from " + city
        );

System.out.println(result.join());
```

Output:

```text
Ketan from Mumbai
```

---

## Waiting for Multiple Tasks

### allOf()

Wait for all futures to complete.

```java
CompletableFuture<User> userFuture = getUser();
CompletableFuture<Order> orderFuture = getOrder();

CompletableFuture.allOf(
        userFuture,
        orderFuture
).join();
```

Both tasks execute in parallel.

---

### anyOf()

Wait for the first completed future.

```java
CompletableFuture.anyOf(
        future1,
        future2,
        future3
).join();
```

Returns the result of whichever future finishes first.

---

## Exception Handling

### exceptionally()

Provides fallback logic.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            throw new RuntimeException();
        })
        .exceptionally(ex -> "Default Value");

System.out.println(future.join());
```

Output:

```text
Default Value
```

---

### handle()

Handles both success and failure.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Java")
                         .handle((result, ex) -> {
                             if (ex != null) {
                                 return "Error";
                             }
                             return result.toUpperCase();
                         });
```

---

## join() vs get()

| Feature | join() | get() |
|----------|---------|---------|
| Checked Exception | No | Yes |
| Throws | CompletionException | ExecutionException |
| Commonly Used | Yes | Less frequently |
| Code Simplicity | Better | More verbose |

Example:

```java
String result = future.join();
```

vs

```java
String result =
        future.get();
```

---

## CompletableFuture with Custom Executor

```java
ExecutorService executor =
        Executors.newFixedThreadPool(5);

CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
                () -> "Hello",
                executor
        );
```

Useful when you want control over thread pool size.

---

## Real-World Use Cases

### Parallel REST Calls

```java
CompletableFuture<User> userFuture =
        getUser();

CompletableFuture<Order> orderFuture =
        getOrders();

CompletableFuture.allOf(
        userFuture,
        orderFuture
).join();
```

---

### Asynchronous Email Sending

```java
CompletableFuture.runAsync(
        () -> emailService.send()
);
```

---

### Report Generation

```java
CompletableFuture.supplyAsync(
        () -> reportService.generate()
);
```

---

### Microservice Aggregation

```java
User + Orders + Payment Details
```

Fetch all data in parallel and merge into a single response.

---

## Important Methods

| Method | Purpose |
|----------|---------|
| `supplyAsync()` | Start async task returning value |
| `runAsync()` | Start async task without return value |
| `thenApply()` | Transform result |
| `thenAccept()` | Consume result |
| `thenRun()` | Execute another task |
| `thenCombine()` | Combine two futures |
| `allOf()` | Wait for all futures |
| `anyOf()` | Wait for first future |
| `join()` | Get result |
| `exceptionally()` | Handle exceptions |
| `handle()` | Handle success and failure |

---

## Interview Answer (Short)

`CompletableFuture` is a Java 8 feature used for asynchronous and non-blocking programming. It allows tasks to run in separate threads, supports chaining operations using methods such as `thenApply()`, `thenAccept()`, and `thenCombine()`, and provides powerful exception handling. It is commonly used for parallel REST calls, microservice aggregation, background processing, and asynchronous workflows.

# 21. Parallel Streams

Java 8 introduced **Parallel Streams** to process stream operations concurrently using multiple threads from the **ForkJoinPool.commonPool()**.

Instead of processing elements sequentially, parallel streams divide the data into chunks and process them in parallel across multiple CPU cores.

## Example

```java
list.parallelStream()
    .forEach(System.out::println);
```

---

## How Parallel Streams Work

Sequential Stream:

```java
list.stream()
    .forEach(System.out::println);
```

```text
Single Thread
     ↓
Element1
Element2
Element3
Element4
```

Parallel Stream:

```java
list.parallelStream()
    .forEach(System.out::println);
```

```text
Multiple Threads
     ↓
Worker-1 → Element1
Worker-2 → Element2
Worker-3 → Element3
Worker-4 → Element4
```

The underlying implementation uses **ForkJoinPool** and the **work-stealing algorithm**.

---

## Example

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5, 6);

numbers.parallelStream()
       .forEach(num ->
           System.out.println(
               Thread.currentThread().getName()
               + " : " + num
           )
       );
```

### Possible Output

```text
ForkJoinPool.commonPool-worker-1 : 2
ForkJoinPool.commonPool-worker-3 : 5
main : 4
ForkJoinPool.commonPool-worker-2 : 1
```

Notice that execution order is not guaranteed.

---

## Pros of Parallel Streams

### 1. Better CPU Utilisation

Utilises multiple processor cores.

```text
CPU Core 1
CPU Core 2
CPU Core 3
CPU Core 4
```

Useful for CPU-intensive operations.

---

### 2. Less Code

Instead of manually creating threads:

```java
ExecutorService executor =
        Executors.newFixedThreadPool(4);
```

Simply use:

```java
list.parallelStream();
```

---

### 3. Improved Performance for Large Datasets

```java
largeList.parallelStream()
         .map(this::process)
         .collect(Collectors.toList());
```

Can significantly reduce execution time for complex computations.

---

### 4. Automatic Task Splitting

The framework automatically:

- Splits work
- Assigns tasks to threads
- Combines results

No manual thread management is required.

---

## Cons of Parallel Streams

### 1. Thread Overhead

Creating and managing parallel tasks has a cost.

For small collections:

```java
List<Integer> list = Arrays.asList(1, 2, 3);
```

Parallel execution may actually be slower.

---

### 2. Unpredictable Ordering

```java
parallelStream()
    .forEach(System.out::println);
```

Output order is not guaranteed.

If ordering is required:

```java
parallelStream()
    .forEachOrdered(System.out::println);
```

---

### 3. Shared State Problems

Bad Example:

```java
List<Integer> result = new ArrayList<>();

list.parallelStream()
    .forEach(result::add);
```

May produce incorrect results because `ArrayList` is not thread-safe.

---

### 4. Uses Common ForkJoinPool

By default:

```java
ForkJoinPool.commonPool()
```

Heavy parallel stream usage can affect other tasks using the same pool.

---

### 5. Harder Debugging

Multiple threads make:
- Debugging harder
- Logging harder
- Error tracking more complex

---

## When NOT to Use Parallel Streams

### 1. Small Collections

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3);
```

Thread overhead usually exceeds the benefit.

---

### 2. I/O Operations

Avoid:

```java
parallelStream()
    .map(this::callDatabase)
```

```java
parallelStream()
    .map(this::callRestApi)
```

Parallel streams are designed primarily for **CPU-bound tasks**, not I/O-bound operations.

For REST calls or database calls, prefer:

```java
CompletableFuture
```

or

```java
@Async
```

---

### 3. Operations Requiring Order

```java
parallelStream()
    .forEach(...)
```

Execution order is unpredictable.

Examples:
- Financial transactions
- Sequential processing
- Ordered event streams

---

### 4. Shared Mutable State

Avoid:

```java
Map<String, Integer> map =
        new HashMap<>();

parallelStream()
    .forEach(item ->
        map.put(item, 1)
    );
```

Can lead to race conditions.

---

### 5. Blocking Operations

```java
parallelStream()
    .forEach(item -> {
        Thread.sleep(5000);
    });
```

Blocking worker threads reduces the advantages of parallelism.

---

## Parallel Stream vs Stream

| Feature | Stream | Parallel Stream |
|----------|---------|----------------|
| Execution | Sequential | Parallel |
| Thread Usage | Single Thread | Multiple Threads |
| Ordering | Preserved | Not Guaranteed |
| Performance | Better for small datasets | Better for large CPU-intensive tasks |
| Complexity | Simple | More difficult to debug |
| Thread Safety Concerns | Minimal | High |

---

## Interview Answer (Short)

A **Parallel Stream** processes stream operations using multiple threads from the `ForkJoinPool.commonPool()`. It can improve performance for large CPU-intensive workloads by utilizing multiple CPU cores. However, it introduces thread-management overhead, can cause thread-safety issues with shared mutable data, and does not guarantee order. It should generally be avoided for small collections, blocking I/O operations, database calls, REST calls, and scenarios requiring strict ordering.


# Thread vs Process

## Comparison Table

| Feature | Process | Thread |
|----------|----------|----------|
| Definition | An independent program in execution | A lightweight unit of execution inside a process |
| Memory | Has its own memory space | Shares memory space with other threads of the same process |
| Communication | Inter-Process Communication (IPC) required | Can communicate directly through shared variables |
| Creation Cost | Expensive | Less expensive |
| Context Switching | Slower | Faster |
| Resource Ownership | Owns resources such as memory, files, sockets | Uses resources owned by the process |
| Failure Impact | One process crash usually does not affect others | One thread crash can affect the entire process |
| Example | Chrome browser, VS Code, Spotify running separately | Multiple tabs/tasks inside Chrome |

---

## Visual Representation

```text
Process A
+---------------------+
| Shared Heap Memory  |
|                     |
| Thread 1            |
| Thread 2            |
| Thread 3            |
+---------------------+

Process B
+---------------------+
| Shared Heap Memory  |
|                     |
| Thread 1            |
| Thread 2            |
+---------------------+
```

---

## Java Example

### Creating a Process

```java
ProcessBuilder pb = new ProcessBuilder("notepad.exe");
Process process = pb.start();
```

This launches a completely separate operating system process.

### Creating a Thread

```java
Thread thread = new Thread(() -> {
    System.out.println("Thread is running");
});

thread.start();
```

This creates a new thread within the same JVM process.

---

## Real-World Example

Suppose you're using Google Chrome:

- Chrome itself runs multiple **processes**:
  - Browser Process
  - Renderer Process
  - GPU Process

- Inside each process, several **threads** perform tasks such as:
  - UI Rendering
  - Network Requests
  - JavaScript Execution
  - Background Operations

---

## Interview Answer

**Process:** An independent execution unit with its own memory and resources.

**Thread:** A lightweight execution unit inside a process that shares the process's memory and resources.

### Key Difference

- Processes provide better isolation and security.
- Threads provide better performance and faster communication.
- A process can contain multiple threads.
- Threads are cheaper to create and manage than processes.

### One-Line Answer

> A process is an independent program with its own memory space, whereas a thread is a lightweight execution unit within a process that shares memory and resources with other threads.