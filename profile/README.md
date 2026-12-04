<div align="center">

<img src="https://raw.githubusercontent.com/archsys-solvers/.github/main/assets/logo.svg?v=2" width="180" height="180" alt="ArchSys Solvers" />

# ArchSys Solvers

**Computer Architecture Systems &amp; High-Performance Scientific Computing**

[![Live Dashboard](https://img.shields.io/badge/Dashboard-archsys--solvers.github.io-2055c5?logo=github&logoColor=white)](https://archsys-solvers.github.io/)
[![Solver Docs](https://img.shields.io/badge/Docs-data--oriented--solver-1f7a5c?logo=readthedocs&logoColor=white)](https://archsys-solvers.github.io/data-oriented-solver/)
[![Languages](https://img.shields.io/badge/Languages-C%20%7C%20C%2B%2B%20%7C%20SystemVerilog%20%7C%20Assembly%20%7C%20Python-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/archsys-solvers)
[![Architectures](https://img.shields.io/badge/ISAs-x86--64%20%7C%20ARM64%20%7C%20RISC--V-0969da)](https://github.com/archsys-solvers)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f.svg)](https://opensource.org/licenses/MIT)

<p align="center">
  <em>Scientific solvers, custom RISC-V hardware extensions, and performance analysis tools built around the memory hierarchy.</em>
</p>

</div>

---

### Live activity dashboard

Track public engineering work across all repositories at **[archsys-solvers.github.io](https://archsys-solvers.github.io/)**:

* **Commit scatter &amp; contribution telemetry:** Interactive commit activity plotted by date and UTC hour (`7 days`, `30 days`, `12 weeks`, `All time`), paired with daily and weekly contribution timelines (`30D`, `60D`, `90D`, `6M`, `1Y`).
* **Repository &amp; language breakdown:** Live codebase distribution across Assembly, SystemVerilog, C++, Python, TypeScript, Tcl, and C, alongside CI status and per-repository commit volume.
* **Searchable timeline &amp; people directory:** Filterable log of commits, pull requests, merges, and issues, plus active contributors and organization members.

---

### About ArchSys Solvers

**ArchSys Solvers** is an open engineering and research group focused on numerical software and hardware-conscious systems. Modern solver speed is usually bottlenecked by memory traffic, cache misses, and instruction throughput rather than raw clock rate. Our projects study and build practical code for CPU cache layouts, SIMD vectorization, custom RISC-V instructions, and cross-architecture benchmarking.

---

### Technical focus areas

#### 1. Computer architecture &amp; memory systems
* Comparing Array-of-Structures (AoS), Structure-of-Arrays (SoA), and tiled AoSoA layouts under L1D, L2, and shared L3 cache pressure.
* Designing and verifying custom instruction extensions in SystemVerilog RTL for open RISC-V cores, from simulation through FPGA synthesis.
* Measuring hardware performance counters (IPC, cache miss rates, memory bandwidth) across Linux and macOS targets.

#### 2. Systems C++ &amp; numerical kernels
* C++17/20 template metaprogramming and expression templates that fuse vector operations into single-pass register loops without temporary heap allocations.
* Cache-line aligned allocators and multi-threaded execution for stencil and iterative linear solver workloads.
* Portable SIMD backends targeting x86-64 (AVX-512, AVX2), ARM64 (NEON), and RISC-V.

#### 3. Performance portability &amp; reproducibility
* Automated CPU/GPU performance portability scoring, MPI strong/weak scaling diagnostics, and SHA-256 provenance checks on benchmark outputs.

---

### Benchmark overview

<div align="center">
  <a href="https://archsys-solvers.github.io/data-oriented-solver/">
    <img src="https://raw.githubusercontent.com/archsys-solvers/.github/main/assets/archsys_benchmarks.svg" alt="ArchSys Solvers Multi-Architecture Benchmark Overview" width="100%" />
  </a>
</div>

---

### Hardware targets

| Architecture | Platform | Vector / Compute Unit | Notes |
| :--- | :--- | :--- | :--- |
| **x86-64** | Intel Xeon / Core (Cascade Lake) | 512-bit AVX-512 | Wide ZMM vector registers, 19.25 MB L3 cache |
| **x86-64** | AMD Ryzen / EPYC (Zen) | 256-bit AVX2 + FMA3 | Chiplet cache hierarchy, high core count |
| **ARM64 Server** | Ampere Altra (Neoverse-N1) | Dual 128-bit NEON | 3.0 GHz server cores, 1 MB private L2 per core |
| **ARM64 Client** | Apple Silicon M-series | 128-bit NEON | Unified high-bandwidth memory |
| **RISC-V** | OpenHW CVE2 (RV32) &amp; RV64GCV | Custom ISA RTL &amp; RVV | Verilator simulation and FPGA synthesis |

---

### Public repositories

* **[cve2-custom-isa-extension](https://github.com/archsys-solvers/cve2-custom-isa-extension):** Custom integer square-root (`isqrt`) instruction extension for the OpenHW CVE2 32-bit RISC-V core, with SystemVerilog RTL, simulation testbenches, and FPGA synthesis flows.
* **[data-oriented-solver](https://github.com/archsys-solvers/data-oriented-solver):** C++17 scientific computing framework comparing AoS, SoA, and AoSoA memory layouts, AVX-512 / NEON vectorization, and expression-template loop fusion ([documentation](https://archsys-solvers.github.io/data-oriented-solver/)).
* **[cpu-gpu-portability-analyzer](https://github.com/archsys-solvers/cpu-gpu-portability-analyzer):** Python CLI and Jupyter toolkit for CPU/GPU performance portability metrics, SHA-256 benchmark provenance auditing, and MPI scaling analysis.
* **[archsys-solvers.github.io](https://github.com/archsys-solvers/archsys-solvers.github.io):** Source for the public organization activity dashboard and live GitHub telemetry portal ([live site](https://archsys-solvers.github.io/)).
* **[Frac2L](https://github.com/archsys-solvers/Frac2L):** Interactive complex-plane fractal explorer written in C with MiniLibX.

---

<div align="center">
  <sub>Founded &amp; maintained by <a href="https://github.com/ahmedez-zouine">Ahmed EZ-ZOUINE</a> · <a href="https://archsys-solvers.github.io/">archsys-solvers.github.io</a></sub>
  <br>
  <sub>Contact &amp; collaboration inquiries: <code>ahmed.ezzouine@um5r.ac.ma</code></sub>
</div>
