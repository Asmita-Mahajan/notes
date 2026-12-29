# Java Reflection

**Java Reflection** is a feature that allows a program to inspect and manipulate classes, methods, fields, constructors, and annotations **at runtime**, even if their names are not known at compile time.

## Package

```java
java.lang.reflect
```

---

# Why Reflection?

Normally, Java code is fixed at compile time:

```java
Employee emp = new Employee();
emp.show();
```

With Reflection, you can:

- Get class information at runtime
- Create objects dynamically
- Access private fields and methods
- Invoke methods dynamically
- Build frameworks like Spring, Hibernate, and JUnit

---

# Getting Class Object

There are three ways:

## 1. Using `.class`

```java
Class<Employee> cls = Employee.class;
```

## 2. Using `getClass()`

```java
Employee emp = new Employee();
Class<?> cls = emp.getClass();
```

## 3. Using `Class.forName()`

```java
Class<?> cls = Class.forName("com.example.Employee");
```

### Interview Question

**Difference between `Employee.class` and `Class.forName()`?**

- `Employee.class` → Compile-time reference
- `Class.forName()` → Runtime loading

---

# Example Class

```java
class Employee {

    private int id = 101;
    private String name = "Ketan";

    public Employee() {}

    public void display() {
        System.out.println("Display Method");
    }

    private void privateMethod() {
        System.out.println("Private Method");
    }
}
```

---

# Getting Class Information

```java
Class<?> cls = Employee.class;

System.out.println(cls.getName());
System.out.println(cls.getSimpleName());
```

### Output

```text
com.example.Employee
Employee
```

---

# Getting Constructors

```java
Constructor<?>[] constructors =
        cls.getDeclaredConstructors();

for (Constructor<?> c : constructors) {
    System.out.println(c.getName());
}
```

---

# Creating Object Dynamically

```java
Class<?> cls = Employee.class;

Object obj = cls.getDeclaredConstructor()
                .newInstance();
```

Equivalent to:

```java
Employee emp = new Employee();
```

---

# Accessing Fields

## Public Fields

```java
Field[] fields = cls.getFields();
```

Returns only public fields.

## All Fields

```java
Field[] fields = cls.getDeclaredFields();

for (Field f : fields) {
    System.out.println(f.getName());
}
```

### Output

```text
id
name
```

---

# Accessing Private Field

```java
Employee emp = new Employee();

Field field =
        Employee.class.getDeclaredField("name");

field.setAccessible(true);

String value = (String) field.get(emp);

System.out.println(value);
```

### Output

```text
Ketan
```

## Modifying Private Field

```java
field.set(emp, "Rahul");

System.out.println(field.get(emp));
```

### Output

```text
Rahul
```

---

# Getting Methods

```java
Method[] methods =
        Employee.class.getDeclaredMethods();

for (Method m : methods) {
    System.out.println(m.getName());
}
```

### Output

```text
display
privateMethod
```

---

# Invoking Method Dynamically

```java
Employee emp = new Employee();

Method method =
        Employee.class.getMethod("display");

method.invoke(emp);
```

### Output

```text
Display Method
```

---

# Invoking Private Method

```java
Method method =
        Employee.class.getDeclaredMethod(
                "privateMethod");

method.setAccessible(true);

method.invoke(emp);
```

### Output

```text
Private Method
```

---

# Accessing Constructors

```java
Constructor<Employee> constructor =
        Employee.class.getDeclaredConstructor();

Employee emp = constructor.newInstance();
```

## Parameterized Constructor

```java
Constructor<Employee> constructor =
        Employee.class.getDeclaredConstructor(
                int.class,
                String.class);

Employee emp =
        constructor.newInstance(101, "Ketan");
```

---

# Reflection and Annotations

Reflection is heavily used to read annotations.

## Example Annotation

```java
@Retention(RetentionPolicy.RUNTIME)
@interface MyAnnotation {
    String value();
}
```

```java
@MyAnnotation("Hello")
class Demo {
}
```

## Read Annotation

```java
Class<Demo> cls = Demo.class;

MyAnnotation ann =
        cls.getAnnotation(MyAnnotation.class);

System.out.println(ann.value());
```

### Output

```text
Hello
```

---

# Real-Life Uses of Reflection

## Spring Framework

```java
@Service
class UserService {
}
```

Spring scans classes using reflection and creates beans automatically.

## Hibernate

```java
@Entity
class Employee {
}
```

Hibernate reads fields and annotations using reflection.

## JUnit

```java
@Test
public void testAdd() {
}
```

JUnit finds and executes test methods via reflection.

---

# Advantages

- Dynamic object creation
- Runtime inspection
- Framework development
- Annotation processing
- Flexible and generic code

---

# Disadvantages

## Performance Overhead

Reflection is slower than direct method calls.

```java
method.invoke(obj);
```

because the JVM performs runtime checks.

## Breaks Encapsulation

Can access private fields and methods using:

```java
setAccessible(true);
```

## Less Type Safety

Errors occur at runtime instead of compile time.

---

# Common Interview Questions

## 1. What is Reflection?

A mechanism to inspect and manipulate classes, fields, methods, and constructors at runtime.

---

## 2. Which package contains the Reflection API?

```java
java.lang.reflect
```

---

## 3. How do you get a `Class` object?

```java
Employee.class
employee.getClass()
Class.forName("Employee")
```

---

## 4. Can Reflection access private members?

Yes.

```java
field.setAccessible(true);
method.setAccessible(true);
```

---

## 5. Why is Reflection slower?

Because method lookup, security checks, and invocation happen at runtime.

---

## 6. Where is Reflection used?

- Spring Framework
- Spring Boot
- Hibernate/JPA
- JUnit
- Jackson
- Mockito

---

## 7. Reflection vs Normal Method Call

| Feature | Normal Call | Reflection |
|----------|------------|------------|
| Performance | Fast | Slower |
| Type Safety | Compile-time | Runtime |
| Flexibility | Low | High |
| Access Private Members | No | Yes |

---

# Must Know for Java Backend Interviews (2+ Years)

1. `Class.forName()`
2. `getDeclaredFields()`
3. `getDeclaredMethods()`
4. `getDeclaredConstructor()`
5. `field.get()` / `field.set()`
6. `method.invoke()`
7. `setAccessible(true)`
8. Reflection usage in Spring bean creation
9. Reflection usage in Hibernate entity mapping
10. Reflection performance impact and limitations

---

# Most Important Spring Interview Question

**How does Spring create beans when you only annotate a class with `@Service`?**

The answer involves:

- Classpath scanning
- Reflection
- IoC (Inversion of Control) Container

Spring scans class files, identifies annotations such as `@Component`, `@Service`, `@Repository`, and `@Controller`, creates objects using reflection, and stores them in the IoC container.

Understanding Reflection is therefore essential for Spring Boot interviews.

# Retention Policies in Java Annotations

A **Retention Policy** defines **how long an annotation is retained** and at which stage it is available.

Java provides three retention policies through:

```java
java.lang.annotation.RetentionPolicy
```

To specify a retention policy, use the `@Retention` annotation:

```java
@Retention(RetentionPolicy.RUNTIME)
@interface MyAnnotation {
}
```

---

# Why Retention Policy?

Annotations can be used by:

- Compiler
- JVM
- Reflection API

Not all annotations need to be available at runtime.

Retention policies determine:

- Whether the compiler keeps the annotation
- Whether the annotation is stored in the `.class` file
- Whether the JVM can access it at runtime

---

# Types of Retention Policies

There are three retention policies:

1. SOURCE
2. CLASS
3. RUNTIME

```java
public enum RetentionPolicy {
    SOURCE,
    CLASS,
    RUNTIME
}
```

---

# 1. SOURCE Retention Policy

Annotation exists only in source code.

```java
@Retention(RetentionPolicy.SOURCE)
@interface MyAnnotation {
}
```

### Lifecycle

```text
Source Code → Compiler → Class File → JVM
     ✓             ✗          ✗
```

The compiler removes the annotation after compilation.

### Example

```java
@Retention(RetentionPolicy.SOURCE)
@interface Todo {
    String value();
}

@Todo("Need optimization")
public class Employee {
}
```

After compilation:

```text
Employee.class
```

will not contain `@Todo`.

### Usage

- Compile-time processing
- Code generation tools
- Static analysis

### Real Examples

```java
@Override
@SuppressWarnings
```

These are mainly useful to the compiler.

---

# 2. CLASS Retention Policy

Annotation is stored in the `.class` file but is not available at runtime.

```java
@Retention(RetentionPolicy.CLASS)
@interface MyAnnotation {
}
```

### Lifecycle

```text
Source Code → Compiler → Class File → JVM
     ✓             ✓          ✗
```

The annotation remains in the generated bytecode.

However, the JVM does not expose it through reflection.

### Example

```java
@Retention(RetentionPolicy.CLASS)
@interface Author {
    String name();
}
```

```java
@Author(name = "Ketan")
class Employee {
}
```

The annotation is stored in:

```text
Employee.class
```

but cannot be accessed using reflection.

### Usage

- Bytecode tools
- Build tools
- Instrumentation frameworks

---

# 3. RUNTIME Retention Policy

Annotation is stored in the `.class` file and available at runtime.

```java
@Retention(RetentionPolicy.RUNTIME)
@interface MyAnnotation {
}
```

### Lifecycle

```text
Source Code → Compiler → Class File → JVM
     ✓             ✓          ✓
```

The annotation can be read using Reflection.

### Example

```java
@Retention(RetentionPolicy.RUNTIME)
@interface Developer {
    String name();
}
```

```java
@Developer(name = "Ketan")
class Employee {
}
```

Read using Reflection:

```java
Class<Employee> cls = Employee.class;

Developer dev =
        cls.getAnnotation(Developer.class);

System.out.println(dev.name());
```

### Output

```text
Ketan
```

### Usage

- Spring Framework
- Hibernate
- JUnit
- Jackson
- Mockito

Most framework annotations use `RUNTIME`.

---

# Comparison Table

| Retention Policy | Stored in .class File | Available at Runtime | Reflection Access |
|------------------|-----------------------|----------------------|-------------------|
| SOURCE | No | No | No |
| CLASS | Yes | No | No |
| RUNTIME | Yes | Yes | Yes |

---

# Spring Example

```java
@Service
public class UserService {
}
```

`@Service` uses:

```java
@Retention(RetentionPolicy.RUNTIME)
```

Why?

Because Spring must discover it at runtime:

```java
Class<?> cls = UserService.class;

cls.isAnnotationPresent(Service.class);
```

Without `RUNTIME`, Spring wouldn't be able to create beans.

---

# Hibernate Example

```java
@Entity
public class Employee {
}
```

Hibernate uses reflection to read:

```java
@Entity
@Id
@Column
```

Therefore these annotations use:

```java
@Retention(RetentionPolicy.RUNTIME)
```

---

# JUnit Example

```java
@Test
public void testAddition() {
}
```

JUnit finds test methods at runtime using reflection.

Therefore:

```java
@Retention(RetentionPolicy.RUNTIME)
```

---

# Interview Questions

## 1. What is Retention Policy?

A Retention Policy

# Meta Annotations in Java

A **Meta Annotation** is an annotation that is applied **to another annotation**.

In simple terms:

> **Annotations used to define the behaviour of other annotations are called Meta Annotations.**

---

# Why Meta Annotations?

When creating a custom annotation, Java needs to know:

- Where the annotation can be used
- How long it should be retained
- Whether it can be inherited
- Whether it should appear in documentation

Meta annotations provide this information.

---

# Common Meta Annotations

Java provides several built-in meta annotations:

1. `@Retention`
2. `@Target`
3. `@Documented`
4. `@Inherited`
5. `@Repeatable`

Package:

```java
java.lang.annotation
```

---

# 1. @Retention

Defines how long an annotation is retained.

```java
@Retention(RetentionPolicy.RUNTIME)
@interface MyAnnotation {
}
```

### Possible Values

```java
SOURCE
CLASS
RUNTIME
```

### Example

```java
@Retention(RetentionPolicy.RUNTIME)
@interface Service {
}
```

This means the annotation is available at runtime and can be read using Reflection.

---

# 2. @Target

Defines where an annotation can be applied.

### Example

```java
@Target(ElementType.METHOD)
@interface Test {
}
```

Usage:

```java
class Demo {

    @Test
    public void testMethod() {
    }
}
```

Valid.

```java
@Test
class Demo {
}
```

Invalid because `@Test` is only allowed on methods.

---

## Common ElementTypes

```java
TYPE
FIELD
METHOD
CONSTRUCTOR
PARAMETER
LOCAL_VARIABLE
ANNOTATION_TYPE
PACKAGE
```

### Example

```java
@Target(ElementType.FIELD)
@interface Column {
}
```

Can only be applied to fields.

---

# 3. @Documented

Indicates that the annotation should appear in JavaDoc.

```java
@Documented
@interface MyAnnotation {
}
```

Without:

```java
@interface MyAnnotation {
}
```

the annotation will not appear in generated JavaDocs.

---

# 4. @Inherited

Allows child classes to inherit the annotation from a parent class.

```java
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@interface MyAnnotation {
}
```

Parent class:

```java
@MyAnnotation
class Parent {
}
```

Child class:

```java
class Child extends Parent {
}
```

Now:

```java
System.out.println(
    Child.class.isAnnotationPresent(MyAnnotation.class)
);
```

### Output

```text
true
```

Without `@Inherited`:

```text
false
```

### Important

`@Inherited` works only on:

```java
ElementType.TYPE
```

(Class-level annotations)

It does not work for methods or fields.

---

# 5. @Repeatable

Allows using the same annotation multiple times.

Without `@Repeatable`:

```java
@Role("ADMIN")
@Role("USER")
class Employee {
}
```

Compilation Error.

---

## With @Repeatable

```java
@Repeatable(Roles.class)
@interface Role {
    String value();
}
```

Container annotation:

```java
@interface Roles {
    Role[] value();
}
```

Usage:

```java
@Role("ADMIN")
@Role("USER")
class Employee {
}
```

Valid.

---

# Creating a Custom Annotation

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Author {

    String name();
}
```

Usage:

```java
@Author(name = "Ketan")
class Employee {
}
```

Here:

- `@Retention` → Meta Annotation
- `@Target` → Meta Annotation
- `@Author` → Custom Annotation

---

# Real Spring Example

Spring's `@Component