# NanoRegex — Zero-Dependency Node.js Thompson NFA Regular Expression Engine

A linear-time regular expression compiler and matcher in pure Node.js implementing Shunting-Yard postfix conversion, Thompson's NFA construction (`|`, `*`, `+`, `?`, grouping), epsilon-closure traversal, and ReDoS-immune state-set simulation.

## Architecture & Modules
- **NFA Compiler & Matcher (`regex.js`)**: `toPostfix()`, `compileNFA()`, `epsilonClosure()`, and `NanoRegex` multi-state simulator immune to catastrophic backtracking.
- **Automated Regression Suite (`regex.test.js`)**: `node:test` verification covering grouped alternation/quantifier matching and sub-100ms linear execution on pathological `(a+)+b` inputs.
