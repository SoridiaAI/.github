# Soridia

**Intelligence, built lean.**

Soridia is an independent research and engineering lab building frontier intelligence and lean systems infrastructure, without frontier-level compute or bloated toolchains.

## Open Source: Luce

**[Luce](https://github.com/SoridiaAI/luce)** (*Code, built lean.*) is a zero-LLVM, self-hosted native x86-64 systems language and compiler licensed under MIT.

- **Zero LLVM, native x86-64**: compiles directly to native ELF binaries with a static runtime (`libluce_rt.a`), `DT_TEXTREL = 0`, and no Clang required on Linux x86-64.
- **Memory safety without a GC**: compile-time ownership checking and a complete CLI (`luce new`, `check`, `test`, `lint`, `build`, `run`, `audit`).
- **Reproducible self-hosting**: cold and warm compiler rebuilds match byte-for-byte (SHA-256).
- **Built-in auditing (`luce audit`)**: inspects both sources (dead code, constant conditions, empty loops, unused private items) and binaries (exact ELF section sizes, dynamic dependencies, and strict `--strict-zero-llvm` verification).
- **Planned ecosystem**: **Reluce** (verified code migration), **Coluce** (package manager), and **Facette** (interactive binary explorer).

[Repository](https://github.com/SoridiaAI/luce) · [Latest release (v0.1.1)](https://github.com/SoridiaAI/luce/releases/tag/v0.1.1) · [Docs & benchmarks](https://soridia.com/luce/)

## AI Research: Eluce

**Eluce** is our frontier intelligence line, built lean at Soridia without millions of dollars of compute.

We never train on the benchmarks we report, and we share the results we lose.

## Links

[soridia.com](https://soridia.com/) · [soridia.com/luce/](https://soridia.com/luce/) · [@SoridiaAI on X](https://x.com/SoridiaAI) · [@Luce_Lang on X](https://x.com/Luce_Lang)
