# Soridia

**Intelligence, built lean.**

Soridia is an independent research and engineering lab building frontier intelligence and lean systems infrastructure, without frontier-level compute or bloated toolchains.

## Open Source: Luce

**[Luce](https://github.com/SoridiaAI/luce)** (*Code, built lean.*) is a self-hosted native x86-64 systems language and compiler licensed under MIT.

- **Native x86-64 compiler**: the compiler is written in Luce and builds Linux x86-64 executables itself, through its own intermediate representation, optimizer, register allocator and native ELF emitter. The runtime (`libluce_rt.a`) is linked statically into each executable, and compiled programs have no text relocations (`DT_TEXTREL = 0`).
- **Memory safety without a GC**: ownership and borrows are checked at compile time, so programs never pause for a garbage collector. One command covers the whole workflow: `luce new`, `check`, `test`, `lint`, `build`, `run`, the built-in `luce audit` and the built-in `luce evolve`.
- **Reproducible self-hosting**: cold and warm compiler rebuilds match byte-for-byte (SHA-256).
- **Built-in auditing (`luce audit`)**: inspects both sources (dead code, constant conditions, empty loops, unused private items) and binaries (binary size, dynamic dependencies, which for Luce programs are only the system C library `libc`, exact ELF section sizes and footprint, and a strict check that the binary is native and self-contained).
- **Planned ecosystem**: **Reluce** (verified code migration), **Coluce** (package manager), and **Facette** (interactive binary explorer).

[Repository](https://github.com/SoridiaAI/luce) · [Latest release (v0.3.0)](https://github.com/SoridiaAI/luce/releases/tag/v0.3.0) · [Docs & benchmarks](https://soridia.com/luce/)

## AI Research: Eluce

**Eluce** is our frontier intelligence line, built lean at Soridia without millions of dollars of compute.

We never train on the benchmarks we report, and we share the results we lose.

## Links

[soridia.com](https://soridia.com/) · [soridia.com/luce/](https://soridia.com/luce/) · [@SoridiaAI on X](https://x.com/SoridiaAI) · [@Luce_Lang on X](https://x.com/Luce_Lang)
