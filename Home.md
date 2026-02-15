# Welcome to the FasterBASIC Wiki!

FasterBASIC is a modern, compiled BASIC dialect that generates native machine code for AMD64, ARM64, and RISC-V architectures. It combines the ease of traditional BASIC with advanced features like classes, exception handling, SIMD acceleration, and **Just-In-Time compilation**.

## Quick Links

### 📖 Documentation

- **[Overview](Overview)** - Compiler architecture and language introduction
- **[Language Summary](Language-Summary)** - Complete language reference
- **[Quick Reference](Quick-Reference)** - Syntax cheat sheet
- **[BNF Grammar](BNF-Grammar)** - Formal grammar specification

### ⚡ Execution Modes

- **[JIT Compilation](JIT-Compilation)** - In-memory native compilation and execution (ARM64)

### 🎓 Tutorials & Features

- **[Classes and Objects](Classes-and-Objects)** - Object-oriented programming guide
- **[Lists and Pattern Matching](Lists-and-Pattern-Matching)** - Dynamic collections and type dispatch
- **[Workers](Workers)** - Safe concurrency with isolated background threads
- **[MATCH RECEIVE](MATCH-RECEIVE)** - Typed message dispatch for worker communication
- **[NEON SIMD Support](NEON-SIMD-Support)** - Automatic vectorization for performance

## Getting Started

### Installation

```
git clone https://github.com/albanread/FasterBASIC.git
cd FasterBASIC
```

#### AOT Compiler (C++ frontend + QBE backend)

```
./qbe_basic_integrated/build_qbe_basic.sh
```

#### Zig Compiler with JIT (Zig frontend + QBE backend + JIT engine)

```
cd zig_compiler
zig build
```

### Your First Program

```
PRINT "Hello, World!"
END
```

#### Compile and run (AOT)

```
./fbc_qbe hello.bas -o hello
./hello
```

#### JIT execute (instant, no output files)

```
./fbc --jit hello.bas
```

Or with argument passthrough:

```
./fbc --run hello.bas arg1 arg2
```

## Key Features

- **Native Compilation** - Compiles to machine code via QBE backend (AOT and JIT)
- **JIT Execution** - Instant in-memory compilation and execution on ARM64 — no assembler, no linker, no disk I/O
- **Annotated Disassembly** - Capstone-powered ARM64 disassembly with codegen comments, block names, and symbol annotations (`--jit-verbose`)
- **Object-Oriented** - Classes, inheritance, polymorphism with virtual dispatch
- **Modern Type System** - Lists, HashMaps, user-defined types
- **Exception Handling** - TRY/CATCH/FINALLY blocks
- **SIMD Acceleration** - Automatic NEON vectorization on ARM64
- **Workers** - Isolated background threads with `SPAWN`/`AWAIT`, `MARSHALL`/`UNMARSHALL`, and bidirectional messaging
- **MATCH RECEIVE** - Typed message dispatch for worker communication — automatic unmarshalling, zero-copy bounce optimization
- **Event-Driven** - Timer events and event loop support
- **Graphics & Multimedia** - Built-in sprites, graphics, audio (via Superterminal integration, planned)
- **Plugin System** - Extensible with C/C++ plugins
- **Cross-Platform** - AMD64, ARM64, RISC-V support
- **Batch Testing** - `--batch-jit` harness for recursive test execution with timeout and metrics

## Two Compiler Frontends

FasterBASIC has two compiler frontends:

| Frontend | Language | Binary | JIT | AOT | Notes |
|:---------|:---------|:-------|:---:|:---:|:------|
| **C++ Frontend** | C++17 | `fbc_qbe` | ❌ | ✅ | Original frontend, full language support |
| **Zig Frontend** | Zig 0.15 | `fbc` | ✅ | ✅ | Newer frontend with integrated JIT engine |

Both frontends share the same QBE backend for code generation. The Zig frontend adds the JIT pipeline: QBE → JitInst[] → ARM64 encoder → in-memory linker → execute.

## Project Links

- **GitHub Repository**: [albanread/FasterBASIC](https://github.com/albanread/FasterBASIC)
- **Test Suite**: `tests/` directory (AOT tests) and `zig_compiler/tests/` (JIT tests)
- **Design Documents**: `design/` directory
- **Status Tracker**: `docs/jit_status_tracker.md`

## Contributing

Contributions are welcome! Please see the GitHub repository for contribution guidelines.

_Last updated: 2025_