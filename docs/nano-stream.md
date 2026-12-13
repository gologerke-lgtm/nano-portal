# NanoStream — Zero-Dependency Node.js Partitioned Event Broker & Consumer Group Engine

A lightweight Kafka/Redis-Streams-inspired partitioned append-only event log, consumer group offset manager, and live browser lag inspector built with pure Node.js built-ins.

## Architecture & Modules
- **Partitioned Event Broker (`broker.js`)**: FNV-1a deterministic key-to-partition hashing, append-only per-partition JSONL logs, atomic consumer group offset commits, and lag tracking.
- **HTTP Streaming Server & Inspector (`server.js`)**: REST API (`/publish`, `/consume`, `/commit`, `/lag`) and dark-mode browser dashboard on `127.0.0.1:9090`.
- **Automated Regression Suite (`stream.test.js`)**: `node:test` verification covering partition key affinity and consumer group offset recovery.
