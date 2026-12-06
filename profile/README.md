<div align="center">

<img src="https://raw.githubusercontent.com/ferrite-mc/ferrite-mc/main/docs/assets/ferrite-hero.svg" width="100%" alt="Ferrite — Minecraft Java 26.3 Server & Proxy Ecosystem in Rust">

<p>
  <a href="https://github.com/ferrite-mc/ferrite-mc/releases"><img src="https://img.shields.io/github/v/release/ferrite-mc/ferrite-mc?style=flat-square&color=e11d48&label=Ferrite" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Rust-Edition%202024-3f3f46?style=flat-square&logo=rust&logoColor=white" alt="Rust Edition 2024">
  <img src="https://img.shields.io/badge/Minecraft-26.3%20%C2%B7%20Proto%20777-3f3f46?style=flat-square" alt="Minecraft 26.3">
  <img src="https://img.shields.io/badge/Platforms-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows%20(x64%20%2B%20ARM64)-3f3f46?style=flat-square" alt="Platforms">
</p>

**Next-generation Minecraft Java 26.3 server & proxy ecosystem built from scratch in Rust.**  
Folia-style region multithreading · Bukkit/Paper plugin compatibility · Pure-Rust worldgen · Native Windows GUI.

</div>

---

### Why Ferrite?

<p align="center">
  <img src="https://raw.githubusercontent.com/ferrite-mc/ferrite-mc/main/docs/perf/v1.0.1/bench-servers.png" width="100%" alt="Ferrite vs Paper, Folia, Pumpkin and Vanilla 26.3">
</p>

<div align="center">

| Cold Boot | Idle RAM | 100-Bot Join `p50` | 1,000-Bot Tick (`view 2`) | Vanilla 26.3 Parity |
| :---: | :---: | :---: | :---: | :---: |
| **`69 ms`** (**193×** vs Paper) | **`44 MB`** (**50×** less) | **`45.6 ms`** (**75×** vs Folia) | **`8.96 ms`** avg (`992 MiB` RSS) | **`90/90`** mobs · **`52/52`** structures |

</div>

---

### Repositories

| Project | Description |
|---|---|
| [**`ferrite-mc`**](https://github.com/ferrite-mc/ferrite-mc) | Pure-Rust Minecraft Java 26.3 (protocol 777) server — Folia-style region multithreading, SIMD worldgen, `.fworld` v3 LZ4 storage, dual JVM + native Rust C-ABI v2 plugin host, and built-in Tauri 2 Windows desktop app. ([한국어 README](https://github.com/ferrite-mc/ferrite-mc/blob/main/README.ko.md)) |
| [**`ferrite-proxy`**](https://github.com/ferrite-mc/ferrite-proxy) | High-performance Rust Minecraft proxy built to pair seamlessly with Ferrite networks. |

---

<div align="center">
  <a href="https://github.com/ferrite-mc/ferrite-mc/releases"><b>Download Latest Release</b></a> ·
  <a href="https://github.com/ferrite-mc/ferrite-mc/discussions"><b>Join Discussions</b></a> ·
  <a href="https://github.com/ferrite-mc/ferrite-mc/blob/main/README.ko.md"><b>한국어 문서</b></a>
</div>
