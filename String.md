# String Class in Java

The **`String`** class in Java represents a sequence of characters. It is one of the most commonly used classes and belongs to the **`java.lang`** package, which is automatically imported into every Java program.

## Creating Strings

```java
String name = "Ketan";
```

or

```java
String name = new String("Ketan");
```

---

## Key Features of String

### 1. Immutable

Once a `String` object is created, its value cannot be changed.

```java
String str = "Hello";
str.concat(" World");

System.out.println(str);
```

**Output:**

```text
Hello
```

`concat()` creates a new string, but the original string remains unchanged.

To store the result:

```java
str = str.concat(" World");

System.out.println(str);
```

**Output:**

```text
Hello World
```

---

### 2. Stored in String Pool

String literals are stored in a special memory area called the **String Constant Pool**.

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);
```

**Output:**

```text
true
```

Both references point to the same object in the pool.

---

### 3. Commonly Used Methods

```java
String str = "Hello Java";
```

| Method | Description |
|----------|-------------|
| `length()` | Returns string length |
| `charAt(index)` | Returns character at the specified index |
| `substring(start)` | Extracts a substring |
| `toUpperCase()` | Converts to uppercase |
| `toLowerCase()` | Converts to lowercase |
| `contains()` | Checks for a substring |
| `equals()` | Compares string contents |
| `trim()` | Removes leading and trailing spaces |

#### Example

```java
String str = "Hello Java";

System.out.println(str.length());      // 10
System.out.println(str.charAt(0));     // H
System.out.println(str.toUpperCase()); // HELLO JAVA
```

---

### 4. Difference Between `==` and `equals()`

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

**Output:**

```text
false
true
```

- `==` compares object references.
- `equals()` compares actual string contents.

---

## Why is String Immutable?

Some benefits are:

- Security (used in URLs, database connections, and file paths)
- Thread safety
- Better performance through the String Pool
- Hash code caching for collections like `HashMap`

---

## Interview Definition

> **String is an immutable class in Java used to represent a sequence of characters. String objects are stored in the String Constant Pool when created using literals, and any modification operation creates a new String object rather than changing the existing one.**

---

# StringBuilder in Java

`StringBuilder` is a mutable sequence of characters introduced in Java 5. Unlike `String`, its contents can be modified without creating a new object.

## Creating a StringBuilder

```java
StringBuilder sb = new StringBuilder("Hello");
```

## Common Methods

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" Java");
sb.insert(5, " World");
sb.delete(5, 11);
sb.reverse();

System.out.println(sb);
```

| Method | Description |
|----------|-------------|
| `append()` | Adds text at the end |
| `insert()` | Inserts text at a specified position |
| `delete()` | Removes characters |
| `replace()` | Replaces characters |
| `reverse()` | Reverses the string |
| `toString()` | Converts to `String` |

### Example

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Programming");

System.out.println(sb);
```

**Output:**

```text
Java Programming
```

## Characteristics

- Mutable
- Not thread-safe
- Faster than `StringBuffer`
- Recommended for single-threaded applications

---

# StringBuffer in Java

`StringBuffer` is also a mutable sequence of characters. It provides the same functionality as `StringBuilder` but is synchronized, making it thread-safe.

## Creating a StringBuffer

```java
StringBuffer sb = new StringBuffer("Hello");
```

## Common Methods

```java
StringBuffer sb = new StringBuffer("Java");

sb.append(" Programming");

System.out.println(sb);
```

**Output:**

```text
Java Programming
```

| Method | Description |
|----------|-------------|
| `append()` | Adds text at the end |
| `insert()` | Inserts text at a specified position |
| `delete()` | Removes characters |
| `replace()` | Replaces characters |
| `reverse()` | Reverses the string |
| `toString()` | Converts to `String` |

## Characteristics

- Mutable
- Thread-safe (Synchronized)
- Slower than `StringBuilder`
- Recommended for multi-threaded applications

---

# String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|----------|---------|--------------|--------------|
| Mutable | No | Yes | Yes |
| Thread Safe | Yes (Immutable) | No | Yes |
| Performance | Slow for frequent modifications | Fastest | Slower than StringBuilder |
| Synchronization | Not Required | No | Yes |
| Memory Usage | More (creates new objects) | Less | Less |
| Best Use Case | Read-only text | Single-threaded modifications | Multi-threaded modifications |

---

# Interview Question: String vs StringBuilder vs StringBuffer

### String

```java
String str = "Java";
str.concat(" Programming");

System.out.println(str);
```

**Output:**

```text
Java
```

### StringBuilder

```java
StringBuilder sb = new StringBuilder("Java");
sb.append(" Programming");

System.out.println(sb);
```

**Output:**

```text
Java Programming
```

### StringBuffer

```java
StringBuffer sb = new StringBuffer("Java");
sb.append(" Programming");

System.out.println(sb);
```

**Output:**

```text
Java Programming
```

---

# Interview Definition

> **String is immutable, meaning any modification creates a new object. StringBuilder and StringBuffer are mutable classes used for modifying strings without creating new objects. StringBuilder is faster but not thread-safe, while StringBuffer is thread-safe because its methods are synchronized.**


# Difference Between StringBuilder and StringBuffer

Both **StringBuilder** and **StringBuffer** are mutable classes used to modify strings without creating new objects. The primary difference between them is **thread safety**.

---

## Comparison Table

| Feature | StringBuilder | StringBuffer |
|----------|--------------|--------------|
| Mutability | Mutable | Mutable |
| Thread Safety | Not Thread-Safe | Thread-Safe |
| Synchronization | Not Synchronized | Synchronized |
| Performance | Faster | Slower |
| Introduced In | Java 5 | Java 1.0 |
| Memory Efficiency | Efficient | Slightly Less Efficient |
| Use Case | Single-threaded Applications | Multi-threaded Applications |

---

## StringBuilder Example

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Programming");
sb.append(" Language");

System.out.println(sb);
```

**Output**

```text
Java Programming Language
```

### Characteristics

- Mutable
- Not synchronized
- Better performance
- Suitable for single-threaded environments

---

## StringBuffer Example

```java
StringBuffer sb = new StringBuffer("Java");

sb.append(" Programming");
sb.append(" Language");

System.out.println(sb);
```

**Output**

```text
Java Programming Language
```

### Characteristics

- Mutable
- Synchronized
- Thread-safe
- Suitable for multi-threaded environments

---

## Why is StringBuilder Faster?

`StringBuffer` methods are synchronized:

```java
public synchronized StringBuffer append(String str)
```

`StringBuilder` methods are not synchronized:

```java
public StringBuilder append(String str)
```

Since synchronization introduces additional overhead, `StringBuilder` performs better than `StringBuffer`.

---

## When to Use StringBuilder?

Use **StringBuilder** when:

- Multiple modifications to a string are required.
- The application is single-threaded.
- High performance is important.

```java
StringBuilder sb = new StringBuilder();

for(int i = 0; i < 1000; i++) {
    sb.append(i);
}
```

---

## When to Use StringBuffer?

Use **StringBuffer** when:

- Multiple threads access the same object.
- Thread safety is required.
- Data consistency is more important than performance.

```java
StringBuffer sb = new StringBuffer();

sb.append("Java");
```

---

## Interview Question

### What is the difference between StringBuilder and StringBuffer?

> Both StringBuilder and StringBuffer are mutable classes used for string manipulation. The main difference is that StringBuffer is synchronized and thread-safe, whereas StringBuilder is not synchronized and therefore faster. StringBuilder is preferred in single-threaded applications, while StringBuffer is used in multi-threaded environments where thread safety is required.

---

## Quick Summary

| String | StringBuilder | StringBuffer |
|----------|--------------|--------------|
| Immutable | Mutable | Mutable |
| Thread Safe (Immutable) | No | Yes |
| Slow for Modifications | Fast | Slower |
| Creates New Objects | Modifies Existing Object | Modifies Existing Object |
| Best for Read-Only Data | Best for Single-Threaded Operations | Best for Multi-Threaded Operations |


# Regular Expressions (Regex) in Java

## What are Regular Expressions?

**Regular Expressions (Regex)** are patterns used to search, validate, extract, split, and manipulate text. Java provides built-in support for regex through the **`java.util.regex`** package and several methods available in the **`String`** class.

Regex is commonly used for:

- Email validation
- Phone number validation
- Password validation
- Searching text
- Replacing text
- Splitting strings
- Extracting specific data from text

---

# Common Regex Symbols

| Regex | Meaning |
|---------|---------|
| `.` | Any single character |
| `\d` | Any digit (0-9) |
| `\D` | Any non-digit |
| `\w` | Any word character (a-z, A-Z, 0-9, _) |
| `\W` | Any non-word character |
| `\s` | Any whitespace |
| `\S` | Any non-whitespace |
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `^` | Start of string |
| `$` | End of string |
| `{n}` | Exactly n occurrences |
| `{n,m}` | Between n and m occurrences |

---

# Using Regex with String Methods

Java provides several methods in the `String` class that accept regular expressions.

## 1. matches()

Checks whether an entire string matches a regex pattern.

```java
String mobile = "9876543210";

System.out.println(mobile.matches("\\d{10}"));
```

**Output**

```text
true
```

### Explanation

- `\d` → Any digit
- `{10}` → Exactly 10 digits

---

## 2. replaceAll()

Replaces all matches of a regex.

```java
String text = "Java123Programming456";

String result = text.replaceAll("\\d", "");

System.out.println(result);
```

**Output**

```text
JavaProgramming
```

### Explanation

All digits are removed from the string.

---

## 3. replaceFirst()

Replaces only the first occurrence matching the regex.

```java
String text = "Java123Java456";

String result = text.replaceFirst("Java", "Spring");

System.out.println(result);
```

**Output**

```text
Spring123Java456
```

---

## 4. split()

Splits a string based on a regex.

```java
String str = "Java,Spring,Hibernate";

String[] technologies = str.split(",");

for(String tech : technologies) {
    System.out.println(tech);
}
```

**Output**

```text
Java
Spring
Hibernate
```

---

# Using Pattern and Matcher Classes

Java provides two important regex classes:

- `Pattern`
- `Matcher`

## Pattern

A compiled representation of a regular expression.

```java
Pattern pattern = Pattern.compile("Java");
```

## Matcher

Used to match the pattern against input text.

```java
Matcher matcher = pattern.matcher("I am learning Java");
```

---

## Example

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class RegexDemo {

    public static void main(String[] args) {

        Pattern pattern = Pattern.compile("Java");
        Matcher matcher = pattern.matcher("I am learning Java");

        System.out.println(matcher.find());
    }
}
```

**Output**

```text
true
```

---

# Email Validation Example

```java
String email = "test@gmail.com";

boolean valid = email.matches(
    "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$"
);

System.out.println(valid);
```

**Output**

```text
true
```

---

# Password Validation Example

Password must contain:

- At least one uppercase letter
- At least one lowercase letter
- At least one digit
- Minimum 8 characters

```java
String password = "Java@123";

boolean valid = password.matches(
    "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d).{8,}$"
);

System.out.println*valid);
```

**Output**

```text
t*ue
```

---

# Extracting Numbers *rom a String

```java
String text * "Order123Amount456";

String numb*rs = text.replaceAll("\\D", "");

*ystem.out.println(numbers);
```

****tput**

```text
123456
```

### *xplanation

- `\D` matches all non*digit characters.
- All non-digits*are removed.

---

# Pattern vs Ma*cher

| Class | Purpose |
|-------*-|----------|
| `Pattern` | Compil*s the regular expression |
| `Matc*er` | Performs matching operations*|
| `Pattern.compile()` | Creates * regex pattern |
| `matcher()` | C*eates a matcher object |
| `find()* | Searches for a pattern |
| `mat*hes()` | Checks entire string |
| *group()` | Retrieves matched text *

---

# Advantages of Regex

- Si*plifies complex string operations
* Reduces code length
- Useful for *alidation
- Improves text-processi*g efficiency
- Widely used in web *nd enterprise applications

---

#*Interview Question

## What are Re*ular Expressions in Java, and how *re they used with strings?

> Regu*ar Expressions (Regex) are pattern* used for matching, searching, val*dating, splitting, and replacing t*xt in Java. Java supports regex th*ough the `java.util.regex.Pattern`*and `Matcher` classes, as well as *tring methods such as `matches()`,*`replaceAll()`, `replaceFirst()`, *nd `split()`. Regex is commonly us*d for validating emails, phone num*ers, passwords, and processing tex* efficiently.

---

# Quick Summar*

| Method | Purpose |
|----------*----------|
| `matches()` | Valida*es entire string |
| `replaceAll()` | Replaces all matches |
| `replaceFirst()` | Replaces first match |
| `split()` | Splits text using regex |
| `Pattern.compile()` | Creates regex pattern |
| `Matcher.find()` | Searches text |
| `Matcher.matches()` | Matches complete input |

### Example

```java
String email = "user@gmail.com";

if(email.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$")) {
    System.out.println("Valid Email");
}
```

**Output**

```text
Valid Email
```