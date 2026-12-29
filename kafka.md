Must-Prepare Questions for 2 Years Experience
What is Kafka?
What is Topic, Partition, Offset?
What is Consumer Group?
How does Kafka ensure scalability?
Difference between Kafka and RabbitMQ?
What is Rebalancing?
What is Replication Factor?
What happens when a broker fails?
What is Consumer Lag?
What is ACKS?
What is Exactly Once Processing?
How does @KafkaListener work?
What is Dead Letter Topic (DLT)?
How do you handle failed messages?
How do you monitor Kafka in production?


# What is Kafka?

**Apache Kafka** is a distributed event streaming platform used to publish, store, and process large volumes of real-time data. 

Think of Kafka as a high-speed messaging system that allows different applications (microservices) to communicate asynchronously.

---

## Real-World Example

Consider an e-commerce application:
1. User places an order.
2. **Order Service** creates the order.
3. **Payment Service** processes payment.
4. **Inventory Service** updates stock.
5. **Notification Service** sends email/SMS.

Instead of each service calling every other service directly, the Order Service publishes an event to Kafka:

```text
Order Service
      |
      v
 Kafka Topic (orders)
      |
      +--> Payment Service
      +--> Inventory Service
      +--> Notification Service
```

This makes the system more scalable and loosely coupled.

---

## Kafka Components

### 1. Producer
The application that sends messages to Kafka.

```java
kafkaTemplate.send("orders", "Order Created");
```
*Here, the application is the Producer.*

### 2. Topic
A logical channel where messages are stored.

**Examples:**
* `orders`
* `payments`
* `notifications`

*Messages related to orders go into the `orders` topic.*

### 3. Broker
A Kafka server that stores topics and messages.

```text
Broker 1
Broker 2
Broker 3
```
*Multiple brokers form a Kafka cluster.*

### 4. Consumer
The application that reads messages from Kafka.

```java
@KafkaListener(topics = "orders")
public void consume(String msg) {
    System.out.println(msg);
}
```

### 5. Partition
Topics are divided into partitions for scalability.

```text
Orders Topic
├── Partition 0
├── Partition 1
└── Partition 2
```
*More partitions allow more parallel processing.*

### 6. Offset
Each message gets a unique sequence number called an offset.

| Offset | Message |
| :--- | :--- |
| `0` | Order1 |
| `1` | Order2 |
| `2` | Order3 |

*Consumers track offsets to know which messages have been processed.*

---

## How Kafka Works

```text
Producer
   |
   v
+----------+
|  Topic   |
+----------+
   |
   v
Consumer
```

### Step-by-Step
1. **Producer** sends a message.
2. **Kafka** stores the message in a topic.
3. **Consumer** reads the message.
4. **Kafka** keeps track of message offsets.

---

## Why Use Kafka?

* **High Throughput:** Can handle millions of messages per second.
* **Scalability:** Add more brokers and partitions when traffic increases.
* **Fault Tolerance:** Data can be replicated across multiple brokers.
* **Real-Time Processing:** Used for:
  * Payment processing
  * Activity tracking
  * Log aggregation
  * Fraud detection
  * Order processing

---

## Kafka vs. Traditional Database

| Feature | Traditional Database | Apache Kafka |
| :--- | :--- | :--- |
| **Storage Model** | Stores current state | Stores event streams |
| **Data Access** | Query data | Consume events |
| **Operations** | CRUD operations | Publish / Subscribe |
| **Performance** | Limited throughput | Very high throughput |

---

## Common Interview Answer

> *"Apache Kafka is a distributed event streaming platform used for real-time data processing and communication between applications. It works on a Producer-Topic-Consumer model, where producers publish messages to topics and consumers read them. Kafka provides high throughput, scalability, fault tolerance, and supports real-time event-driven architectures."*


## 1. What is Topic, Partition, and Offset?

### Topic
A **Topic** is a logical channel/category where messages are stored.

**Examples:**
* `orders`
* `payments`
* `notifications`

*If an Order Service sends order events, they go into the `orders` topic.*

### Partition
A Topic is divided into multiple **Partitions** to allow parallel processing.

```text
Orders Topic
├── Partition 0: [ Order1 ] -> [ Order4 ]
├── Partition 1: [ Order2 ] -> [ Order5 ]
└── Partition 2: [ Order3 ] -> [ Order6 ]
```

**Why partitions?**
* Increase throughput
* Enable parallel consumption
* Improve scalability

### Offset
Every message inside a partition gets a unique sequence number called an **Offset**.

**Partition 0:**

| Offset | Message |
| :--- | :--- |
| `0` | Order1 |
| `1` | Order4 |
| `2` | Order7 |

*Consumers use offsets to track which messages have already been processed.*

> **Interview Answer:**  
> *"A Topic is a logical channel used to store messages. Each topic can have multiple partitions for scalability. Every message within a partition is identified by a unique offset that helps consumers track their reading position."*

---

## 2. What is a Consumer Group?

A **Consumer Group** is a group of consumers working together to consume messages from a topic.

### Example
* **Topic:** `Orders Topic` (3 Partitions)
* **Consumer Group:** `Order-Processors` (`Consumer1`, `Consumer2`, `Consumer3`)

```text
Partition 0  --->  Consumer1
Partition 1  --->  Consumer2
Partition 2  --->  Consumer3
```

*Each partition is consumed by only one consumer within the same group.*

**Why Consumer Groups?**
* Load balancing
* Parallel processing
* Scalability

### Scenario: 5 Consumers, 3 Partitions
If there are more consumers than partitions in a single group, the extra consumers remain idle:

```text
Partition 0  --->  Consumer1
Partition 1  --->  Consumer2
Partition 2  --->  Consumer3
                   Consumer4 (Idle)
                   Consumer5 (Idle)
```

*Only 3 consumers can actively consume because there are only 3 partitions.*

> **Interview Answer:**  
> *"A Consumer Group is a collection of consumers that cooperate to consume messages from a topic. Kafka distributes partitions among consumers in the group, ensuring that each partition is processed by only one consumer at a time."*

---

## 3. How Does Kafka Ensure Scalability?

Kafka achieves scalability through three core mechanisms:

### A. Partitions
More partitions allow more consumers to process data simultaneously.

```text
Orders Topic
├── Partition 0
├── Partition 1
├── Partition 2
└── Partition 3
```

### B. Consumer Groups
Multiple consumers can process data in parallel across those partitions.

```text
Consumer1  --->  Partition 0
Consumer2  --->  Partition 1
Consumer3  --->  Partition 2
Consumer4  --->  Partition 3
```

### C. Multiple Brokers
Kafka runs as a distributed cluster where partitions are spread across multiple servers (brokers).

```text
Kafka Cluster
├── Broker 1
├── Broker 2
└── Broker 3
```

**Example (10 million messages/day):**
* **Broker 1** $\rightarrow$ Partitions `0, 1`
* **Broker 2** $\rightarrow$ Partitions `2, 3`
* **Broker 3** $\rightarrow$ Partitions `4, 5`

*Traffic and storage are evenly spread across servers.*

> **Interview Answer:**  
> *"Kafka achieves scalability using partitions, consumer groups, and distributed brokers. Partitions allow parallel processing, consumer groups provide load balancing, and brokers distribute data across multiple servers for horizontal scaling."*

---

## 4. Difference Between Kafka and RabbitMQ

| Feature | Apache Kafka | RabbitMQ |
| :--- | :--- | :--- |
| **Type** | Event Streaming Platform | Message Broker |
| **Data Storage** | Messages persisted on disk | Messages removed after consumption (typically) |
| **Throughput** | Very High | Moderate |
| **Scalability** | Excellent | Good |
| **Message Replay** | Supported | Limited |
| **Consumer Model** | Pull | Push |
| **Ordering** | Within partition | Queue-based |
| **Use Case** | Event streaming, analytics, microservices | Task queues, request-response, job processing |

### Architecture Comparison

**Kafka Architecture:**
```text
Producer  --->  Topic  --->  Consumer
```
*Messages remain in Kafka according to the retention policy, allowing consumers to replay old messages.*

**RabbitMQ Architecture:**
```text
Producer  --->  Exchange  --->  Queue  --->  Consumer
```
*Messages are generally consumed and immediately removed from the queue.*

### When to Use Kafka?
* ✅ Event-driven microservices
* ✅ Log aggregation
* ✅ Analytics pipelines
* ✅ Real-time streaming
* ✅ High-volume applications

**Real-World Adopters:** Uber, Netflix, LinkedIn (created Kafka), Amazon.

### When to Use RabbitMQ?
* ✅ Background jobs
* ✅ Order processing queues
* ✅ Email sending queues
* ✅ Request-response patterns

---

## Quick Interview Cheatsheet

* **What is a Topic?**  
  A Topic is a logical channel where Kafka stores messages.
* **What is a Partition?**  
  A Partition is a subdivision of a topic that enables parallelism and scalability.
* **What is an Offset?**  
  An Offset is a unique identifier for a message within a partition.
* **What is a Consumer Group?**  
  A Consumer Group is a set of consumers that collaboratively consume data from a topic.
* **How does Kafka scale?**  
  Through partitions, consumer groups, and distributed brokers.
* **Kafka vs. RabbitMQ?**  
  Kafka is designed for high-throughput event streaming and message replay, while RabbitMQ is optimized for traditional messaging, queueing, and task processing.

  # Apache Kafka: Reliability, Scaling & Monitoring Guide

These are core Apache Kafka concepts that frequently come up in technical interviews.

---

## 1. What is Rebalancing?

**Rebalancing** is the process of redistributing partitions among consumers in a consumer group.

**It happens when:**
* A new consumer joins the group.
* A consumer leaves the group.
* A consumer crashes.
* The number of partitions changes.

### Example

* **Topic:** `Orders`
* **Partitions:** `P0`, `P1`, `P2`, `P3`

**Initially:**

| Consumer | Assigned Partitions |
| :--- | :--- |
| `C1` | `P0`, `P1` |
| `C2` | `P2`, `P3` |

**If `C3` joins (After Rebalancing):**

| Consumer | Assigned Partitions |
| :--- | :--- |
| `C1` | `P0` |
| `C2` | `P1` |
| `C3` | `P2`, `P3` |

### Drawbacks
During a "stop-the-world" rebalance:
* Consumers temporarily stop processing messages.
* Throughput may decrease for a short time.

> **Interview Answer:**
> *"Rebalancing is Kafka's mechanism for redistributing topic partitions among consumers in the same consumer group whenever group membership changes, ensuring load is shared evenly."*

---

## 2. What is Replication Factor?

The **Replication Factor (RF)** determines how many copies of a partition Kafka maintains across different brokers.

### Example

* **Topic:** `payments`
* **Partitions:** `P0`
* **Replication Factor:** `3`

```
Broker 1  --->  Leader (P0)
Broker 2  --->  Replica (P0)
Broker 3  --->  Replica (P0)
```
*Kafka stores 3 total copies of the partition across the cluster.*

**Why is it needed?**
* High availability
* Fault tolerance
* Prevents data loss

### Replication Factor Values

| RF Value | Redundancy | Notes |
| :---: | :--- | :--- |
| `1` | No backup | Data is lost if the single broker fails |
| `2` | One backup | Tolerates 1 broker failure |
| `3` | Two backups | **Most common in production** (tolerates 2 broker failures) |

> **Interview Answer:**
> *"Replication Factor is the number of copies of a partition maintained across Kafka brokers for fault tolerance and high availability."*

---

## 3. What Happens When a Broker Fails?

Suppose we have a topic `Orders` with `RF = 3`:

```
Broker 1  --->  Leader
Broker 2  --->  Follower (ISR)
Broker 3  --->  Follower (ISR)
```

**If `Broker 1` fails:**
1. Kafka detects the failure (via ZooKeeper or KRaft controller).
2. One of the **In-Sync Replicas (ISR)** is elected as the new leader.
3. Producers and consumers automatically update their metadata and communicate with the new leader.
4. Message processing continues seamlessly.

### Failover Example

**Before Failure:**
```
Broker 1  --->  Leader
Broker 2  --->  Replica
Broker 3  --->  Replica
```

**After Failure:**
```
Broker 1  --->  [ DOWN ]
Broker 2  --->  New Leader
Broker 3  --->  Replica
```

> **Note on `RF = 1`:** If no replica exists (`Broker 1 -> Leader`), a broker failure renders the partition completely unavailable until that specific broker recovers.

> **Interview Answer:**
> *"When a broker fails, Kafka elects a new leader from the in-sync replicas (ISR). Producers and consumers switch to the new leader automatically, allowing the system to continue operating without data loss when sufficient replicas exist."*

---

## 4. What is Consumer Lag?

**Consumer Lag** is the difference between the latest message produced to a partition and the last message committed by a consumer:

$$\text{Consumer Lag} = \text{Latest Offset (Log-End-Offset)} - \text{Consumer Offset}$$

### Example

* **Partition latest offset:** `1000`
* **Consumer has processed up to:** `950`
* **Calculation:** $\text{Lag} = 1000 - 950 = 50$

*The consumer is 50 messages behind real-time.*

**Why does lag occur?**
* Slow consumer processing logic
* Sudden traffic spikes
* Network bottlenecks or issues
* Consumer crashes/restarts
* Insufficient number of consumers in the group

### Monitoring Lag

You can check consumer lag using the Kafka CLI:

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --group order-group \
  --describe
```

**Example Output:**

```text
TOPIC      PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
orders     0          950             1000            50
```

**Why is Lag important?**
* Acts as a primary metric for consumer health.
* High or growing lag indicates consumers cannot keep up with incoming data.
* Leads to delayed event processing in downstream services.

> **Interview Answer:**
> *"Consumer Lag is the number of messages a consumer group is behind the latest available records in a Kafka partition. It is calculated as the difference between the latest offset and the consumer's committed offset."*

---

## Quick Revision Table

| Concept | Meaning |
| :--- | :--- |
| **Rebalancing** | Redistribution of partitions among consumers when group membership changes |
| **Replication Factor** | Number of copies of a partition stored across brokers |
| **Broker Failure** | Kafka elects a new leader from ISR replicas automatically |
| **Consumer Lag** | Difference between the latest offset and the consumer's committed offset |

---

## Interview Prep Checklist (~2 Years Experience)

For a mid-level Kafka interview, ensure you are also comfortable with these topics:

* [x] Topic, Partition, and Offset
* [x] Consumer Groups & Rebalancing
* [x] Kafka vs. RabbitMQ
* [ ] **ISR (In-Sync Replicas)** & **Leader vs. Follower** mechanics
* [ ] **Delivery Semantics:** At-most-once, At-least-once, and Exactly-once delivery
* [ ] **Retention Policy** (Time-based, size-based, and log compaction)
* [ ] **Kafka Producer Acks:** `acks=0`, `acks=1`, and `acks=all`
* [ ] **Idempotent Producer** (`enable.idempotence=true`)
* [ ] **Dead Letter Queue (DLQ)** error-handling patterns
* [ ] **Kafka Transactions** and **Ordering Guarantees**


# https://www.youtube.com/@ashokit

* worked on - java8 
* java 11, 17,21 


# Kafka Consumer Downtime & Message Durability

In Apache Kafka, if a consumer is down or offline while a producer continues sending messages, **the messages are not lost immediately** (assuming the broker is running and the topic is configured properly).

---

## What Happens Step-by-Step

1. **Producer $\rightarrow$ Broker**
   * The producer publishes messages to a Kafka topic.
   * The broker persists those messages to disk inside the topic partitions.
2. **Consumer is OFF**
   * No consumer is actively reading the messages.
   * Messages remain safely stored in the Kafka broker according to the topic's retention settings.
3. **Consumer Comes Back ONLINE**
   * The consumer resumes reading from its **last committed offset**.
   * It catches up by processing all the messages that arrived while it was offline.

### Timeline Example

* **Topic:** `orders`
* **Consumer Group:** `payment-service`

| Time | Event | Offset State |
| :--- | :--- | :--- |
| **10:00 AM** | Consumer processes messages normally. | Last committed offset: `100` |
| **10:05 AM** | Consumer crashes / goes offline. | Consumer offset stays at `100` |
| **10:06 AM – 10:30 AM** | Producer sends 500 new messages. | Broker stores offsets `101`–`600` |
| **10:31 AM** | Consumer restarts and comes back online. | Resumes from offset `101` and processes up to `600` |

---

## When Can Messages Be Lost?

Even though Kafka persists messages, data can still become unavailable or lost under specific conditions:

1. **Retention Period Expires**
   Kafka deletes old log segments once they exceed the configured retention time or size. If a consumer remains down longer than the retention window, those unread messages are purged.
   ```properties
   # Keeps messages for 24 hours (in milliseconds)
   retention.ms=86400000


# Application of kafka:
*   ola driver location upldate
*  zomato live food tracking 
* notification system to huge user


## zookeeper helps to manage state of brokers
## broker is kafkas server. broker are  multiple, so distributed servers 
## brokers have multiple topics inside it
## inside topic there are mutliple partitions 
## offset are inside partitions, offset are like index


# event streaming platformscannot guarantee message delivery or track which consumers have received the messages.
# than message queues, where the component that sends the message often knows the destination it is sending to.