<div align="center">

<img src="https://raw.githubusercontent.com/archsys-solvers/.github/main/assets/logo.svg?v=2" width="112" height="112" alt="ArchSys Solvers" />

# ArchSys Solvers

<p>Open-source work on computer architecture, fast C++ solvers, and GPU cluster systems.</p>

<p>
  <a href="https://archsys-solvers.github.io/"><img src="https://img.shields.io/badge/Dashboard-archsys--solvers.github.io-2055c5?style=flat-square&logo=github&logoColor=white" alt="Dashboard" /></a>
  <a href="https://archsys-solvers.github.io/gpu-cluster-lab/"><img src="https://img.shields.io/badge/Docs-GPU%20Cluster%20Lab-0284c7?style=flat-square&logo=readthedocs&logoColor=white" alt="GPU Cluster Lab" /></a>
  <a href="https://archsys-solvers.github.io/data-oriented-solver/"><img src="https://img.shields.io/badge/Docs-Data--Oriented%20Solver-0f766e?style=flat-square&logo=readthedocs&logoColor=white" alt="Solver Docs" /></a>
  <a href="https://buymeacoffee.com/ahmed.ezzouine"><img src="https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=000000" alt="Sponsor" /></a>
</p>

<p>
  <a href="https://github.com/archsys-solvers"><img src="https://img.shields.io/badge/Languages-C%2B%2B%20%7C%20C%20%7C%20Assembly%20%7C%20SystemVerilog%20%7C%20Python-1e3a5f?style=flat-square&logo=cplusplus&logoColor=white" alt="Languages" /></a>
  <a href="https://github.com/archsys-solvers"><img src="https://img.shields.io/badge/ISAs-x86--64%20%7C%20ARM64%20%7C%20RISC--V-0f172a?style=flat-square" alt="ISAs" /></a>
</p>

<p>
  <a href="https://archsys-solvers.github.io/gpu-cluster-lab/">
    <img src="https://raw.githubusercontent.com/archsys-solvers/.github/main/assets/cluster-room.png" width="660" alt="Isometric view of the bare-metal GPU cluster racks, switch, admin cart, and researcher workstation" />
  </a>
</p>

<sub>Bare-metal GPU cluster lab, custom RISC-V hardware, and cache-aware C++ solvers.</sub>

</div>

---

## About

We write open-source code around how real hardware actually runs: CPU caches, custom RISC-V instructions, and bare-metal GPU clusters. Fast scientific code usually comes down to how data moves through memory, so we build small tools, run benchmarks across different CPUs and FPGAs, and share the configs and measurements.

## Projects

| Project | What it does | Links |
| :--- | :--- | :--- |
| [gpu-cluster-lab](https://github.com/archsys-solvers/gpu-cluster-lab) | Step-by-step lab notes and configs for building a bare-metal GPU cluster: VLANs, BMC/Redfish, PXE/MAAS, Ansible, FreeIPA, Slurm, and ZFS. | [Website](https://archsys-solvers.github.io/gpu-cluster-lab/) |
| [cve2-custom-isa-extension](https://github.com/archsys-solvers/cve2-custom-isa-extension) | Custom 32-bit integer square-root (`isqrt`) instruction for the OpenHW CVE2 RISC-V core in SystemVerilog, with Verilator tests and Artix-7 FPGA results. | [Website](https://archsys-solvers.github.io/cve2-custom-isa-extension/) |
| [data-oriented-solver](https://github.com/archsys-solvers/data-oriented-solver) | C++17 numerical solver comparing AoS, SoA, and AoSoA memory layouts, AVX-512 and NEON vectorization, and expression-template loop fusion. | [Website](https://archsys-solvers.github.io/data-oriented-solver/) |
| [cpu-gpu-portability-analyzer](https://github.com/archsys-solvers/cpu-gpu-portability-analyzer) | Python CLI and Jupyter tools for CPU/GPU performance portability metrics, MPI strong/weak scaling checks, and SHA-256 benchmark audits. | [Repo](https://github.com/archsys-solvers/cpu-gpu-portability-analyzer) |
| [archsys-solvers.github.io](https://github.com/archsys-solvers/archsys-solvers.github.io) | Public activity hub tracking commits, pull requests, languages, CI status, and contributors across every repository. | [Live site](https://archsys-solvers.github.io/) |
| [Frac2L](https://github.com/archsys-solvers/Frac2L) | Interactive complex-plane fractal viewer written in C with MiniLibX. | [Repo](https://github.com/archsys-solvers/Frac2L) |

## What we work on

- Testing AoS, SoA, and AoSoA memory layouts in C++17, fusing vector loops without temporary heap copies, and running SIMD kernels on AVX-512, AVX2, and NEON.
- Adding custom instructions in SystemVerilog for open RISC-V cores like OpenHW CVE2, verifying them in Verilator, and measuring area and timing on FPGA.
- Documenting a bare-metal GPU cluster setup from scratch, from switch VLANs and out-of-band BMC setup to PXE/MAAS, Ansible, FreeIPA, Slurm, and ZFS.
- Measuring hardware counters (IPC, cache misses, memory bandwidth), MPI scaling, and benchmark repeatability with SHA-256 checks.

## Live activity and benchmarks

You can browse live commits by UTC hour, daily and weekly activity timelines (`30D`, `60D`, `90D`, `6M`, `1Y`), language breakdowns, and recent pull requests at [archsys-solvers.github.io](https://archsys-solvers.github.io/).

<div align="center">
  <a href="https://archsys-solvers.github.io/data-oriented-solver/">
    <img src="https://raw.githubusercontent.com/archsys-solvers/.github/main/assets/archsys_benchmarks.svg" alt="ArchSys Solvers Multi-Architecture Benchmark Overview" width="100%" />
  </a>
</div>

## Hardware we test on

| Architecture | Platform | Vector / compute unit | Notes |
| :--- | :--- | :--- | :--- |
| x86-64 | Intel Xeon / Core (Cascade Lake) | 512-bit AVX-512 | Wide ZMM vector registers, 19.25 MB L3 cache |
| x86-64 | AMD Ryzen / EPYC (Zen) | 256-bit AVX2 + FMA3 | Chiplet cache hierarchy, high core count |
| ARM64 Server | Ampere Altra (Neoverse-N1) | Dual 128-bit NEON | 3.0 GHz server cores, 1 MB private L2 per core |
| ARM64 Client | Apple Silicon M-series | 128-bit NEON | Unified high-bandwidth memory |
| RISC-V | OpenHW CVE2 (RV32) &amp; RV64GCV | Custom ISA RTL &amp; RVV | Verilator simulation and Artix-7 FPGA synthesis |

## Support &amp; Sponsors

All labs, benchmarks, RTL designs, and documentation here are open-source and free to use. Sponsorships help cover hardware test time, FPGA/RISC-V dev boards, and bare-metal cluster experiments.

<p>
  <a href="https://buymeacoffee.com/ahmed.ezzouine"><img src="https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=000000" alt="Support on Buy Me a Coffee" /></a>
  <a href="mailto:ahmed.ezzouine@um5r.ac.ma?subject=Sponsoring%20archsys-solvers"><img src="https://img.shields.io/badge/Inquire-Hardware%20%26%20Research%20Sponsorship-2055c5?style=flat-square&logo=maildotru&logoColor=white" alt="Hardware and Research Sponsorship" /></a>
</p>

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/ahmedez-zouine">Ahmed EZ-ZOUINE</a></sub>
  <br />
  <sub>Contact: <code>ahmed.ezzouine@um5r.ac.ma</code></sub>
</div>
