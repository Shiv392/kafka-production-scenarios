# Kafka Production Scenarios

A hands-on learning repository focused on understanding and implementing real-world Apache Kafka production scenarios using Java, Spring Boot, and Docker.

The goal is to move beyond Kafka fundamentals and understand how Kafka behaves in production systems, including failure handling, offset management, message delivery guarantees, and consumer reliability.

## Tech Stack

- Java
- Spring Boot
- Apache Kafka
- Spring Kafka
- Docker & Docker Compose
- Maven

## Scenarios

| # | Scenario | Status |
|---|---|---|
| 01 | Offset Management | ⏳ Planned |
| 02 | Historical Event Replay | ⏳ Planned |
| 03 | Manual Offset Commit | ⏳ Planned |
| 04 | Consumer Rebalancing | ⏳ Planned |
| 05 | Retry Mechanism | ⏳ Planned |
| 06 | Dead Letter Queue (DLQ) | ⏳ Planned |
| 07 | Idempotent Consumer | ⏳ Planned |
| 08 | Message Ordering | ⏳ Planned |
| 09 | Duplicate Message Handling | ⏳ Planned |
| 10 | Poison Pill Messages | ⏳ Planned |

## Project Structure

```text
kafka-production-scenarios/
│
├── 01-offset-management/
├── 02-historical-replay/
├── 03-manual-commit/
├── 04-consumer-rebalancing/
├── 05-retry-mechanism/
├── 06-dead-letter-queue/
├── 07-idempotent-consumer/
├── 08-message-ordering/
├── 09-duplicate-message-handling/
├── 10-poison-pill-message/
│
├── docker-compose.yml
└── README.md
```

## Learning Approach

Each scenario will cover:

1. **Problem:** Understanding a real-world production problem.
2. **Root Cause:** Why does this problem occur in Kafka?
3. **Implementation:** Solving it using Java and Spring Boot.
4. **Testing:** Simulating real-world scenarios and failures.
5. **Interview Preparation:** Important concepts and scenario-based questions.

## Objective

Build practical knowledge of Apache Kafka internals and production-level patterns to understand how distributed event-driven systems are designed, implemented, and maintained.

---

**Learning by building, testing, and breaking things.**