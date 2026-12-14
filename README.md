<p align="center">
  <img src="assets/deepwater-profile-banner.svg" alt="Sebastian Clavijo Alessandri · AI Engineer · Web Systems · AI Environment" width="100%" />
</p>

<h1 align="center">Hi, I’m Sebastian Clavijo Alessandri</h1>

<p align="center">
  <strong>AI Engineer · AI Runtimes &amp; Web Systems · Full-Stack</strong><br />
  Bolivia · Building web systems powered by intelligent AI models &amp; zero-dependency runtimes
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sebastian-clavijo-alessandri">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://sebclav-portfolio.sebasclavijoalessandri.workers.dev/">Portfolio</a>
</p>

---

I am a Systems Engineer focused on building **web systems integrated with intelligent AI models** and high-performance, production-ready software—bridging **zero-dependency AI runtimes in Rust** with **full-stack web and mobile applications**.

## Current focus

- 🌐 **AI-Powered Web Systems:** Integrating local and cloud AI models (OpenAI-compatible APIs, streaming SSE, RAG, and agent workflows) into production web applications.
- 🦀 **AI Runtimes &amp; Systems (Rust):** Building bare-metal inference and on-device training engines with `AVX2+FMA` SIMD, zero-copy `mmap`, and vendor-neutral `OpenCL` GPU execution.
- 🧠 **Deep Learning &amp; Optimization:** Quantized model execution (`INT8` / `Q4_0`), low-rank adaptation (`LoRA` + `AdamW`), and hardware-aware kernel fusion.
- 🛠 **Full-Stack &amp; Mobile Development:** Building scalable applications with React, Next.js, TypeScript, Node.js, NestJS, and Flutter.

## Selected projects

### <img src="https://raw.githubusercontent.com/sebalessclav/archipielago/master/assets/favicon.svg" width="22" height="22" align="absmiddle" /> Archipiélago · Zero-dependency Rust AI runtime &amp; native trainer

An Apache-2.0, pure-Rust (`std`-only) edge AI runtime and on-device training engine (`<1 MiB` binary, zero Python, zero CUDA Toolkit, zero external crates). Runs across CPUs (`AVX2+FMA`, `ARM64 NEON`) and NVIDIA/AMD/Intel GPUs (`OpenCL` fused kernels) with `<0.5 ms` zero-copy `mmap` loading, an OpenAI-compatible HTTP/SSE server, and native `LoRA` + `AdamW` fine-tuning (`archipielago train`).

**Stack:** Rust · AVX2+FMA · OpenCL · C-ABI FFI · Zero-Copy `mmap`  
**Status:** v0.9.0  
**Repository:** [Archipiélago](https://github.com/sebalessclav/archipielago)

### Nexa · Operations software for small and medium-sized businesses

In active development. Nexa is being built to help businesses manage warehouse inventory and product distribution. GPS-supported delivery workflows are within the product’s planned scope.

**Stack:** React · TypeScript · NestJS · PostgreSQL · Tailwind CSS

### Tourism App · Travel &amp; destination discovery platform

A mobile and web-oriented tourism platform designed to help travelers explore destinations, routes, and local experiences with structured location data and interactive navigation.

**Stack:** Flutter · Dart · TypeScript · PostgreSQL

### FDS · Focused Data Store

![Previously called MDM](https://img.shields.io/badge/Previously_called-MDM-4C2A5E?style=flat-square&labelColor=1C2127)

An early-stage, single-file knowledge database for coding-agent workflows. FDS stores project facts and procedures with source metadata in portable `.fds` files. Its Rust CLI retrieves exact matches or ranks records lexically, returning existing evidence instead of generating answers.

FDS is designed to provide agents with organized, reviewable project context alongside operational databases such as SQLite or PostgreSQL.

**Stack:** Rust · CBOR · CLI · AI agent workflows  
**Status:** v0.1 prototype  
**Repository:** [Focused Data Store](https://github.com/sebalessclav/Focused-Data-Store)

### 🏗 ERP system for cement manufacturers

Final degree project · Grade: **95/100**. A cross-platform Enterprise Resource Planning system managing industrial workflows. **Data impact:** integrated Power BI for operational analytics and KPI visualization.

**Stack:** Node.js · Express · PostgreSQL · Vue.js · Vuetify · Flutter · Power BI

### Market research app

A mobile app for field data collection and structured survey work.

**Stack:** Flutter · Dart

## Tech stack

**Systems, AI &amp; Data**

<p>
    <a href="https://github.com/sebalessclav/archipielago"><img alt="Archipiélago" src="https://raw.githubusercontent.com/sebalessclav/archipielago/master/assets/archipielago-badge.svg?v=1" /></a>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Rust-0B1628?style=flat-square&logo=rust&logoColor=58B8F0" />
    <img alt="Rust" src="https://img.shields.io/badge/Rust-F4F8FC?style=flat-square&logo=rust&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-0B1628?style=flat-square&logo=python&logoColor=58B8F0" />
    <img alt="Python" src="https://img.shields.io/badge/Python-F4F8FC?style=flat-square&logo=python&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PyTorch-0B1628?style=flat-square&logo=pytorch&logoColor=6EC1F5" />
    <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-F4F8FC?style=flat-square&logo=pytorch&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/OpenCL-0B1628?style=flat-square&logo=opencl&logoColor=58B8F0" />
    <img alt="OpenCL" src="https://img.shields.io/badge/OpenCL-F4F8FC?style=flat-square&logo=opencl&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PostgreSQL-0B1628?style=flat-square&logo=postgresql&logoColor=58B8F0" />
    <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-F4F8FC?style=flat-square&logo=postgresql&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/MySQL-0B1628?style=flat-square&logo=mysql&logoColor=58B8F0" />
    <img alt="MySQL" src="https://img.shields.io/badge/MySQL-F4F8FC?style=flat-square&logo=mysql&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Power_BI-0B1628?style=flat-square&logo=powerbi&logoColor=6EC1F5" />
    <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-F4F8FC?style=flat-square&logo=powerbi&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/R-0B1628?style=flat-square&logo=r&logoColor=58B8F0" />
    <img alt="R" src="https://img.shields.io/badge/R-F4F8FC?style=flat-square&logo=r&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Jupyter-0B1628?style=flat-square&logo=jupyter&logoColor=6EC1F5" />
    <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F4F8FC?style=flat-square&logo=jupyter&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Ollama-0B1628?style=flat-square&logo=ollama&logoColor=58B8F0" />
    <img alt="Ollama" src="https://img.shields.io/badge/Ollama-F4F8FC?style=flat-square&logo=ollama&logoColor=0A2540" />
  </picture>
</p>

**Full-Stack &amp; Mobile**

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/TypeScript-0B1628?style=flat-square&logo=typescript&logoColor=58B8F0" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-F4F8FC?style=flat-square&logo=typescript&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/JavaScript-0B1628?style=flat-square&logo=javascript&logoColor=6EC1F5" />
    <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F4F8FC?style=flat-square&logo=javascript&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/React-0B1628?style=flat-square&logo=react&logoColor=58B8F0" />
    <img alt="React" src="https://img.shields.io/badge/React-F4F8FC?style=flat-square&logo=react&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Next.js-0B1628?style=flat-square&logo=next.js&logoColor=F4F8FC" />
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-F4F8FC?style=flat-square&logo=next.js&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Node.js-0B1628?style=flat-square&logo=node.js&logoColor=58B8F0" />
    <img alt="Node.js" src="https://img.shields.io/badge/Node.js-F4F8FC?style=flat-square&logo=node.js&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/NestJS-0B1628?style=flat-square&logo=nestjs&logoColor=6EC1F5" />
    <img alt="NestJS" src="https://img.shields.io/badge/NestJS-F4F8FC?style=flat-square&logo=nestjs&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/.NET-0B1628?style=flat-square&logo=dotnet&logoColor=58B8F0" />
    <img alt=".NET" src="https://img.shields.io/badge/.NET-F4F8FC?style=flat-square&logo=dotnet&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/EF_Core-0B1628?style=flat-square&logo=dotnet&logoColor=58B8F0" />
    <img alt="EF Core" src="https://img.shields.io/badge/EF_Core-F4F8FC?style=flat-square&logo=dotnet&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Flutter-0B1628?style=flat-square&logo=flutter&logoColor=58B8F0" />
    <img alt="Flutter" src="https://img.shields.io/badge/Flutter-F4F8FC?style=flat-square&logo=flutter&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Tailwind_CSS-0B1628?style=flat-square&logo=tailwindcss&logoColor=58B8F0" />
    <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-F4F8FC?style=flat-square&logo=tailwindcss&logoColor=0F4C81" />
  </picture>
</p>

**Tools**

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Git-0B1628?style=flat-square&logo=git&logoColor=58B8F0" />
    <img alt="Git" src="https://img.shields.io/badge/Git-F4F8FC?style=flat-square&logo=git&logoColor=0A2540" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Docker-0B1628?style=flat-square&logo=docker&logoColor=58B8F0" />
    <img alt="Docker" src="https://img.shields.io/badge/Docker-F4F8FC?style=flat-square&logo=docker&logoColor=0F4C81" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Linux-0B1628?style=flat-square&logo=linux&logoColor=6EC1F5" />
    <img alt="Linux" src="https://img.shields.io/badge/Linux-F4F8FC?style=flat-square&logo=linux&logoColor=0A2540" />
  </picture>
</p>

## Education

- **Systems Engineering**, Universidad Privada del Valle
- **Data Analysis with Python**, Universidad Franz Tamayo (UniFranz) · **95/100**
- **Machine Learning and Data Science**, Universidad Privada Boliviana · **96/100**

## Academic work

Explore my academic repositories and project work at [SebastianClavijoA on GitHub](https://github.com/SebastianClavijoA).

