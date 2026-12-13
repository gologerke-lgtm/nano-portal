# NanoBitcask — Zero-Dependency Node.js Bitcask Log-Structured KV Engine

A binary-framed Bitcask key-value storage engine in pure Node.js featuring sequential append-only writes, an in-memory `KeyDir` byte-offset index for $O(1)$ positional disk reads, IEEE 802.3 CRC32 frame headers, and atomic compaction.

## Architecture & Modules
- **Bitcask Binary Engine (`bitcask.js`)**: 13-byte binary frame codec (`[crc32][tombstone][keyLen][valLen]`), startup `KeyDir` scanner, positional `fs.readSync` lookup, and dead-space compaction.
- **Automated Regression Suite (`bitcask.test.js`)**: `node:test` verification asserting dead-byte shrinkage during compaction and cold-start `KeyDir` reconstruction from binary disk frames.
