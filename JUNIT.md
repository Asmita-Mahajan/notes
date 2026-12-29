# JUnit in Java

**JUnit** is the most popular **unit testing framework** for Java. It is used to test individual units (methods/classes) of an application to ensure they work as expected.

## Why Use JUnit?

- Automates testing
- Detects bugs early
- Improves code quality
- Supports Test-Driven Development (TDD)
- Makes code changes safer through regression testing

---

## Maven Dependency (JUnit 5)

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.13.4</version>
    <scope>test</scope>
</dependency>
```

---

# Basic Example

## Class to Test

```java
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }
}
```

## JUnit Test Class

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void testAdd() {
        Calculator calculator = new Calculator();

        int result = calculator.add(2, 3);

        assertEquals(5, result);
    }
}
```

---

# Common Assertions

Assertions verify that the actual result matches the expected result.

| Assertion | Description |
|------------|------------|
| `assertEquals()` | Checks equality |
| `assertNotEquals()` | Checks inequality |
| `assertTrue()` | Checks condition is true |
| `assertFalse()` | Checks condition is false |
| `assertNull()` | Checks value is null |
| `assertNotNull()` | Checks value is not null |
| `assertThrows()` | Verifies exceptio* |
| `*ssertSame()` | Checks same object *eference |

## Example

```java
@T*st
void assertionsExample() {
    *ssertEquals(10, 5 + 5);
    assert*rue(10 > 5*;
    assert*otNull(new String("JUnit"));
}
```*
---

# Important Annotations

##*`@Test`

Marks a*method as a test case.

```java*@Test
void test*ethod() {
}
```

*# `@BeforeEach*

Runs before every test method.

*``java
@BeforeEach
void setup() {
*   System*out.println("Runs before each test*);
}
```

*# `@AfterEach`

Runs after*every test*method.

```java
@AfterEach
void c*eanup() {
    System*out.println("Runs after each test"*;
}
```

## `@BeforeAll`

Runs onc* before all tests.

```java*@BeforeAll
static void init() {
}
*`*

## `@AfterAll`

Runs once*after all tests.

```java*@AfterAll*static void destroy() {
}
```

*--

# Testing Exceptions

## Metho*

```java*public int divide(int a* int b) {
*   return a / b;
}
```

*# Test

*``java
@Test
void test*xception() {

    assertThrows(
  *     ArithmeticException.class,
  *     () ->*calculator.divide(10, 0)
    );
}
*``

---

# Parameter*zed Tests

Run the*same test with different inputs.

*``java
@ParameterizedTest
@ValueSo*rce*ints = {1, 2, 3, 4, 5})
void*testPositiveNumbers(int number) {
*   assert*rue(number > 0);
}
```

*--

#*Test Lifecycle

```text
@BeforeAll*    ↓
@BeforeEach
@Test 1
@*fter*ach
    ↓
*BeforeEach
@Test*2
@AfterEach
    ↓**AfterAll
```

*--

# JUnit 4 vs JUnit 5

| Featur* | JUnit 4*| JUnit 5 |
|----------*----------|----------|
| Test*Annotation*| `@Test` | `@Test* |
| Extension*Model | Limited | Powerful |
| Par*meter*zed Tests | Separate Runner | Buil*-in |
| Nested Tests | No | Yes |
* Java Version | Older | Modern |

*--

# Best Practices

1.*Keep one test focused on one behav*our.
2. Use meaningful test names.*
```java
@Test
void should*eturnSumWhenTwoNumbersAreAdded() {*}
```

*. Follow the **AAA Pattern**:

```*ext
Arrange -> Create Data
Act    *-> Call Method*Assert  -> Verify Result
```

*# Example

```java
@Test
void shou*d*ddTwoNumbers() {

    // Arrange
 *  Calculator calculator = new Calc*lator();

    // Act
   *int result*= calculator.add(2, 3);

    // As*ert
    assert*quals(5* result);
}
```

---

# JUnit in S*ring Boot

As a*Spring Boot developer, you'll comm*nly use:

```java
@SpringBootTest
*lass ApplicationTest {

    @Test
*   void contextLoads() {
    }
}
`*`

## For Controller Testing

```j*va*@WebMvcTest(UserController.class)
*``

## For Repository Testing

```*ava
@DataJpaTest
``*

##*For Service Layer Testing with Moc*ito

```java
@ExtendWith(MockitoEx*ension.class)
class UserServiceTes* {

    @Mock
    private UserRepo*itory repository;

    @InjectMock*
    private UserService service;
*
```

*--

# Interview Questions

1.*What is JUnit?
2.*Difference between JUnit 4 and JUn*t 5?
3.*What are assertions?
4.*Explain `@BeforeEach` and `@Before*ll`.
5.*How do you test exceptions?
6.*What is a parameterized test*
7.*How do you write unit tests for Sp*ing Boot services using Mockito?
8* Difference between unit testing a*d integration testing?

---

Since*you're working with Spring Boot, t*e next important topic after **JUn*t** is **Mockito**, as JUnit and*Mockito are typically used togethe**for service-layer testing.
*```*