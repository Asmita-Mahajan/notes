# System Architecture Components: Reverse Proxy, Load Balancer, and API Gateway

These three components are fundamental in microservices and distributed system architectures, but each solves a distinct problem.

---

## 1. Reverse Proxy

A reverse proxy sits between clients and backend servers to handle incoming traffic and shield the internal topology.

### Architecture Flow
```
Client --> Reverse Proxy --> Backend Server
```

### Popular Tools
- Nginx
- Apache HTTP Server
- HAProxy

### Key Functions
- Receives client requests.
- Forwards requests to backend servers.
- Hides internal server details from the outside world.
- Handles SSL termination, caching, compression, and request filtering.

### Example Scenario
- **Request:** A user accesses `https://myapp.com`
- **Execution:** Nginx receives the secure request and forwards it to an internal instance at `http://localhost:8080`.

### Key Benefits
- **Security:** Hides internal backend server addresses.
- **SSL/TLS Offloading:** Centralizes certificate management.
- **Performance:** Implements request filtering and response caching.

---

## 2. Load Balancer

A load balancer distributes incoming network traffic across multiple server instances to prevent overloading any single server.

### Architecture Flow
```
                --> Server 1
Client --> LB   --> Server 2
                --> Server 3
```

### Problem Solved
- **Without Load Balancing:** 10,000 users hit `Server 1` directly $\rightarrow$ `Server 1` crashes.
- **With Load Balancing:** 10,000 users hit the `Load Balancer`, which spreads traffic evenly across `S1`, `S2`, and `S3`.

### Common Algorithms
- **Round Robin:** Sequentially routes requests ($R_1 \to S_1, R_2 \to S_2, R_3 \to S_3, R_4 \to S_1$).
- **Least Connections:** Routes requests to the server handling the fewest active connections.

### Popular Tools
- AWS ELB / ALB
- Nginx
- HAProxy
- F5

### Key Benefits
- **High Availability:** Ensures services stay up even if a server fails.
- **Scalability:** Allows adding or removing servers dynamically.
- **Fault Tolerance:** Automates health checks and routes traffic around unhealthy instances.

---

## 3. API Gateway

An API Gateway acts as the single entry point for all client requests in a microservices architecture, handling cross-cutting concerns.

### Architecture Flow
```
Client 
  |
  v
API Gateway
  |
  +--> User Service
  +--> Order Service
  +--> Payment Service
```

### Problem Solved
- **Without API Gateway:** The client (e.g., Mobile App) must directly interface with, authenticate against, and track URLs for every individual backend service.
- **With API Gateway:** The client communicates with a single unified endpoint.

### Core Features
- **Routing:** Directs paths like `/api/users` $\to$ User Service and `/api/orders` $\to$ Order Service.
- **Authentication & Authorization:** Validates JWT tokens or credentials prior to forwarding requests.
- **Rate Limiting:** Enforces quotas (e.g., max 100 requests/minute per user).
- **Request Aggregation:** Combines responses from multiple services into a single response payload for the client.

### Popular Tools
- Spring Cloud Gateway
- Kong
- Apigee
- AWS API Gateway

---

## Comparison Table

| Feature | Reverse Proxy | Load Balancer | API Gateway |
| :--- | :--- | :--- | :--- |
| **Main Purpose** | Forward requests & hide servers | Distribute traffic for scale | Manage, route, & secure APIs |
| **SSL Termination** | Yes | Yes | Yes |
| **Routing** | Basic | Basic | Advanced (path, header, auth-based) |
| **Authentication** | Limited | No | Yes |
| **Rate Limiting** | Limited | No | Yes |
| **Load Distribution** | Sometimes | Yes | Sometimes |
| **Microservices Support** | Limited | Limited | Excellent |

---

## Real-World Spring Boot Architecture Example

```
Users
  |
  v
API Gateway (e.g., Spring Cloud Gateway)
  |
  v
Load Balancer
  |
  +--> User Service Instance 1 (Spring Boot)
  +--> User Service Instance 2 (Spring Boot)
  +--> User Service Instance 3 (Spring Boot)
  |
  +--> Order Service Instance 1 (Spring Boot)
  +--> Order Service Instance 2 (Spring Boot)
```

---

## Summary for Interviews

- **Reverse Proxy:** Forwards client requests to backend servers and hides internal infrastructure from external users.
- **Load Balancer:** Distributes network traffic across multiple server instances to ensure scalability and high availability.
- **API Gateway:** Serves as the single entry point for microservices, handling advanced routing, security authentication, rate limiting, and request monitoring.

> **Spring Boot Tip:** Nginx is commonly deployed as both a **Reverse Proxy** and a **Load Balancer**, while **Spring Cloud Gateway** is the standard choice for an **API Gateway**.