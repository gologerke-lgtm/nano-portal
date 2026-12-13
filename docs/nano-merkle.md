# NanoMerkle — Zero-Dependency Node.js Merkle Tree & Inclusion Proof Engine

A cryptographic SHA-256 Merkle Tree in pure Node.js featuring balanced binary hash layers, odd-leaf duplication, $O(\log N)$ inclusion proof generation, and stateless root verification.

## Architecture & Modules
- **Merkle Tree & Proof Verifier (`merkle.js`)**: `MerkleTree` bottom-up SHA-256 tree builder, sibling path extractor `getProof()`, and static `MerkleTree.verify()` validator.
- **Automated Regression Suite (`merkle.test.js`)**: `node:test` verification asserting valid inclusion proofs across odd-sized leaf sets and tamper rejection.
