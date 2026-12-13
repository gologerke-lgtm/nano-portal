# NanoBroker — Zero-Dependency Node.js Partitioned Pub/Sub Message Broker

A Kafka-inspired partitioned event streaming broker in pure Node.js featuring deterministic key-hashed partitions, independent consumer-group offset tracking, lag telemetry, and Dead-Letter Queue (DLQ) isolation.

## Architecture & Modules
- **Partitioned Log & Consumer Coordinator (`broker.js`)**: `NanoBroker` append-only partition logs, SHA-256 key partitioning, per-group `poll()`/`commitOffset()` cursors, and `sendToDLQ()` quarantine.
- **Automated Regression Suite (`broker.test.js`)**: `node:test` verification covering deterministic key routing, consumer-group offset isolation, and DLQ lag advancement.
