# Rust Learning + Open Source Roadmap (Docs-Only)

A practical roadmap to learn Rust from scratch and start contributing to open-source Rust projects.  
**No books required** — this plan uses official documentation and hands-on practice.

---

## Core Docs (Use Throughout)

- **Install & tools:** https://www.rust-lang.org/tools/install
- **Rust by Example (primary learning path):** https://doc.rust-lang.org/rust-by-example/
- **Standard library API docs:** https://doc.rust-lang.org/std/
- **Rust Reference (language details):** https://doc.rust-lang.org/reference/
- **The Cargo Book:** https://doc.rust-lang.org/cargo/
- **rustdoc Book:** https://doc.rust-lang.org/rustdoc/
- **Compiler Error Index:** https://doc.rust-lang.org/error_codes/
- **Clippy lints:** https://doc.rust-lang.org/clippy/
- **Rust API Guidelines:** https://rust-lang.github.io/api-guidelines/
- **Crate docs (ecosystem):** https://docs.rs/
- **Practice exercises (Rustlings):** https://github.com/rust-lang/rustlings

> Tip: Run `rustup doc --std` to browse the standard library docs offline.

---

## Phase 0 — Setup & Workflow (Week 1)

**Goal:** Install Rust and learn the build/test workflow.

### Tasks
- [ ] Install Rust toolchain (`rustup`, `cargo`, `rustc`) from the official install page
- [ ] Set up editor with `rust-analyzer`
- [ ] Learn core Cargo commands (see The Cargo Book):
  - `cargo new`, `cargo run`, `cargo build`, `cargo test`, `cargo fmt`, `cargo clippy`, `cargo doc`
- [ ] Create a small CLI that reads input and prints output
- [ ] Run `cargo fmt` and `cargo clippy` on every change

### Milestone
- You can create, run, test, lint, and document a Rust project.

---

## Phase 1 — Rust Fundamentals (Weeks 2–6)

**Goal:** Understand ownership and write small, correct programs.

### Topics (in order)

#### 1. Basics
- Variables, mutability, primitives, tuples/arrays, functions, control flow
- **Docs:** Rust by Example — *Hello World, Primitives, Variable Bindings, Types, Flow of Control, Functions*

#### 2. Ownership & Borrowing (Core)
- Move/copy semantics, references, mutable borrowing, slices
- **Docs:** Rust by Example — *Scope and Ownership* (moves, borrowing, lifetimes basics)
- **Reference:** Rust Reference (ownership/borrowing sections as needed)

#### 3. Custom Types & Pattern Matching
- `struct`, `enum`, `impl`, `match`, destructuring
- **Docs:** Rust by Example — *Custom Types, Flow of Control/match, Enums*

#### 4. Option/Result & Error Handling
- `Option<T>`, `Result<T, E>`, `?`, `unwrap`/`expect` (when appropriate)
- **Docs:** Rust by Example — *Error handling*
- **Std docs:** `std::option::Option`, `std::result::Result`

#### 5. Collections, Strings, Iterators
- `Vec`, `String`/`&str`, `HashMap`, iterators (`map`, `filter`, `collect`)
- **Docs:** Rust by Example — *Std library types*, *Flow of Control/for and iterators*
- **Std docs:** `std::vec`, `std::string`, `std::collections`, `std::iter`

#### 6. Modules & Crates
- `mod`, `pub`, `use`, crate structure
- **Docs:** Rust by Example — *Modules, Crates*
- **Cargo docs:** packages, crates, and modules basics

### Practice
- [ ] Complete matching Rustlings exercises alongside each topic
- [ ] When the compiler complains, look up the code in the Compiler Error Index

### Milestone Projects (pick 2–3)
- [ ] Number guessing CLI
- [ ] Todo CLI (save/load from file)
- [ ] Mini `grep` or word/line counter

---

## Phase 2 — Intermediate Rust (Weeks 7–12)

**Goal:** Write idiomatic, testable, reusable Rust.

### Topics

#### 1. Traits & Generics
- Trait bounds, `impl Trait`, common traits (`Debug`, `Clone`, `Default`, `From`/`Into`, `Display`)
- **Docs:** Rust by Example — *Generics, Traits*; std trait docs

#### 2. Lifetimes (Practical)
- Lifetime annotations in functions/structs, elision rules
- **Docs:** Rust by Example — *Scoping rules/Lifetimes*; Rust Reference — lifetimes

#### 3. Error Handling for Real Projects
- Custom errors, implementing `std::error::Error`, `From` conversions
- **Docs:** Rust by Example — *Error handling*; `std::error` docs

#### 4. Testing & Documentation
- Unit/integration tests, doc tests, examples
- **Docs:** Cargo Book — *Tests*; rustdoc Book — doc comments and tests

#### 5. Cargo Mastery
- Dependencies/semver, features, workspaces, profiles
- **Docs:** Cargo Book — *Dependencies, Features, Workspaces, Profiles*

#### 6. Smart Pointers & Concurrency Basics
- `Box`, `Rc`/`Arc`, `RefCell`/`Mutex`, threads, channels
- **Docs:** Rust by Example — *Std library types (Box/Rc/Arc)*, *Threads*
- **Std docs:** `std::sync`, `std::thread`

### Practice
- [ ] Read real API docs on docs.rs for crates you use (e.g., `clap`, `serde`, `anyhow`, `thiserror`)
- [ ] Learn from crate examples and source

### Milestone Projects (pick 1–2)
- [ ] CLI tool with subcommands and config file (`clap` + `serde`; learn from docs.rs)
- [ ] Small library crate with clear API, tests, and generated docs (`cargo doc`)
- [ ] Multi-threaded file searcher

---

## Phase 3 — Applied Rust (Weeks 13–20)

**Goal:** Gain domain experience needed for real open-source projects.

Pick **1–2 tracks** and learn primarily from crate docs on docs.rs.

| Track | Docs to focus on (docs.rs / official) | Build |
|---|---|---|
| **CLI / Dev tools** | `clap`, `serde`, `toml`/`serde_json`, `tracing` | Polished CLI with config, logging, tests |
| **Web / Backend** | `tokio`, `axum` or `actix-web`, `serde`, `reqwest` | Small REST API with CRUD and tests |
| **Systems** | `std::fs`, `std::process`, `std::io`, Rust Reference | System utility (file watcher, process tool) |
| **WASM / Web** | `wasm-bindgen`, `wasm-pack` docs | Rust function compiled to WASM with a simple UI |

### Cross-cutting Skills
- **Serialization:** https://docs.rs/serde
- **Logging/tracing:** https://docs.rs/tracing
- **Async runtime:** https://docs.rs/tokio
- **Idiomatic API design:** https://rust-lang.github.io/api-guidelines/

### Milestone
Publish a GitHub repo with:
- [ ] Clear README + usage examples
- [ ] Tests and CI (GitHub Actions)
- [ ] `cargo fmt` / `cargo clippy` clean
- [ ] Versioned release

---

## Phase 4 — Open Source Contribution Path (Start Week 8+, overlaps with Phase 2/3)

**Goal:** Make consistent, high-quality contributions to Rust projects.

### 1. Prepare
- [ ] Get comfortable with Git/GitHub workflows (branch, rebase, PRs)
- [ ] Read the target project's docs: `README`, `CONTRIBUTING`, `CODE_OF_CONDUCT`, issue/PR templates
- [ ] Learn project conventions from its Cargo config, CI files, and code style

### 2. Find the Right Projects
- **Best starting point:** crates you already use (check their GitHub issues)
- GitHub search for Rust repos labeled `good first issue`, `help wanted`, or `E-easy`
- Browse ecosystems on https://docs.rs/ around your chosen track and pick active, well-maintained crates

**Good first-project traits:**
- Active maintainers and recent commits/releases
- Clear `CONTRIBUTING.md`
- Responsive issue/PR reviews
- CI in place

### 3. Contribution Ladder
1. **Docs & examples** — fix typos, clarify API docs, add missing examples (rustdoc comments)
2. **Tests** — add missing tests, write a failing test for a reported bug
3. **Small bug fixes** — scoped issues with clear reproduction
4. **Refactors/maintenance** — only when requested or approved by maintainers
5. **Features** — propose in an issue first, align on design, then implement

### 4. How to Make a Strong First PR
1. Pick a small issue and comment to confirm your approach
2. Reproduce locally and read the surrounding code
3. Make a minimal, focused change
4. Add/update tests and docs
5. Run checks locally:
   - `cargo fmt`
   - `cargo clippy`
   - `cargo test`
   - any project-specific CI commands
6. Open a PR with:
   - **Problem:** what was broken/missing
   - **Solution:** what you changed
   - **Testing:** how you verified it
   - **Notes:** any open questions or tradeoffs

### 5. Grow as a Contributor
- Keep PRs small and respond to review feedback promptly
- Read merged PRs to learn project standards
- Be respectful and clear in communication
- After a few PRs, help triage issues or review simple changes

---

## Suggested Weekly Schedule

| Time/week | Plan |
|---|---|
| **5–7 hrs** | 2–3 hrs Rust by Example + std/reference docs, 2–3 hrs coding, 1 hr reading OSS code/issues |
| **10+ hrs** | Same mix, faster pace; aim for 1 small project every 2–3 weeks |

**Realistic timeline:**
- First docs/test OSS PR: **6–10 weeks**
- First code-fix PR: **8–12 weeks** (depends on background and consistency)

---

## Common Pitfalls to Avoid

- Fighting the borrow checker by cloning everything — pause and model ownership explicitly
- Skipping `Option`/`Result` and the `?` operator (they are everywhere in Rust)
- Jumping into async or `unsafe` too early
- Opening large first PRs — small, reviewable changes get merged faster
- Ignoring `fmt`/`clippy`/tests before submitting

---

## Start-This-Week Plan

- [ ] Install Rust and configure `rust-analyzer`
- [ ] Work through Rust by Example: *Hello World → Primitives → Custom Types → Variable Bindings → Flow of Control → Functions*
- [ ] Complete the matching Rustlings exercises
- [ ] Build a number-guessing or todo CLI; push it to GitHub with a README
- [ ] Pick one crate you used, read its docs on docs.rs and its GitHub issues, and shortlist one `good first issue`

---

## Progress Tracker

| Date | Phase | What I did | Next step |
|---|---|---|---|
|  | Phase 0 |  |  |
|  | Phase 1 |  |  |
|  | Phase 2 |  |  |
|  | Phase 3 |  |  |
|  | Phase 4 |  |  |
