# NanoCRDT — Zero-Dependency Node.js Conflict-Free Replicated Data Types

A state-based CRDT library in pure Node.js implementing Grow-Only Counters (`GCounter`), Positive-Negative Counters (`PNCounter`), and Add-Wins Observed-Remove Sets (`ORSet`) for coordination-free distributed state convergence.

## Architecture & Modules
- **State-Based CRDTs (`crdt.js`)**: `GCounter`, `PNCounter`, and unique-tag `ORSet` with commutative, associative, and idempotent `merge()` operators.
- **Automated Regression Suite (`crdt.test.js`)**: `node:test` verification asserting algebraic merge laws and concurrent add-wins convergence across partitioned replicas.
