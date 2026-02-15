# FasterBASIC: Compiler Architecture & Language Review

## Executive Summary

FasterBASIC is a modern, high-performance implementation of the BASIC programming language. Unlike traditional BASIC interpreters, FasterBASIC is a full compiler that generates native machine code for AMD64, ARM64, and RISC-V architectures.

The project has two compiler frontends:

1. **C++ AOT Frontend** (`fbc_qbe`) — A mature Ahead-of-Time compiler using a C++17 frontend and the QBE backend to produce standalone executables.
2. **Zig JIT Frontend** (`fbc`) — A newer frontend written in Zig 0.15 that shares the same QBE backend but adds a full **Just-In-Time compilation engine**, compiling BASIC source to native ARM64 machine code in memory and executing it instantly — no external assembler, linker, or temporary files required.

Both frontends support modern language features including **Object-Oriented Programming (Classes)**, **HashMaps**, **Lists with Pattern Matching**, **SIMD Acceleration (via NEON)**, **Exception Handling**, and a modular **Plugin System**.

## Compiler Architecture

### Shared Backend: QBE

Both frontends share the [QBE](https://c9x.me/compile/) (Quick Backend) compiler infrastructure. QBE provides SSA construction, optimisation passes, register allocation, and instruction selection for multiple architectures. FasterBASIC integrates QBE as a library (not a separate process), building it directly into the compiler binary.

### AOT Pipeline (C++ Frontend)

The AOT compiler follows a classic three-stage design, implemented primarily in C++17.

#### 1. The Frontend

Located in `fsh/FasterBASICT/src`, the frontend is responsible for parsing the BASIC source code.
- **Lexer & Parser**: A custom recursive descent parser converts BASIC source code into an Abstract Syntax Tree (AST).
- **Semantic Analysis**: Type checking and scope resolution occur here. The type system supports standard primitives (`INTEGER`, `FLOAT`, `DOUBLE`, `STRING`) as well as `USER_DEFINED` types and `UNICODE` support.
- **Command Registry**: The language uses a modular command registry (`command_registry_core.cpp`), allowing for easy addition of new keywords and statements without destabilising the core parser.

#### 2. The Middle-End (CodeGen V2)

This is the heart of the recent improvements. The compiler transforms the AST into a Control Flow Graph (CFG).
- **CFG Construction**: A dedicated suite of builders (`cfg/cfg_builder_*.cpp`) handles specific constructs:
  - `cfg_builder_loops.cpp`: Handles `FOR`/`NEXT`, `DO`/`LOOP`.
  - `cfg_builder_conditional.cpp`: Handles `IF`/`THEN`/`ELSE`, `SELECT CASE`.
  - `cfg_builder_exception.cpp`: Structured error handling (TRY/CATCH/FINALLY).

- **Analysis**: The CFG representation allows the compiler to understand the flow of execution, optimising jump targets and block structure before generating IR.

#### 3. The Backend (QBE → Native Code)

- **Translation**: The `codegen_v2` module translates the internal CFG into QBE's Intermediate Language (IL).
- **QBE Core**: The integrated QBE source (`qbe_source/`) compiles this IL into assembly for the target architecture.
- **System Assembler & Linker**: The generated assembly is passed to the system `as` and `ld` to produce a native executable.
- **Target Architectures**: AMD64, ARM64, and RISC-V (RV64).

```
  BASIC Source
    → C++ Frontend (Lexer → Parser → AST → Semantic Analysis)
    → CodeGen V2 (AST → CFG → QBE IL)
    → QBE Backend (IL → Assembly)
    → System Assembler (Assembly → Object File)
    → System Linker (Object File + Runtime Libraries → Executable)
    → Standalone Native Binary
```

### JIT Pipeline (Zig Frontend)

The Zig frontend (`fbc`) adds a complete **Just-In-Time compilation engine** that compiles and executes BASIC programs in-process without touching the filesystem. The JIT shares the same QBE optimisation backend but replaces the system assembler and linker with custom Zig modules.

#### 1. The Frontend (Zig)

Located in `zig_compiler/src/`, the Zig frontend mirrors the C++ frontend's functionality:
- **Lexer** (`lexer.zig`): Tokenisation of BASIC source.
- **Parser** (`parser.zig`): Recursive descent parser producing an AST.
- **Semantic Analysis** (`semantic.zig`): Type checking, scope resolution.
- **CFG Builder** (`cfg.zig`): Control flow graph construction.
- **Code Generator** (`codegen.zig`): CFG → QBE IL text.

#### 2. QBE Backend with JIT Collector (C + Zig bridge)

Instead of emitting text assembly (which would require an external assembler), the QBE backend calls into `jit_collect.c` to emit a flat array of **`JitInst`** records — a structured intermediate representation with 90+ instruction kinds that captures every instruction, label, data directive, external call, and codegen comment.

Key design: The `JitInst` struct is an `extern struct` with identical memory layout in C and Zig. The pointer passes through the C→Zig boundary with zero marshalling — no FFI overhead, no serialisation.

#### 3. ARM64 Encoder (`arm64_encoder.zig`)

A standalone, dependency-free Zig module (~6,300 lines) with **300+ pure `emit*` functions**. Each function takes register/immediate operands and returns a `u32` machine word. No internal buffer, no side effects — the caller manages the code buffer.

Verification: 309 Zig unit tests + 828 clang/otool round-trip cases ensure exact parity with the system toolchain.

#### 4. JIT Encoder (`jit_encode.zig`)

Walks the `JitInst[]` array and dispatches each instruction kind to the ARM64 encoder. Implements **two-pass branch resolution**: forward branches emit placeholders, which are patched after all labels are known. Produces a `JitModule` with code bytes, data bytes, fixup lists, symbol tables, and a comment map for annotated disassembly.

#### 5. JIT Memory (`jit_memory.zig`)

Handles platform-specific executable memory allocation with W^X (Write XOR Execute) compliance:
- **macOS**: `mmap` with `MAP_JIT`, `pthread_jit_write_protect_np()` for per-thread W^X toggling, `sys_icache_invalidate()`. Data section in separate non-MAP_JIT mmap (always writable).
- **Linux**: `mprotect` to switch between RW and RX. Manual DC CVAU + IC IVAU + DSB + ISB icache flush.

#### 6. JIT Linker (`jit_linker.zig`)

Performs in-memory linking — the equivalent of `ld` but entirely in-process:
- Copies code and data into allocated regions.
- Builds a **trampoline island** (16-byte stubs: `LDR X16,[PC,#8]; BR X16; .quad addr`) for external function calls that exceed the ±128 MB BL range.
- Patches ADRP+ADD data relocations with real addresses.
- Resolves symbols via: jump table (200+ runtime functions) → `dlsym()` fallback → unresolved (logged).

#### 7. Runtime Integration

The JIT calls **real FasterBASIC runtime functions** in-process. All runtime libraries (20 Zig modules + C sources) are compiled into the `fbc` binary. `jit_stubs.zig` declares 200+ `extern fn` and builds a jump table mapping QBE call names to real addresses. **459 runtime symbols** are exported and available to JIT code.

Additional components:
- **Native C hashmap** (`hashmap_runtime.c`): In-process equivalent of the AOT-only QBE IL hashmap.
- **Runtime shims** (`runtime_shims.c`): Wrappers for `static inline` and legacy-named functions.

#### 8. Execution and Diagnostics

`JitSession` casts the code base to a function pointer and calls it. The `--jit-verbose` flag enables **annotated Capstone disassembly** of the live code buffer, interleaving codegen comments (function prologues, block names, branch targets, fusion notes) with real ARM64 instructions at their actual runtime addresses.

```
  BASIC Source
    → Zig Frontend (Lexer → Parser → AST → Semantic → CFG → QBE IL)
    → QBE Backend + JIT Collector (IL → JitInst[] array)
    → JIT Encoder (JitInst[] → ARM64 machine code + JitModule)
    → JIT Memory (mmap with MAP_JIT / mprotect)
    → JIT Linker (copy code/data, trampolines, ADRP+ADD relocs, BL patching)
    → W^X Toggle + ICache Flush
    → Execute (cast to fn ptr → call → return exit code)
```

## Runtime Environment

FasterBASIC relies on a hybrid runtime system:

### C Runtime (`runtime_c/`)
Handles low-level operations for speed:
- String pooling and UTF-32 manipulation.
- Array descriptor management.
- Memory management (SAMM — Scope-Aware Memory Manager).

### C++ Runtime (`runtime/`)
Handles higher-level abstractions:
- Event queues and timer management.
- File/Terminal I/O managers.

### Zig Runtime Libraries (`zig_compiler/runtime/`)
Additional runtime components built for the Zig frontend:
- `hashmap_runtime.c` — Native hashmap for JIT (open-addressing, FNV-1a).
- `runtime_shims.c` — Thin C wrappers for inline/legacy functions.
- `basic_runtime.c`, `worker_runtime.c` — Core runtime and worker thread support.

### Lua Integration
The presence of `*_lua_bindings.cpp` indicates the ability to embed Lua or interface with Lua scripts for plugin systems or dynamic evaluation.

## Build System

### AOT Build (C++ Frontend)

The build process is streamlined via `build_qbe_basic.sh`:
- Performs a parallel build of the FasterBASIC compiler sources.
- Automatically configures and builds the QBE backend based on the host architecture (`uname -m`).
- Links the compiler frontend, the optimisation passes, and the QBE backend into a single standalone executable `fbc_qbe`.

### Zig Build (JIT Frontend)

The Zig frontend uses `build.zig`:
- Builds the Zig compiler frontend and all JIT modules.
- Compiles QBE C sources (including `jit_collect.c`) into the same binary.
- Compiles and links all runtime libraries as static `.a` files.
- Compiles Capstone disassembly engine (ARM64 support) for `--jit-verbose`.
- Sets `exe.rdynamic = true` to export runtime symbols for JIT resolution.
- Produces a single `fbc` binary with embedded QBE backend, JIT engine, and complete runtime.

```
cd zig_compiler
zig build
```

## Module Summary

### AOT Compiler Modules

| Module | Location | Purpose |
|:-------|:---------|:--------|
| Lexer | `fsh/FasterBASICT/src/fasterbasic_lexer.cpp` | Tokenisation |
| Parser | `fsh/FasterBASICT/src/fasterbasic_parser.cpp` | Syntax analysis |
| AST | `fsh/FasterBASICT/src/fasterbasic_ast.h` | Abstract representation |
| CFG Builder | `fsh/FasterBASICT/src/cfg/cfg_builder_*.cpp` | Control flow |
| CodeGen V2 | `fsh/FasterBASICT/src/codegen_v2/` | Code generation |
| QBE Backend | `qbe_source/` | Native code generation |

### JIT Compiler Modules

| Module | File | Tests | Purpose |
|:-------|:-----|------:|:--------|
| ARM64 Encoder | `zig_compiler/src/arm64_encoder.zig` | 309 (+828) | Pure-function instruction encoding |
| JIT Encoder | `zig_compiler/src/jit_encode.zig` | 27 | JitInst dispatch, branch fixups, JitModule |
| JIT Memory | `zig_compiler/src/jit_memory.zig` | 19 | W^X allocation, trampolines, icache |
| JIT Linker | `zig_compiler/src/jit_linker.zig` | 20 | Data relocs, trampoline island, symbol resolution |
| JIT Runtime | `zig_compiler/src/jit_runtime.zig` | 13 | JitSession, execution harness, signal handling |
| JIT Stubs | `zig_compiler/src/jit_stubs.zig` | 7 | 200+ extern fn, jump table |
| JIT Capstone | `zig_compiler/src/jit_capstone.zig` | 17 | Annotated disassembly |
| QBE Integration | `zig_compiler/src/qbe.zig` | 12 | `compileILJit()` public API |
| JIT Collector | `zig_compiler/qbe/jit_collect.c` | — | QBE → JitInst[] |
| JitInst IR | `zig_compiler/qbe/jit_collect.h` | — | 90+ instruction kind definitions |
| **Total JIT tests** | | **~1,512** | |

### Runtime Modules

| Module | Location | Purpose |
|:-------|:---------|:--------|
| C Runtime | `runtime_c/` | String pool, arrays, memory management |
| C++ Runtime | `runtime/` | Events, I/O, timers |
| Native Hashmap | `zig_compiler/runtime/hashmap_runtime.c` | In-process hashmap for JIT |
| Runtime Shims | `zig_compiler/runtime/runtime_shims.c` | Wrappers for inline/legacy functions |

## Assessment

FasterBASIC represents a thorough modernisation of the BASIC language. It retains the ease of use associated with BASIC but adopts the tooling and architectural rigour of modern systems programming languages.

Key technical achievements:
- **CFG-based middle-end** separates it from simple transpilers, enabling true compiler optimisations.
- **Full JIT pipeline** with custom ARM64 encoder, in-memory linker, and W^X compliance provides instant execution without external tools.
- **Annotated disassembly** with codegen comments preserved through the entire pipeline provides unique debugging and educational value.
- **1,512+ automated tests** across the JIT subsystem ensure correctness and regression protection.
- **Real runtime integration** (not stubs) means JIT-executed programs have access to the full FasterBASIC runtime: strings, arrays, hashmaps, I/O, events, and memory management.

## Further Reading

- **[JIT Compilation](JIT-Compilation)** — Detailed JIT architecture, usage, and annotated disassembly guide
- **[Language Summary](Language-Summary)** — Complete language reference
- **[Classes and Objects](Classes-and-Objects)** — Object-oriented programming guide
- **[Lists and Pattern Matching](Lists-and-Pattern-Matching)** — Dynamic collections and type dispatch
- **[NEON SIMD Support](NEON-SIMD-Support)** — Automatic vectorisation for ARM64
- **[Quick Reference](Quick-Reference)** — Syntax cheat sheet
- **[BNF Grammar](BNF-Grammar)** — Formal grammar specification