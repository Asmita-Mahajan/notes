# Redis Preparation Roadmap for a Java Backend Developer

For a Java backend developer with 2 years of experience, prepare Redis from the basics to intermediate level, focusing on Spring Boot integration, caching, practical implementation, and interview questions.

Redis is commonly used in backend applications for caching database results, improving API response times, managing sessions, rate limiting, and handling temporary data.

## 1. Redis Fundamentals — Must Prepare

- What is Redis?
- Redis architecture and working mechanism
- Redis vs traditional relational databases
- Redis vs MySQL
- Redis vs MongoDB
- Redis vs Memcached
- In-memory data storage
- Key-value data model
- Redis use cases in real-world applications
- Redis advantages and limitations
- Redis persistence vs in-memory operation
- Single-threaded command execution and I/O threading basics
- Redis latency and performance characteristics
- Installing Redis locally and using Redis CLI
- Connecting to Redis using a GUI client

**Interview focus:** Why would you use Redis instead of querying MySQL every time?

## 2. Redis Data Types and Commands — Must Prepare

### 2.1 Strings
- Commands: `SET`, `GET`, `MSET`, `MGET`, `SETNX`, `INCR`, `DECR`, `INCRBY`, `EXPIRE`, `TTL`, `SETEX`, `DEL`
- Use cases: caching API responses, counters, verification codes

### 2.2 Lists
- Commands: `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LLEN`, `BLPOP`, `BRPOP`
- Use cases: queues and ordered collections

### 2.3 Sets
- Commands: `SADD`, `SREM`, `SMEMBERS`, `SISMEMBER`, `SCARD`, `SINTER`, `SUNION`, `SDIFF`
- Use cases: unique values, memberships and set operations

### 2.4 Sorted Sets
- Commands: `ZADD`, `ZRANGE`, `ZRANK`, `ZSCORE`, `ZREM`, `ZREVRANGE`, `ZRANGEBYSCORE`
- Use cases: leaderboards, rankings and time-based ordering

### 2.5 Hashes
- Commands: `HSET`, `HGET`, `HMGET`, `HGETALL`, `HDEL`, `HEXISTS`, `HINCRBY`
- Use cases: storing an object's fields, such as user profile attributes

### 2.6 Other Important Data Types
- Bitmaps
- HyperLogLog
- Geospatial commands
- Streams and their basic use cases

Prioritize Streams for event processing and understand the other types conceptually.

## 3. Keys, Expiration and Memory Management

- Redis key naming conventions
- Key naming strategies and namespacing
- `KEYS` vs `SCAN`
- `EXPIRE`, `PEXPIRE`, `TTL`, `PTTL`
- Persistent keys vs expiring keys
- Removing keys and checking key existence
- Lazy expiration vs active expiration
- Memory limits and `maxmemory`
- Eviction policies:
  - `noeviction`
  - `allkeys-lru`
  - `allkeys-lfu`
  - `volatile-lru`
  - `volatile-lfu`
  - `volatile-ttl`
- Memory usage inspection
- Avoiding large keys and excessive key counts

**Interview focus:** What happens when a cached key expires? What happens when Redis runs out of memory?

## 4. Redis Caching Concepts — Highest Priority

- What is caching and why is it needed?
- Cache-aside pattern (lazy loading)
- Read-through caching
- Write-through caching
- Write-behind / write-back caching
- Cache invalidation strategies
- Cache eviction vs expiration
- Cache hit ratio and cache miss
- Cache warming / preloading
- Time-to-live (TTL) strategy
- Cache stampede / thundering herd problem
- Cache penetration
- Cache avalanche
- Hot keys and hot-key mitigation
- Stale data and consistency between MySQL and Redis
- Cache invalidation after create, update and delete operations
- Negative caching
- Multi-level caching (application cache + Redis)
- Cache key design and serialization
- Handling Redis failures when caching is optional

**Scenario to practise:** Your Spring Boot API fetches employee information from MySQL. Explain how you would cache the result in Redis, update the cache when the employee changes, and prevent stale data.

## 5. Spring Boot + Redis Integration — Highest Priority

- Redis integration using Spring Data Redis
- Adding the Redis dependency in Maven or Gradle
- Redis connection configuration
- `application.properties` / `application.yml` configuration
- `RedisConnectionFactory`
- `RedisTemplate`
- `StringRedisTemplate`
- `RedisSerializer`
- `StringRedisSerializer`
- `GenericJackson2JsonRedisSerializer` and current Jackson-based serialization alternatives
- JSON serialization and deserialization
- `RedisCacheManager`
- `@EnableCaching`
- `@Cacheable`
- `@CachePut`
- `@CacheEvict`
- `@Caching`
- `@CacheConfig`
- Cache names and cache key expressions
- `condition` vs `unless` in `@Cacheable`
- Custom cache key generation
- Per-cache TTL configuration
- Caching DTOs and Java objects
- Redis configuration for multiple caches
- Exception handling and connection timeouts
- Unit testing and integration testing with Redis
- Testcontainers for Redis integration tests

### Example: Spring Boot Caching

```java
@Service
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public EmployeeService(EmployeeRepository employeeRepository) {
        this.employeeRepository = employeeRepository;
    }

    @Cacheable(value = "employees", key = "#id")
    public Employee getEmployeeById(Long id) {
        return employeeRepository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Employee not found"));
    }

    @CachePut(value = "employees", key = "#result.id")
    public Employee updateEmployee(Employee employee) {
        return employeeRepository.save(employee);
    }

    @CacheEvict(value = "employees", key = "#id")
    public void deleteEmployee(Long id) {
        employeeRepository.deleteById(id);
    }
}
```

Understand what happens in each method:

- `@Cacheable`: returns cached data when available; otherwise executes the method and caches the result.
- `@CachePut`: always executes the method and updates the cache with its result.
- `@CacheEvict`: removes the specified cached entry.

Important details:
- Spring's default proxy-based caching does not intercept self-invocation in the usual setup.
- The example assumes the update operation receives an entity with the correct ID; production code should validate and update existing records carefully.

## 6. Redis Advanced Data Structures and Operations

- Redis transactions: `MULTI`, `EXEC`, `DISCARD`, `WATCH`
- Atomic operations
- `SET ... NX ... EX` and safe conditional writes
- Lua scripting using `EVAL`
- Redis Pub/Sub
- Redis Streams
- Consumer groups and message acknowledgments
- Pending messages and message redelivery
- Sorted-set-based scheduling
- Distributed counters
- Rate limiting with counters and TTL
- Sliding-window rate limiting
- Token bucket and leaky bucket concepts
- Idempotency keys for API requests
- Distributed locking with `SET NX PX`
- Lock expiration, ownership tokens and safe release
- Redis-backed session storage
- Spring Session with Redis

**Interview focus:** When would you use Redis Pub/Sub versus Redis Streams? Why is a simple Redis lock not automatically safe in every failure scenario?

## 7. Redis Persistence, Replication and High Availability

- RDB snapshots
- AOF (Append Only File)
- RDB vs AOF
- Hybrid persistence
- Persistence configuration
- Replication: primary-replica architecture
- Asynchronous replication and possible data loss
- Replica reads and consistency implications
- Redis Sentinel
- Automatic failover
- Redis Cluster
- Hash slots and key distribution
- Hash tags for related keys
- Cluster scaling and resharding
- Replication lag
- High availability vs durability
- Backup and recovery basics

For a two-year developer, understand the architecture and common failure scenarios. You do not need to become a Redis administrator before applying for backend roles.

## 8. Redis Performance and Troubleshooting

- Redis latency and throughput
- `SLOWLOG GET`
- `INFO` command and server statistics
- `MONITOR` and why to use it cautiously
- `CLIENT LIST`
- `MEMORY USAGE`
- `redis-cli --latency`
- Connection pooling
- Lettuce vs Jedis clients
- Connection and command timeouts
- Network latency
- Large collections and expensive commands
- Big O complexity of common Redis commands
- Avoiding `KEYS *` in production
- Pipelining and batching
- Network round-trip reduction
- Monitoring memory, CPU and cache hit/miss rates
- Diagnosing slow API responses caused by Redis
- Redis outage handling and graceful degradation

## 9. Redis Security

- Redis authentication and ACLs
- User permissions and command restrictions
- TLS connections
- Network isolation and firewall rules
- Secure credential management
- Avoiding public exposure of Redis
- Disabling or restricting dangerous commands where appropriate
- Data sensitivity and cache retention
- Production configuration best practices

## 10. Docker and Deployment

- Running Redis using Docker
- Redis Docker image and port mapping
- Docker Compose with Spring Boot and Redis
- Redis configuration files
- Environment variables and secrets
- Persistent volumes
- Health checks
- Redis connection configuration across environments
- Local vs test vs production configuration
- Managed Redis services and basic deployment concepts

## 11. Redis Interview Scenarios

| Scenario | Concepts to revise |
|---|---|
| Cache database results | Cache-aside, `@Cacheable`, TTL |
| Update cached employee data | `@CachePut`, invalidation, consistency |
| Prevent repeated database calls | Cache keys, cache hit/miss |
| Implement API rate limiting | Atomic counters, TTL, Lua |
| Store user sessions | Spring Session, expiration |
| Build a leaderboard | Sorted sets |
| Generate unique counters | `INCR`, atomicity |
| Avoid duplicate API requests | Idempotency keys |
| Handle Redis downtime | Timeouts, fallbacks, resilience |
| Prevent cache stampede | Locking, TTL jitter, request coalescing |
| Implement a distributed lock | `SET NX PX`, safe unlock |
| Process events reliably | Streams, consumer groups |
| Scale Redis across nodes | Cluster, hash slots |
| Diagnose high latency | Slow log, command complexity, monitoring |

## 12. Practical Projects

Build at least one project using Java, Spring Boot, MySQL and Redis.

### Project 1: Employee Management API with Redis Caching

- CRUD APIs using Spring Boot and MySQL
- Cache employee records in Redis
- Implement TTL and cache invalidation
- Compare API response times with and without caching
- Handle Redis connection failures

### Project 2: API Rate Limiter

- Limit requests per user or IP
- Use Redis counters and TTL
- Return HTTP 429 when the limit is exceeded
- Handle concurrent requests safely

### Project 3: E-commerce Inventory Cache

- Cache product details and stock information
- Invalidate or update cache after inventory changes
- Prevent overselling with appropriate database concurrency controls
- Explore distributed locking where justified

## 13. Two-Week Redis Study Plan

Assuming you can spend around 1–1.5 hours daily:

| Day | Topics |
|---|---|
| Days 1–2 | Redis fundamentals, architecture, installation and CLI commands |
| Days 3–4 | Strings, hashes, lists, sets, sorted sets, TTL and expiration |
| Days 5–6 | Caching patterns, cache invalidation, stampede and cache consistency |
| Days 7–9 | Spring Data Redis, RedisTemplate, annotations, serializers and testing |
| Days 10–11 | Transactions, atomic operations, Pub/Sub, Streams, rate limiting and locks |
| Day 12 | Persistence, replication, Sentinel and Cluster |
| Day 13 | Performance, troubleshooting, security and Docker |
| Day 14 | Complete project revision and mock interview questions |

## 14. What to Prioritize for Interviews

1. **Highest priority:** Redis fundamentals, data types, TTL, cache-aside, cache invalidation and Spring Boot caching annotations.
2. **High priority:** Serialization, `RedisTemplate`, cache consistency, rate limiting, atomic operations and troubleshooting.
3. **Intermediate:** Distributed locks, Pub/Sub, Streams, persistence, replication and Sentinel.
4. **Learn conceptually first:** Cluster internals, advanced Lua scripting, detailed eviction tuning and large-scale production operations.

The goal is to be able to explain why Redis is used, implement it in a Spring Boot application, and discuss its failure cases and trade-offs.
