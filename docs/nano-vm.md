# NanoVM — Zero-Dependency Node.js Stack Bytecode Virtual Machine

A stack-based bytecode Virtual Machine and two-pass symbolic assembler in pure Node.js featuring arithmetic/comparison opcodes, memory slots, conditional jumps, subroutine call frames, and infinite-loop step guards.

## Architecture & Modules
- **Assembler & VM Runtime (`vm.js`)**: Two-pass label resolver `assemble()` and `NanoVM` execution loop supporting `PUSH`, `POP`, `ADD`, `SUB`, `MUL`, `EQ`, `LT`, `LOAD`, `STORE`, `JMP`, `JZ`, `CALL`, `RET`, and `HALT`.
- **Automated Regression Suite (`vm.test.js`)**: `node:test` verification covering subroutine return frames, stack underflow protection, and runaway step limits.
