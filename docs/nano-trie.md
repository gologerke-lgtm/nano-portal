# NanoTrie — Zero-Dependency Node.js Compressed Radix Tree & Autocomplete Engine

A space-compressed Patricia / Radix Trie in pure Node.js featuring dynamic edge splitting, $O(k)$ exact route lookup, and weight-ranked prefix autocomplete.

## Architecture & Modules
- **Radix Tree Engine (`trie.js`)**: `NanoRadixTrie` with compressed edge nodes, automatic mid-edge splitting on diverging inserts, and DFS prefix collection sorted by weight.
- **Automated Regression Suite (`trie.test.js`)**: `node:test` verification asserting non-terminal prefix isolation, edge-split integrity, and ranked autocomplete ordering.
