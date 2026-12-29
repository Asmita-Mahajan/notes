# Design Patterns in Java

A **Design Pattern** is a proven, reusable solution to a common software design problem. Design patterns help developers write code that is **flexible, maintainable, scalable, and reusable**.

Think of a design pattern as a **blueprint** for solving recurring design problems.

---

# Types of Design Patterns

Java design patterns are generally divided into three categories:

## 1. Creational Patterns

Deal with object creation mechanisms.

| Pattern | Purpose |
|----------|----------|
| Singleton | Ensure only one object exists |
| Factory Method | Create objects without specifying exact class |
| Abstract Factory | Create families of related objects |
| Builder | Construct complex objects step by step |
| Prototype | Clone existing objects |

---
abstact factory- is similar to factory pattern , it provides the concept of factory of factories 

## 2. Structural Patterns

Deal with class and object composition.

| Pattern | Purpose |
|----------|----------|
| Adapter | Convert one interface to another |
| Decorator | Add behaviour dynamically |
| Facade | Provide simplified interface |
| Proxy | Control access to an object |
| Composite | Treat individual and group objects uniformly |

---

## 3. Behavioural Patterns

Deal with communication between objects.

| Pattern | Purpose |
|----------|----------|
| Observer | Notify multiple objects automatically |
| Strategy | Select an algorithm at runtime |
| Command | Encapsulate requests as objects |
| State | Change behaviour based on state |
| Template Method | Define algorithm skeleton |

---

# 1. Singleton Pattern

## Purpose

Ensure only one instance of a class exists and provide a global access point.

## Example

```java
public class Singleton {

    private static Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

## Usage

```java
Singleton s1 = Singleton.getInstance();
Singleton s2 = Singleton.getInstance();

System.out.println(s1 == s2); // true
```

## Real-world Examples

- Logger
- Database Connection Pool
- Configuration Manager

---

# 2. Factory Pattern

## Purpose

Create objects without exposing creation logic.

## Example

### Product

```java
interface Shape {
    void draw();
}
```

### Implementations

```java
class Circle implements Shape {

    @Override
    public void draw() {
        System.out.println("Circle");
    }
}

class Rectangle implements Shape {

    @Override
    public void draw() {
        System.out.println("Rectangle");
    }
}
```

### Factory

```java
class ShapeFactory {

    public Shape getShape(String type) {

        if (type.equals("CIRCLE")) {
            return new Circle();
        }

        if (type.equals("RECTANGLE")) {
            return new Rectangle();
        }

        return null;
    }
}
```

### Usage

```java
ShapeFactory factory = new ShapeFactory();

Shape shape = factory.getShape("CIRCLE");
shape.draw();
```

## Benefit

The client code does not know how objects are created.

---

# 3. Builder Pattern

## Problem

Suppose a `Student` has many optional fields:

```java
Student s = new Student(
    "Ketan",
    25,
    "Mumbai",
    "Java Developer",
    "9876543210"
);
```

This becomes difficult to maintain.

## Solution

```java
public class Student {

    private String name;
    private int age;
    private String city;

    private Student(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.city = builder.city;
    }

    public static class Builder {

        private String name;
        private int age;
        private String city;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder city(String city) {
            this.city = city;
            return this;
        }

        public Student build() {
            return new Student(this);
        }
    }
}
```

## Usage

```java
Student student = new Student.Builder()
        .name("Ketan")
        .age(25)
        .city("Mumbai")
        .build();
```

---

# 4. Strategy Pattern

## Purpose

Choose an algorithm at runtime.

## Example

### Strategy Interface

```java
interface PaymentStrategy {
    void pay(int amount);
}
```

### Concrete Strategies

```java
class CreditCardPayment implements PaymentStrategy {

    @Override
    public void pay(int amount) {
        System.out.println("Paid using Credit Card: " + amount);
    }
}

class UpiPayment implements PaymentStrategy {

    @Override
    public void pay(int amount) {
        System.out.println("Paid using UPI: " + amount);
    }
}
```

### Context

```java
class ShoppingCart {

    private PaymentStrategy strategy;

    public ShoppingCart(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public void checkout(int amount) {
        strategy.pay(amount);
    }
}
```

### Usage

```java
ShoppingCart cart = new ShoppingCart(new UpiPayment());

cart.checkout(500);
```

## Real-world Examples

- Payment methods in e-commerce applications
- Sorting algorithms
- Different authentication mechanisms

---

# 5. Observer Pattern

## Purpose

When one object changes state, all dependent objects are notified automatically.

## Example

### Observer Interface

```java
interface Observer {
    void update(String message);
}
```

### Observer Implementation

```java
class User implements Observer {

    private String name;

    User(String name) {
        this.name = name;
    }

    @Override
    public void update(String message) {
        System.out.println(name + " received: " + message);
    }
}
```

### Subject

```java
import java.util.ArrayList;
import java.util.List;

class YouTubeChannel {

    private List<Observer> subscribers = new ArrayList<>();

    public void subscribe(Observer observer) {
        subscribers.add(observer);
    }

    public void notifySubscribers(String video) {

        for (Observer observer : subscribers) {
            observer.update(video);
        }
    }
}
```

### Usage

```java
YouTubeChannel channel = new YouTubeChannel();

channel.subscribe(new User("Ketan"));
channel.subscribe(new User("Rahul"));

channel.notifySubscribers("New Java Video Uploaded");
```

---

# Design Patterns Commonly Asked in Java Interviews

1. Singleton Pattern
2. Factory Pattern
3. Builder Pattern
4. Strategy Pattern
5. Observer Pattern
6. Adapter Pattern
7. Decorator Pattern
8. Facade Pattern
9. Proxy Pattern
10. Template Method Pattern

---

# Quick Interview Answer

## What are Design Patterns?

> Design patterns are reusable, proven solutions to commonly occurring software design problems. They provide best practices for creating flexible, maintainable, and scalable object-oriented applications. Design patterns are mainly classified into Creational, Structural, and Behavioural patterns.

As a Java developer, focus first on **Singleton, Factory, Builder, Strategy, Observer, and Adapter** patterns, as these are used frequently in Spring Boot applications and Java interviews.