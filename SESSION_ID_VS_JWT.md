# Session ID vs. JWT (JSON Web Token)

Both **Session IDs** and **JWTs** are mechanisms used to handle user authentication and state management in web applications. However, they approach the problem using fundamentally opposite architectures: **Stateful** vs. **Stateless**.

---

## Core Comparison Table

| Feature | Session ID (Stateful) | JWT - JSON Web Token (Stateless) |
| :--- | :--- | :--- |
| **Where Data is Stored** | On the **Server** (in memory, Redis, DB)sent with every request from client | On the **Client** (inside token payload, sent with every request) |
| **What Client Holds** | Only a random string/identifier (e.g., `sessionId=xyz123`) | The entire cryptographically signed token (e.g., `eyJhbGciOi...`) |
| **Server Validation** | Requires a lookup on every request (checking Redis/DB) | Requires cryptographic verification (no DB lookup needed) |
| **Revocation / Logout** | **Instant** (simply delete the session from the server store) | **Hard to revoke instantly** (requires blacklisting or short TTLs) |
| **Payload Size** | Very small (just a random ID) | Larger (grows as you add claims/user data inside it) |
| **Scalability** | Harder to scale horizontally (requires shared stores like Redis) | **Highly scalable** (any server can verify token independently) |

---

## 1. Session ID (Stateful Authentication)

### How It Works

1. **Login:** The user sends credentials to the server.
2. **Create Session:** The server authenticates the user, creates a unique Session ID (e.g., `session_98765`), and saves user data (ID, roles, permissions) in a server-side store (like Redis or a DB).
3. **Set Cookie:** The server sends the Session ID back to the browser via an HTTP cookie.
4. **Subsequent Requests:** The browser automatically sends the cookie on every request. The server looks up `session_98765` in Redis to identify the user.

### Pros & Cons

* **Pros:**
  * **Instant Revocation:** If a user logs out or gets banned, deleting the session from Redis logs them out everywhere immediately.
  * **Secure:** Sensitive user data stays strictly on the server.
* **Cons:**
  * **Server Overhead:** Every request requires a database/Redis lookup.
  * **Scaling Complexity:** Multiple backend servers behind a load balancer require a shared session store (e.g., a Redis cluster).

---

## 2. JWT - JSON Web Token (Stateless Authentication)

### How It Works

1. **Login:** The user sends credentials to the server.
2. **Generate Token:** The server authenticates the user and creates a JSON object containing user details (ID, email, roles). It signs this object using a secret key, producing the JWT string.
3. **Return Token:** The server sends the JWT back to the client. The client stores it in `localStorage`, `sessionStorage`, or an `HttpOnly` cookie.
4. **Subsequent Requests:** The client sends the JWT in HTTP headers (e.g., `Authorization: Bearer eyJhbGci...`).
5. **Server Verification:** The server uses its secret key to mathematically verify the signature and decodes the payload to identify the user—**without hitting a database**.

### Pros & Cons

* **Pros:**
  * **Stateless & Scalable:** Ideal for microservices. Server A can issue a token, and Server B can verify it independently without a shared store.
  * **No DB Lookup:** Fast processing since validation is purely cryptographic.
* **Cons:**
  * **Hard to Revoke:** Tokens remain valid until expiration unless complex workarounds (like token blacklisting) are implemented.
  * **Payload Exposure:** The payload is base64-encoded, not encrypted. Never place sensitive data (passwords, secret keys) inside a JWT.
  * **Token Bloat:** Large payloads increase request header sizes and consume extra bandwidth.

---

## Analogy to Remember

* **Session ID is like a Movie Ticket Stub:** The ticket itself doesn't contain your personal details. It only has a code (`#12345`). When presented, the usher scans it and looks up your reservation details in the central database.
* **JWT is like a Passport:** It contains your name, photo, and nationality printed directly on it, stamped with an official seal. Any border officer can verify its authenticity by checking the seal, without needing to make a call to a central database.

---

## Summary Decision Matrix

* **Use Session IDs if:** You are building a monolithic application, require strict security with instant revocation capabilities, or want user session data stored strictly server-side.
* **Use JWTs if:** You are building a modern microservices architecture, a Single Page Application (SPA), or a mobile app API where stateless scalability across independent services is paramount.



# HTTP Methods and Idempotency Explained

In REST APIs, we commonly use `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`. Each method performs a different operation, and not all methods are idempotent.

> **Remember:** Idempotency means executing the same request multiple times has the same intended effect on the server as executing it once.

Let's understand each method using a Spring Boot User API example.

---

## 1. GET: Idempotent ✅

### Purpose
`GET` is used to retrieve data from the server.

### Example
```http
GET /users/101
```

Suppose the database contains:

| ID | Name | Salary |
| :--- | :--- | :--- |
| 101 | Asmita | 50000 |

- **First request:** Returns Asmita's details. No database changes.
- **Second request:** Returns Asmita's details. No database changes.
- **Third request:** Returns Asmita's details. No database changes.

### Why is GET idempotent?
Because `GET` only retrieves data. It does not request a modification to the resource.

> **Important:** `GET` is also a **safe** HTTP method. Safe means the client does not request any change to server resources. Even if the response changes because another user updates the database, `GET` remains idempotent.

---

## 2. POST: Not Idempotent ❌

### Purpose
`POST` is commonly used to create a new resource.

### Example
```http
POST /users
Content-Type: application/json

{
  "name": "Asmita",
  "salary": 50000
}
```

Assume the backend generates a new ID for every request.

- **First request:**
  | ID | Name | Salary |
  | :--- | :--- | :--- |
  | 101 | Asmita | 50000 |

- **Second request:**
  | ID | Name | Salary |
  | :--- | :--- | :--- |
  | 101 | Asmita | 50000 |
  | 102 | Asmita | 50000 |

- **Third request:** Another user is created with ID `103`.

### Why is POST not idempotent?
Because sending the same request multiple times can create multiple resources. Every request can change the database state.

> **Important:** `POST` can be designed to behave idempotently—for example, by using an idempotency key to prevent duplicate transactions. However, HTTP does not guarantee `POST` idempotency.

---

## 3. PUT: Idempotent ✅

### Purpose
`PUT` is used to create or replace a resource at a specific URI.

### Example
```http
PUT /users/101
Content-Type: application/json

{
  "name": "Asmita",
  "salary": 60000
}
```

Suppose the original salary is `50000`.

- **First request:** Salary becomes `60000`.
- **Second request:** Salary remains `60000`.
- **Third request:** Salary remains `60000`.

### Why is PUT idempotent?
Because `PUT` sets the resource to the state specified in the request. Regardless of how many times you send the same request, the intended final state remains unchanged.

### Spring Boot Example
```java
@PutMapping("/users/{id}")
public User updateUser(
        @PathVariable Long id,
        @RequestBody User updatedUser) {
    User user = userRepository.findById(id)
            .orElseThrow();
    user.setName(updatedUser.getName());
    user.setSalary(updatedUser.getSalary());
    return userRepository.save(user);
}
```

Calling this endpoint multiple times with identical data results in the same final user details.

---

## 4. PATCH: May or May Not Be Idempotent ⚠️

### Purpose
`PATCH` is used to partially modify a resource. Unlike `PUT`, which typically replaces the resource representation, `PATCH` modifies selected parts.

### Example 1: Idempotent PATCH
```http
PATCH /users/101
Content-Type: application/json

{
  "salary": 60000
}
```

Assuming the endpoint interprets this as setting the salary:
- **First request:** Salary becomes `60000`.
- **Second request:** Salary remains `60000`.
- **Third request:** Salary remains `60000`.

✅ This `PATCH` operation is idempotent.

### Example 2: Non-Idempotent PATCH
Suppose `PATCH` increases salary by `1000`:

```java
user.setSalary(user.getSalary() + 1000);
```

Starting salary = `50000`.

| Request | Salary |
| :--- | :--- |
| First | 51000 |
| Second | 52000 |
| Third | 53000 |

❌ This `PATCH` operation is not idempotent.

### Why?
Because every request produces an additional change.

**Conclusion:** `PATCH` idempotency depends on the operation being performed.

---

## 5. DELETE: Idempotent ✅

### Purpose
`DELETE` is used to remove a resource.

### Example
```http
DELETE /users/101
```

Suppose user `101` exists in the database:
- **First request:** User `101` is deleted. Response: `204 No Content`.
- **Second request:** User `101` is already deleted. Response might be `404 Not Found`.
- **Third request:** User `101` still does not exist. Response might again be `404 Not Found`.

### But Wait!
You might wonder: If the first request returns `204` and the second returns `404`, how is `DELETE` idempotent?

Because idempotency is not about returning the same HTTP response. It is about the intended effect on the server. After the first request, the user is deleted. After the second request, the user is still deleted.

✅ Therefore, `DELETE` is idempotent.

---

## 6. Comparison of All HTTP Methods

| HTTP Method | Purpose | Idempotent? | Safe? |
| :--- | :--- | :--- | :--- |
| `GET` | Retrieve data | ✅ Yes | ✅ Yes |
| `POST` | Create/process data | ❌ Not guaranteed | ❌ No |
| `PUT` | Create/replace resource | ✅ Yes | ❌ No |
| `PATCH` | Partially update resource | ⚠️ Depends | ❌ No |
| `DELETE` | Delete resource | ✅ Yes | ❌ No |
| `HEAD` | Retrieve response headers | ✅ Yes | ✅ Yes |
| `OPTIONS` | Get communication options | ✅ Yes | ✅ Yes |

### Safe vs. Idempotent
- **Safe:** The method does not request a change to server state.
- **Idempotent:** Repeating the same request has the same intended effect as sending it once.

Every safe HTTP method is idempotent, but not every idempotent method is safe.

---

## 7. Important Interview Question

**Q: If POST and PUT can both create resources, why is PUT idempotent but POST is not?**

**POST example:**
```http
POST /users
{
  "name": "Asmita"
}
```
The server typically generates a new ID. Sending the request three times may create:
- User `101`
- User `102`
- User `103`

**PUT example:**
```http
PUT /users/101
{
  "name": "Asmita"
}
```
Here, the client identifies the target resource. Sending the request three times creates or replaces the same resource, `/users/101`. It does not create three different users.

### Interview Answer
`GET`, `PUT`, and `DELETE` are idempotent HTTP methods. `POST` is not guaranteed to be idempotent because repeated requests can create multiple resources or trigger repeated actions. `PATCH` may or may not be idempotent depending on its implementation.

---

## Easy Way to Remember
- **GET:** Read the same resource repeatedly.
- **POST:** Create or process something, potentially multiple times.
- **PUT:** Set the resource to a specific state.
- **PATCH:** Modify part of a resource.
- **DELETE:** Remove the resource, even if it is already removed.

> **One final point for Spring Boot:** Using `@PutMapping` does not automatically make your Java code idempotent. You must implement the endpoint so that repeated identical requests have the same intended effect.