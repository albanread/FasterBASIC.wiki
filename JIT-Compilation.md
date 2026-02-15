# JIT Compilation

_Compile and run FasterBASIC programs instantly — no external assembler, no linker, no disk I/O._

## Introduction

FasterBASIC includes a full **Just-In-Time (JIT) compilation** engine that compiles BASIC source code directly to native ARM64 machine code in memory and executes it immediately. The JIT bypasses the traditional edit → compile → link → run cycle entirely: your program goes from source text to running native code in a single invocation of `fbc`.

The JIT is built in **Zig** as part of the `fbc` compiler binary. It reuses the same QBE optimisation backend as the AOT (Ahead-of-Time) compiler but replaces the system assembler and linker with a custom in-memory encoder, linker, and execution engine. The result is sub-millisecond compile times for typical programs and zero temporary files on disk.

## Quick Start

### Run a program with JIT

```
fbc --jit hello.bas
```

Or use `--run` to pass arguments through to your program:

```
fbc --run hello.bas arg1 arg2
```

### See what the JIT is doing

```
fbc --jit-verbose hello.bas
```

This prints a full diagnostic report: pipeline phases, generated ARM64 disassembly with annotations, memory layout, trampoline stubs, and symbol resolution details.

### Measure performance

```
fbc --jit hello.bas --metrics
```

Prints phase timings (lex, parse, semantic, codegen, JIT compile, JIT link, JIT execute) and SAMM memory manager statistics.

### Batch-test an entire folder

```
fbc --batch-jit tests/
fbc --batch-jit tests/ --fail-fast --timeout 10
```

Recursively finds all `.bas` files and JIT-executes each one, reporting pass/fail results with timing.

## Architecture Overview

The JIT pipeline has seven stages. Every stage runs in-process — nothing touches the filesystem.

```
  ┌─────────────────┐
  │  BASIC Source    │
  └────────┬────────┘
           │
  ┌────────▼────────┐
  │  Zig Frontend   │  Lexer → Parser → AST → Semantic Analysis
  └────────┬────────┘
           │
  ┌────────▼────────┐
  │  QBE IL Text    │  Intermediate Language (platform-independent)
  └────────┬────────┘
           │
  ┌────────▼────────┐
  │  QBE Backend    │  SSA optimisation → Register allocation → Instruction selection
  │  (C code)       │  Output: JitInst[] array (not text assembly)
  └────────┬────────┘
           │
  ┌────────▼────────┐
  │  JIT Encoder    │  JitInst[] → ARM64 machine code (u32 words)
  │  (Zig)          │  Two-pass branch resolution, fixup recording
  └────────┬────────┘
           │
  ┌────────▼────────────────────────────┐
  │  JIT Linker                         │
  │  • mmap executable memory (MAP_JIT) │
  │  • Copy code + data into regions    │
  │  • Build trampoline island          │
  │  • Patch ADRP+ADD data relocations  │
  │  • Patch BL → trampoline stubs      │
  │  • W^X toggle + icache flush        │
  └────────┬────────────────────────────┘
           │
  ┌────────▼────────┐
  │  Execute        │  Cast code base to fn ptr → call → return exit code
  └─────────────────┘
```

## Pipeline Stages in Detail

### 1. Frontend (Zig)

The same Zig frontend used by the AOT compiler: `lexer.zig` → `parser.zig` → `ast.zig` → `semantic.zig` → `cfg.zig` → `codegen.zig`. The output is QBE Intermediate Language text.

### 2. QBE Backend (C)

The QBE backend (`qbe_compile_il_jit()`) parses the IL, runs SSA construction, optimisation passes, register allocation, and ARM64 instruction selection. Instead of emitting text assembly (which would need an external assembler), it calls into `jit_collect.c` to emit a flat array of **`JitInst`** records — a structured intermediate representation that captures every instruction, label, data directive, and external call in a form the Zig encoder can consume directly.

The `JitInst` IR defines **90+ instruction kinds** organised into groups:

| Group | Examples | Enum Range |
|:------|:---------|:-----------|
| Arithmetic | `JIT_ADD_RRR`, `JIT_SUB_RRI`, `JIT_MUL_RRR` | 16–31 |
| Fused Multiply | `JIT_MADD_RRRR`, `JIT_MSUB_RRRR` | 32–47 |
| Logical/Shift | `JIT_AND_RRR`, `JIT_LSL_RRR`, `JIT_ASR_RRR` | 48–95 |
| Move/Immediate | `JIT_MOV_RR`, `JIT_MOVZ`, `JIT_MOVK` | 96–111 |
| Compare/Cond | `JIT_CMP_RR`, `JIT_CSEL`, `JIT_CSET` | 112–143 |
| FP Arithmetic | `JIT_FADD_RRR`, `JIT_FMUL_RRR`, `JIT_FCVTZS` | 144–159 |
| Load/Store | `JIT_LDR_RI`, `JIT_STR_RR`, `JIT_LDP`, `JIT_STP_PRE` | 160–223 |
| Branch | `JIT_B`, `JIT_BL`, `JIT_B_COND`, `JIT_CBZ`, `JIT_RET` | 224–239 |
| PC-Relative | `JIT_ADRP`, `JIT_ADR`, `JIT_LOAD_ADDR` | 240–255 |
| NEON | `JIT_NEON_ADD`, `JIT_NEON_LDR_Q`, `JIT_NEON_FMA` | 272–319 |
| Data | `JIT_DATA_START`, `JIT_DATA_QUAD`, `JIT_DATA_ASCII` | 320–351 |
| Pseudo | `JIT_LABEL`, `JIT_FUNC_START`, `JIT_CALL_EXT`, `JIT_COMMENT` | 352–383 |

Explicit spacing between groups leaves room for future instructions without renumbering.

### 3. JIT Encoder (`jit_encode.zig`)

The encoder walks the `JitInst[]` array and dispatches each instruction kind to the **ARM64 Encoder** (`arm64_encoder.zig`) — a standalone, pure-function Zig module with 300+ `emit*` functions that each return a `u32` machine word.

Key responsibilities:
- **Two-pass branch resolution**: Forward branches emit a placeholder word and record a `BranchFixup`. After all labels are known, `resolveFixups()` patches each branch with the correct offset.
- **Branch classes**: `Imm26` (B/BL, ±128 MB), `Imm19` (B.cond/CBZ/CBNZ, ±1 MB), `Imm14` (TBZ/TBNZ, ±32 KB).
- **Source mapping**: Records `(code_offset → BASIC_line_number)` entries for crash diagnostics.
- **Comment collection**: `JIT_COMMENT` pseudo-instructions are preserved in a `comment_map` and later interleaved with disassembly output.
- **Data stream splitting**: `JIT_DATA_*` directives are routed to a separate data buffer, not the code buffer.

The output is a `JitModule` containing code bytes, data bytes, fixup lists, external call entries, symbol tables, labels, diagnostics, and the comment map.

### 4. JIT Memory (`jit_memory.zig`)

Allocates executable memory for the generated code:

- **macOS (Apple Silicon)**: Uses `mmap` with `MAP_JIT` flag. W^X (Write XOR Execute) protection is toggled per-thread with `pthread_jit_write_protect_np()`. The data section uses a **separate non-MAP_JIT mmap** (always read-write) so that global variables remain writable after code is made executable.
- **Linux (ARM64)**: Uses a `PROT_NONE` reservation with `mprotect` to switch between RW (write code) and RX (execute code).

Memory layout:

```
┌──────────────────────────────────────────────────┐
│              MAP_JIT mmap (macOS)                 │
├──────────────┬───────────────┬────────────────────┤
│    Code      │  Trampolines  │     (unused)       │
│  (128 KB)    │   (4 KB)      │                    │
├──────────────┴───────────────┴────────────────────┤

┌──────────────────────────────────────────────────┐
│          Separate mmap (always RW)                │
├──────────────────────────────────────────────────┤
│    Data (global variables, string literals)       │
│  (64 KB)                                          │
└──────────────────────────────────────────────────┘
```

Instruction cache invalidation is automatic: `sys_icache_invalidate()` on macOS, DC CVAU + IC IVAU + DSB + ISB sequence on Linux.

### 5. JIT Linker (`jit_linker.zig`)

Performs in-memory linking — the equivalent of `ld` but without producing a file:

1. **Copy code & data** into the allocated memory regions.
2. **Build trampoline island**: For each external function call, generate a 16-byte stub: `LDR X16, [PC, #8]; BR X16; .quad <address>`. This bridges the ±128 MB BL range limit for calls to runtime functions at arbitrary addresses.
3. **Patch data relocations**: ADRP+ADD pairs are patched with the real page delta and lo12 offset between the code and data regions.
4. **Patch external calls**: BL instructions are patched to point at the correct trampoline stub.
5. **Resolve data symbol references**: 8-byte pointers in the data section are filled with final symbol addresses.

Symbol resolution order:
1. **Jump table** (fast O(n) scan of 200+ pre-registered runtime function addresses)
2. **`dlsym(RTLD_DEFAULT, name)`** fallback with macOS underscore-prefix retry
3. **Unresolved** (logged as diagnostic)

### 6. Runtime Integration

The JIT calls **real FasterBASIC runtime functions** in-process — no stubs, no dynamic loading, no context-pointer protocol. This is achieved by:

- All 20 Zig runtime libraries are compiled as static `.a` files and linked into the `fbc` binary via `exe.linkLibrary()`.
- Runtime C sources (`basic_runtime.c`, `worker_runtime.c`, `hashmap_runtime.c`, `runtime_shims.c`) are compiled directly into `fbc`.
- `exe.rdynamic = true` exports all symbols in the Mach-O export trie.
- `jit_stubs.zig` declares 200+ `extern fn` and builds a runtime-initialised jump table mapping QBE external-call names (e.g. `"_basic_print_int"`) to real function addresses.

Additional runtime components:
- **Native C hashmap** (`hashmap_runtime.c`): Reimplements the hashmap (originally only in QBE IL for AOT) in 314 lines of C for in-process JIT use.
- **Runtime shims** (`runtime_shims.c`): Thin C wrappers for `static inline` functions and legacy-named functions that the codegen emits under different names.

**459 runtime symbols** are exported from the `fbc` binary and available to JIT code.

### 7. Execution

The linker calls `makeExecutable()` to toggle W^X protection and flush the instruction cache. Then `JitSession.execute()` casts the code base address to a C-calling-convention function pointer and calls it. The exit code is captured and returned.

## Annotated Disassembly

One of the most useful JIT features is **annotated disassembly** — a Capstone-powered disassembly of the live, linked code buffer with rich annotations interleaved.

### Viewing annotated disassembly

```
fbc --jit-verbose hello.bas
```

The output includes a section like:

```
=== Linked ARM64 Disassembly (live code buffer) ===

                                    ; ── function prologue ──
  main:
    0x00012c000000:  fd7bbfa9    stp      x29, x30, [sp, #-0x10]!
    0x00012c000004:  fd030091    mov      x29, sp
                                    ; ── block @start ──
    0x00012c000008:  90000000    adrp     x0, #0x...             ; → hello_str
    0x00012c00000c:  91000000    add      x0, x0, #0x0
    0x00012c000010:  94000000    bl       #0x...                 ; → _basic_print_string_desc
    0x00012c000014:  94000000    bl       #0x...                 ; → _basic_print_newline
                                    ; ── function epilogue ──
    0x00012c000018:  fd7bc1a8    ldp      x29, x30, [sp], #0x10
    0x00012c00001c:  d65f03c0    ret
```

### What gets annotated

The JIT preserves **codegen comments** through the entire pipeline. The QBE collector emits `JIT_COMMENT` pseudo-instructions at key points, and the encoder stores them in a `comment_map` keyed by code offset. During disassembly, comments are interleaved at the correct positions.

| Annotation Type | Example | Source |
|:----------------|:--------|:-------|
| **Function prologue/epilogue** | `; ── function prologue ──` | QBE function boundaries |
| **Block names** | `; ── block @start ──` | QBE basic block labels |
| **Branch targets** | `; → _basic_print_int` | External call resolution |
| **Trampoline targets** | `; → _basic_print_newline` | BL target decoded from instruction word |
| **Label markers** | `.L10:` | Internal branch targets |
| **Function symbols** | `main:` | Function entry points |
| **Source lines** | `; line 5` | BASIC source line mapping |
| **Fusion notes** | `; MOD lowered to SDIV+MSUB` | Instruction selection decisions |

### How it works internally

1. **Collection**: `jit_collect.c` emits `JIT_COMMENT` instructions with a text payload at function boundaries, block entries, and notable codegen decisions.
2. **Encoding**: `jit_encode.zig` stores each comment in `comment_map` as a `(code_offset, text)` pair, keyed to the current code emission offset.
3. **Disassembly**: `jit_capstone.zig`'s `dumpLinkedDisassembly()` walks the live code buffer instruction-by-instruction with Capstone, and before each instruction checks whether any comments are pending at that offset. It also builds reverse lookup maps for labels, function symbols, external calls, and trampoline stubs to annotate branch instructions.

The Capstone disassembly operates on the **live, post-link code buffer** at its real memory address — so all PC-relative addresses shown are the actual runtime addresses.

## Batch Testing

The `--batch-jit` flag provides a test harness for running many programs through the JIT:

```
fbc --batch-jit tests/jit/
```

Features:
- **Recursive directory scanning**: Finds all `.bas` files in subdirectories.
- **Per-file isolation**: Each file gets a fresh JIT session; crashes in one file don't affect others.
- **Timeout control**: `--timeout 10` sets a 10-second per-file limit (default: 30 seconds, 0 = no limit).
- **Fail-fast mode**: `--fail-fast` stops on the first failure.
- **Metrics integration**: `--metrics` prints per-file phase timings.
- **Summary report**: Shows pass/fail counts, timing statistics, and any failures at the end.

Example output:

```
[BATCH] Scanning tests/jit/ ...
[BATCH] Found 12 .bas files

  [PASS]  01_hello.bas           (2.1 ms compile, 0.3 ms exec)
  [PASS]  02_arith.bas           (1.8 ms compile, 0.1 ms exec)
  [PASS]  03_string.bas          (2.4 ms compile, 0.2 ms exec)
  ...
  [PASS]  12_after_error.bas     (1.9 ms compile, 0.1 ms exec)

[BATCH] 12/12 passed, 0 failed
```

## CLI Reference

All JIT-related command-line flags:

| Flag | Description |
|:-----|:------------|
| `-J`, `--jit` | JIT compile and execute in-process (ARM64) |
| `-r`, `--run` | JIT compile and run, passing remaining args to the program |
| `--jit-verbose` | JIT mode with full pipeline, link, layout, and disassembly report |
| `--metrics` | Print phase timings and SAMM memory stats after JIT run |
| `--batch-jit <folder>` | Recursively find `.bas` files and JIT-execute each one |
| `--fail-fast` | Stop `--batch-jit` on first failure |
| `--timeout <secs>` | Per-file timeout for `--batch-jit` (default: 30, 0 = none) |
| `--show-il` | Also print the QBE IL to stderr (works with `--jit`) |

## Diagnostic Reports

When `--jit-verbose` is used, the report includes several sections:

### Pipeline Report

Shows what the QBE collector produced:

```
=== JIT Pipeline Report ===
  Collection:  16 JitInst records (4 data, 12 code)
  Code Gen:    44 bytes / 11 instructions, 1 function, 0 labels
  Data:        8 bytes, 1 data symbol
  Linking:     0 fixups (0 resolved, 0 unresolved)
  Ext Calls:   2 call sites
  Diagnostics: 1 info
```

### Link Report

Shows symbol resolution and trampoline generation:

```
=== Link Report ===
  Data relocations: 1 processed, 1 patched
  Trampolines:      2 generated
  External calls:   2 patched (0 direct BL, 2 via trampoline)
  Symbols:          2 from jump table, 0 from dlsym, 0 unresolved
```

### Memory Layout

Shows the mmap regions and their usage:

```
=== JIT Memory Layout ===
  Base:        0x00012c000000
  Code:        0x00012c000000  (128 KB capacity, 44 bytes used)
  Trampolines: 0x00012c020000  (4 KB capacity, 32 bytes used)
  Data:        0x000140000000  (64 KB capacity, 8 bytes used)
  State:       Executable
```

### Disassembly

Full annotated ARM64 disassembly (see [Annotated Disassembly](#annotated-disassembly) above).

## Platform Support

| Platform | Status | Notes |
|:---------|:-------|:------|
| **macOS ARM64** (Apple Silicon) | ✅ Full support | MAP_JIT, pthread W^X, sys_icache_invalidate |
| **Linux ARM64** | ✅ Full support | mprotect W^X, manual icache flush |
| **macOS x86-64** | ❌ Not supported | ARM64 encoder only |
| **Windows ARM64** | 🔜 Planned | VirtualAlloc-based allocation |

## Technical Deep Dive

### The ARM64 Encoder

The encoder (`arm64_encoder.zig`) is a standalone, dependency-free Zig module — roughly 6,300 lines of pure functions. Each `emit*` function takes register/immediate operands and returns a `u32` machine word. There is no internal buffer and no side effects. The caller manages the code buffer.

The encoder covers the complete ARM64 instruction set that QBE emits:

- **System**: NOP, BRK, DMB, MRS, MSR, HINT, BTI
- **Branch**: B, BL, B.cond, CBZ/CBNZ, TBZ/TBNZ, BR, BLR, RET
- **Integer**: ADD/SUB (register & immediate), MUL, SDIV/UDIV, MADD/MSUB, NEG
- **Logical**: AND/ORR/EOR (register & immediate), BIC, TST, MOV, MVN
- **Shift/Bitfield**: ASR/LSL/LSR, BFI/BFXIL, SXTB/SXTH/SXTW, UXTB/UXTH
- **Conditional**: CSEL/CSINC/CSINV/CSNEG, CSET, CCMP
- **Move Immediate**: MOVZ/MOVK/MOVN, multi-instruction loaders
- **PC-Relative**: ADR, ADRP
- **Load/Store**: LDR/STR (offset, pre/post-index, register-indexed), LDP/STP, signed extends
- **Floating Point**: FADD/FSUB/FMUL/FDIV, FCVT, FCVTZS/ZU, SCVTF/UCVTF, FMOV, FCMP
- **NEON**: Vector ADD/SUB/MUL/DIV, FMA, DUP, ADDV, MIN/MAX, LD1/ST1, LDR/STR Q

The logical immediate encoding algorithm (`encodeLogicalImmediate64`) handles the notoriously complex ARM64 bitmask → `N:immr:imms` conversion.

**Verification**: 309 Zig unit tests + 828 clang/otool round-trip verification cases ensure exact parity with the system toolchain.

### Two-Pass Branch Resolution

ARM64 branch instructions encode a signed offset in the instruction word. Forward branches present a problem: the target label hasn't been seen yet at the point of emission.

**Pass 1 (Emission)**:
- Backward branch (label already seen): encode the offset immediately.
- Forward branch (label not yet seen): emit `NOP` placeholder, record a `BranchFixup { code_offset, target_label_id, branch_class }`.

**Pass 2 (Resolution)**:
`resolveFixups()` iterates all fixups, looks up the target label's code offset, computes the delta, and patches the instruction word in-place.

Branch classes and their ranges:

| Class | Instructions | Encoding Bits | Max Range |
|:------|:-------------|:--------------|:----------|
| `Imm26` | B, BL | bits [25:0] | ±128 MB |
| `Imm19` | B.cond, CBZ, CBNZ | bits [23:5] | ±1 MB |
| `Imm14` | TBZ, TBNZ | bits [18:5] | ±32 KB |

### Trampoline Island

Runtime functions linked into the `fbc` binary may be anywhere in the process's address space — potentially hundreds of megabytes away from JIT code. Since ARM64 BL has a ±128 MB range, direct calls would fail.

The solution is a **trampoline island**: a region of 16-byte stubs placed immediately after the code region (within BL range). Each stub:

```
LDR X16, [PC, #8]    ; load 64-bit target address
BR  X16               ; indirect branch to target
.quad <address>       ; 8-byte absolute address of runtime function
```

The linker patches each external BL to point at its corresponding trampoline stub instead of the actual function. The trampoline then performs a register-indirect branch to the real address.

Capacity: 256 stubs × 16 bytes = 4 KB. Symbols are deduplicated — if two call sites target the same function, they share one trampoline stub.

### W^X (Write XOR Execute) Compliance

Modern operating systems enforce W^X: a memory page cannot be simultaneously writable and executable.

**macOS**: Uses `pthread_jit_write_protect_np(0)` to make MAP_JIT pages writable (per-thread), writes code, then calls `pthread_jit_write_protect_np(1)` to make them executable. The data section is in a **separate non-MAP_JIT mmap** that stays writable at all times — this prevents the W^X toggle from making global variables read-only.

**Linux**: Uses `mprotect()` to switch the code region between `PROT_READ | PROT_WRITE` (during emission) and `PROT_READ | PROT_EXEC` (during execution).

A `ProtectionState` enum (`Writable` / `Executable` / `Freed`) tracks the current state, and all write operations assert the correct state.

### No FFI Between Zig Components

The JIT pipeline uses **direct Zig imports** — `qbe.zig` imports `jit_encode.zig` which imports `arm64_encoder.zig`. The only C boundary is the `qbe_compile_il_jit()` call into the QBE C code. The `JitInst` struct has identical memory layout in C and Zig (`extern struct`), so the pointer passes through with zero marshalling.

## API Reference

For programmatic use of the JIT (e.g. embedding FasterBASIC), the key types are:

### Compiling

```
const qbe = @import("qbe.zig");

var result = try qbe.compileILJit(allocator, il_text, null);
defer result.deinit();

// Access the compiled module
result.module       // JitModule — code, data, symbols, fixups, comment_map
result.dumpPipelineReport();  // Print to stderr
```

### Linking and Executing

```
const jit_runtime = @import("jit_runtime.zig");

var session = try jit_runtime.JitSession.compileFromModule(
    allocator, module, &runtime_context,
    insts, ninst, inst_count, func_count, data_count,
    pipeline_report,
);
defer session.deinit();

// Execute main
var exec_result = session.execute();
// exec_result.exit_code, .completed, .signal, .crash_source_line

// Or get a typed function pointer
const fn_ptr = session.getFunctionPtr(
    *const fn(i32) callconv(.C) i32, "my_function"
);
const result = fn_ptr.?(42);

// Inspect layout
session.layoutInfo().dump(writer);

// Full diagnostic report
session.dumpFullReport(writer);
```

### JitExecResult

```
pub const JitExecResult = struct {
    exit_code: i32,        // Process exit code (from basic_exit or return)
    completed: bool,       // True if execution finished normally
    signal: ?u32,          // Signal number if crashed (SIGSEGV, SIGBUS, etc.)
    crash_pc: ?u64,        // PC at crash point
    crash_source_line: ?u32, // BASIC source line at crash (via source map)
    encode_stats: EncodeStats,
    link_stats: LinkStats,
};
```

## Test Coverage

The JIT subsystem has extensive test coverage:

| Module | Tests | Notes |
|:-------|------:|:------|
| `arm64_encoder.zig` | 309 | + 828 clang verification cases |
| `jit_encode.zig` | 27 | Encoder dispatch, fixups, module ops |
| `jit_memory.zig` | 19 | mmap, W^X, trampoline stubs, overflow |
| `jit_linker.zig` | 20 | ADRP/ADD encoding, dlsym, BL offset |
| `jit_runtime.zig` | 13 | JitExecResult, RuntimeContext, source map |
| `jit_capstone.zig` | 17 | Disassembler init, instruction classification |
| `jit_stubs.zig` | 7 | Jump table entries, context lookup |
| `qbe.zig` (integration) | 12 | End-to-end IL → machine code |
| **Total** | **~1,512** | All passing on macOS ARM64 |

### End-to-End Test Results

These programs all compile and execute correctly under `fbc --jit`:

- PRINT string literals and integers
- Arithmetic expressions (ADD, SUB, MUL, DIV, MOD)
- IF/ELSEIF/ELSE branching
- FOR loops (including nested)
- WHILE loops (including nested)
- GOSUB/RETURN (including nested, multi-call)
- User-defined FUNCTION with RETURN (including recursive)
- String operations (concatenation, UCASE$, LEFT$, LEN)
- Floating-point math (SQR, doubles)
- HashMap operations (DIM, insert, lookup)
- SELECT CASE
- Mixed programs combining all features

## File Reference

| File | Purpose |
|:-----|:--------|
| `zig_compiler/src/arm64_encoder.zig` | ARM64 instruction encoder (300+ emit functions) |
| `zig_compiler/src/jit_encode.zig` | JitInst → encoder dispatch, JitModule, fixup resolution |
| `zig_compiler/src/jit_memory.zig` | W^X memory allocation, trampoline stubs, icache |
| `zig_compiler/src/jit_linker.zig` | Data relocations, trampoline island, symbol resolution |
| `zig_compiler/src/jit_runtime.zig` | JitSession, execution harness, signal handling |
| `zig_compiler/src/jit_stubs.zig` | 200+ extern fn declarations, jump table |
| `zig_compiler/src/jit_capstone.zig` | Capstone disassembly with annotations |
| `zig_compiler/src/qbe.zig` | `compileILJit()` public API |
| `zig_compiler/qbe/jit_collect.c` | QBE → JitInst[] collector |
| `zig_compiler/qbe/jit_collect.h` | JitInst IR definition (90+ instruction kinds) |
| `zig_compiler/runtime/hashmap_runtime.c` | Native C hashmap for JIT |
| `zig_compiler/runtime/runtime_shims.c` | Wrappers for inline/legacy functions |
| `design/jit_design.md` | Architecture design document |
| `docs/jit_status_tracker.md` | Implementation status and test results |

## Remaining Work

- **Signal handler implementation**: Full `sigaction` + `ucontext_t` parsing for crash diagnostics (stubs are in place).
- **Breakpoint API**: Hot-patch `BRK` instructions using the `makeWritable()` → patch → `makeExecutable()` cycle.
- **Windows ARM64 support**: `VirtualAlloc`-based allocation.
- **Benchmarks**: Formal JIT startup and execution time comparisons vs AOT compiled binaries.
- **Comment verbosity control**: Planned `--jit-comments=off|minimal|full` flag.

## Further Reading

- [Overview](Overview) — Full compiler architecture
- [Language Summary](Language-Summary) — Complete language reference
- [NEON SIMD Support](NEON-SIMD-Support) — Automatic vectorisation on ARM64
- [Quick Reference](Quick-Reference) — Syntax cheat sheet