# NanoDAG — Zero-Dependency Node.js DAG Workflow Scheduler

A lightweight Directed Acyclic Graph (DAG) task orchestrator in pure Node.js featuring Kahn's topological sorting, cycle detection, concurrent stage execution, and upstream output injection.

## Architecture & Modules
- **Workflow Orchestrator (`dag.js`)**: Dependency graph builder, Kahn's in-degree topological sorter, cycle guard, and wave-based `Promise.all` parallel runner.
- **Automated Regression Suite (`dag.test.js`)**: `node:test` verification covering multi-parent output propagation and circular dependency rejection.
