# Welcome to the FasterBASIC Wiki!

FasterBASIC is a modern, compiled BASIC dialect that generates native machine code for AMD64, ARM64, and RISC-V architectures. It combines the ease of traditional BASIC with advanced features like classes, exception handling, and SIMD acceleration.

## Quick Links

### 📖 Documentation
- **[Overview](Overview)** - Compiler architecture and language introduction
- **[Language Summary](Language-Summary)** - Complete language reference
- **[Quick Reference](Quick-Reference)** - Syntax cheat sheet
- **[BNF Grammar](BNF-Grammar)** - Formal grammar specification

### 🎓 Tutorials & Features
- **[Classes and Objects](Classes-and-Objects)** - Object-oriented programming guide
- **[Lists and Pattern Matching](Lists-and-Pattern-Matching)** - Dynamic collections and type dispatch
- **[NEON SIMD Support](NEON-SIMD-Support)** - Automatic vectorization for performance

## Getting Started

### Installation

```bash
git clone https://github.com/albanread/FasterBASIC.git
cd FasterBASIC
./qbe_basic_integrated/build_qbe_basic.sh
```

### Your First Program

```basic
PRINT "Hello, World!"
END
```

Compile and run:

```bash
./fbc_qbe hello.bas -o hello
./hello
```

## Key Features

- **Native Compilation** - Compiles to machine code via QBE backend
- **Object-Oriented** - Classes, inheritance, polymorphism
- **Modern Type System** - Lists, HashMaps, user-defined types
- **Exception Handling** - TRY/CATCH/FINALLY blocks
- **SIMD Acceleration** - Automatic NEON vectorization on ARM64
- **Event-Driven** - Timer events and event loop support
- **Graphics & Multimedia** - Built-in sprites, graphics, audio
- **Plugin System** - Extensible with C/C++ plugins
- **Cross-Platform** - AMD64, ARM64, RISC-V support

## Project Links

- **GitHub Repository**: [albanread/FasterBASIC](https://github.com/albanread/FasterBASIC)
- **Main README**: See the repository for build instructions and examples
- **Test Suite**: `tests/` directory in the repository

## Contributing

Contributions are welcome! Please see the GitHub repository for contribution guidelines.

---

*Last updated: 2024*
