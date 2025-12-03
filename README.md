# DRDO Event Messaging Lab

This repository is a small, self-contained lab that demonstrates the kind of
distributed event processing system I worked on during one of my Summer Internship.

It shows how to:

- Ingest events into Apache Kafka with **partitions** and **consumer groups**
- Use **ActiveMQ** for real-time **Pub/Sub** between services
- Implement **retry queues**, **dead-letter handling**, and **log-based observability**
- Design for **at-least-once delivery** and **fault tolerance**

## Tech stack

- Python 3.x
- Apache Kafka
- Apache ActiveMQ (STOMP)
- `kafka-python` for Kafka client
- `stomp.py` for ActiveMQ STOMP client

This is not production-ready code, but mirrors the architecture and concepts I worked with.
