<p align="center">
  <img src="assets/banner.svg" alt="Chagas Rocha — AI Systems Builder" width="100%" />
</p>

<p align="center">
  <a href="https://x.com/leitorbeta"><img src="https://img.shields.io/badge/X-@leitorbeta-000000?style=flat-square&logo=x&logoColor=white" alt="X @leitorbeta" /></a>
  <a href="https://github.com/eirocha/hearth/releases/tag/v0.1.0"><img src="https://img.shields.io/badge/Hearth-v0.1.0-38bdf8?style=flat-square" alt="Hearth v0.1.0" /></a>
  <a href="https://github.com/eirocha/lfm3-kit/releases/tag/v0.1.0"><img src="https://img.shields.io/badge/lfm3--kit-v0.1.0-818cf8?style=flat-square" alt="lfm3-kit v0.1.0" /></a>
  <a href="https://github.com/eirocha"><img src="https://img.shields.io/badge/Linux-Arch%20%2F%20Omarchy-1793D1?style=flat-square&logo=archlinux&logoColor=white" alt="Arch / Omarchy Linux" /></a>
</p>

---

I build **fast, local-first AI software** — from native C++/Qt desktop studios to deterministic RAG pipelines and reproducible evaluation harnesses for small and frontier LLMs.

### Featured Projects

| Project | Overview | Stack | Release |
| :--- | :--- | :--- | :--- |
| **[hearth](https://github.com/eirocha/hearth)** | Native Linux/Omarchy local LLM persona & interactive storytelling studio with streaming backends, v2/v3 character cards, lorebooks, local vector RAG, voice/image pipelines, and headless CLI. | `C++17` `Qt Quick` `SQLite` `llama.cpp` | [`v0.1.0`](https://github.com/eirocha/hearth/releases/tag/v0.1.0) |
| **[lfm3-kit](https://github.com/eirocha/lfm3-kit)** | Single-source scaffolding kit for grounded 2B-parameter local LLM tutors paired with deterministic external RAG (similarity gating + metadata pass) and automated MCQ benchmarks. | `Python` `llama.cpp` `RAG` `Benchmarks` | [`v0.1.0`](https://github.com/eirocha/lfm3-kit/releases/tag/v0.1.0) |

### Engineering Principles

- **Deterministic grounding over prompt praying** — Keep retrieval, similarity thresholds, and citation verification outside the model so small models never fabricate sources.
- **Native speed over heavy wrappers** — Build Linux AI tools in C++17 & Qt Quick/QML with first-class CLI interfaces and low memory overhead.
- **Hybrid local + frontier workflows** — Pair fast local inference (`llama.cpp`) with frontier APIs and custom MCP servers for reliable agentic automation.

### Tech Stack

`C++17` · `Qt Quick / QML` · `Python` · `llama.cpp` · `SQLite` · `MCP` · `Arch / Omarchy Linux` · `Hyprland` · `systemd`
