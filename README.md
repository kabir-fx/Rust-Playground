# Rust Playground

> A collection of Rust projects covering everything from beginner exercises to advanced algorithms, data structures, and production-grade applications.

## 📖 Overview

**Rust Playground** is a monorepo containing diverse Rust projects that span the full learning journey - from foundational exercises to complex systems like web servers, graph algorithms, and LLM-powered applications.

> This repository is continuously being updated through addition of new projects and existing projects being revised.

### ✨ What's Included

| Project                                                      | Description                                                                  |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| [**Elysium-fall**](#-elysium-fall)                           | Multi-project collection: data structures, algorithms, PageRank, LLM chatbot |
| [**Native-rust-web-server**](#-native-rust-web-server)       | Multi-threaded HTTP server with custom thread pool                           |
| [**Rust-cli-search-tool**](#-rust-cli-search-tool)           | Minigrep - file search utility with case-insensitive support                 |
| [**Rust-guessing-game**](#-rust-guessing-game)               | Interactive number guessing game                                             |
| [**Rustlings**](#-rustlings)                                 | 24+ exercise categories covering Rust fundamentals                           |
| [**Solana-Playground**](#-solana-playground)                 | Solana smart contracts and dApps with Anchor & Metaplex                      |
| [**Rust-New-Project-Template**](#-rust-new-project-template) | Minimal template with CI/CD, Makefile, and devcontainer pre-configured       |

---

## 📦 Projects

### 🎮 Rust-guessing-game

A classic **number guessing game** - the perfect first Rust project.

**Concepts Demonstrated:**

- Random number generation with `rand` crate
- User input handling via `std::io`
- Pattern matching with `match`
- Loop control flow and error handling
- Variable shadowing

---

### 📚 Rustlings

A fork of the official **Rustlings** exercises - small puzzles to learn Rust by fixing compiler errors.

**24+ Exercise Categories:**

| Category        | Exercises | Category       | Exercises |
| --------------- | --------- | -------------- | --------- |
| Variables       | 6         | Options        | 3         |
| Functions       | 5         | Error Handling | 6         |
| If Expressions  | 3         | Generics       | 2         |
| Primitive Types | 6         | Traits         | 5         |
| Vectors         | 2         | Lifetimes      | 3         |
| Move Semantics  | 5         | Tests          | 4         |
| Structs         | 3         | Iterators      | 5         |
| Enums           | 3         | Smart Pointers | 4         |
| Strings         | 4         | Threads        | 3         |
| Modules         | 3         | Macros         | 4         |
| HashMaps        | 3         | Clippy         | 3         |

---

### 🔍 Rust-cli-search-tool

A **minigrep** implementation - search for strings in files with case-sensitive and case-insensitive modes.

**Key Features:**

- Command-line argument parsing
- File I/O and error handling with `Result`
- Environment variable configuration (`IGNORE_CASE`)
- Test-driven development with unit tests

---

### 🌐 Native-rust-web-server

A **multi-threaded HTTP server** built from scratch with a custom thread pool implementation.

**Key Features:**

- Custom `ThreadPool` with configurable worker threads
- MPSC channels for task distribution
- Graceful shutdown with Ctrl+C signal handling
- Non-blocking TCP listener
- Static file serving with proper HTTP headers

---

### 🏛 Elysium-fall

An **advanced Rust project collection** with terrible commit messages, organized into three sub-crates covering data structures, algorithms, and complex applications.

#### 📊 luther — Data Structures

| Structure                   | Description                         |
| --------------------------- | ----------------------------------- |
| `binary_heap_with_priority` | Priority queue with custom ordering |
| `binary_tree_set`           | Self-balancing binary tree set      |
| `graph_visualize`           | Graph visualization utilities       |
| `hashmaps`                  | HashMap implementations             |
| `hashset`                   | HashSet implementation              |
| `linked_list`               | Linked list from scratch            |
| `vectors`                   | Vector operations and patterns      |

#### 🔧 lys — Algorithms & Utilities

| Project                           | Description                             |
| --------------------------------- | --------------------------------------- |
| `cli_familiarize_1`               | CLI application patterns                |
| `dijkstra_usage`                  | Dijkstra's shortest path algorithm      |
| `hashmap_weights_ranking_langs_2` | Language ranking with weighted HashMaps |
| `salad_generator_csv_parsing`     | CSV parsing and data processing         |
| `sh3_dupe_detector`               | SHA-3 based duplicate file detection    |

#### ⚡ obsidian — Advanced Applications

| Project                          | Description                                          |
| -------------------------------- | ---------------------------------------------------- |
| `community_detection_kosaraju`   | Graph community detection using Kosaraju's algorithm |
| `dining-philosopher`             | Classic concurrency problem solution                 |
| `graph_closeness_centrality_ufc` | Graph centrality metrics analysis                    |
| `llm_chatbot`                    | LLM-powered chatbot application                      |
| `pagerank`                       | PageRank algorithm implementation                    |
| `webcrawl-wikipedia-rayon`       | Multi-threaded Wikipedia crawler using Rayon         |

---

### ☀️ Solana-Playground

A collection of **Solana smart contracts and dApps** built with Anchor, Metaplex Core, and modern TypeScript tooling.

**Included Projects:**

- Core-NFT-Blueprint — Metaplex Core NFT collections and assets
- Escrow-Blueprint — Trustless token-to-token atomic swaps
- Escrow-NFT-Exchange — NFT-for-SOL marketplace with escrow vaults
- On-Chain-Visit-Tracker — Full-stack dApp with Next.js frontend
- SOL-Vault — Programmable SPL token vault
- solana-mint-token-blueprint — SPL token creation with metadata

---

### 📋 Rust-New-Project-Template

A **minimal template** for new Rust projects with CI/CD and dev tooling pre-configured.

**Key Features:**

- Makefile with `format`, `lint`, `test`, `run`, `release` commands
- GitHub Actions for automated CI/CD
- Devcontainer ready for VS Code / Codespaces

---

## 📚 Resources

| Resource        | Link                                                                                            |
| --------------- | ----------------------------------------------------------------------------------------------- |
| The Rust Book   | [doc.rust-lang.org/book](https://doc.rust-lang.org/book/)                                       |
| Rust by Example | [doc.rust-lang.org/rust-by-example](https://doc.rust-lang.org/rust-by-example/)                 |
| Rustlings       | [github.com/rust-lang/rustlings](https://github.com/rust-lang/rustlings)                        |
| Rust Cookbook   | [rust-lang-nursery.github.io/rust-cookbook](https://rust-lang-nursery.github.io/rust-cookbook/) |

---

<p align="center">
  Built with 🦀 in Rust
</p>
