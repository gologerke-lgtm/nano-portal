# NanoKV — Zero-Dependency Node.js Dynamo-Style Quorum Key-Value Store

A distributed Dynamo-style replicated key-value store in pure Node.js featuring configurable strict quorums ($R + W > N$), causal vector clocks, minority-outage tolerance, and active read repair.

## Architecture & Modules
- **Quorum Coordinator & Replicas (`kv.js`)**: `QuorumKVCluster` and `StorageReplica` with vector clock causality comparison, quorum read/write coordination, and automatic stale-replica healing (`repairedReplicas`).
- **Automated Regression Suite (`kv.test.js`)**: `node:test` verification asserting strict quorum invariants, writes during a node partition, and read-repair convergence upon node recovery.
