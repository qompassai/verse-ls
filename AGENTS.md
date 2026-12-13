# AGENTS.md — verse-ls

## What this repo is

A language server for Epic's Verse language (UEFN today, UE6
gameplay programming next), written in Rust. It exists because
Verse's only other language server is Epic's closed, VS Code-only
binary; verse-ls is built for the estate's Neovim-first workflow in
Diver.

It is developed rung by rung — document lifecycle first, then parse
diagnostics from a hand-written parser, then digest-backed API
navigation, then a workspace index — and every rung ships only
behind its own gate. The target (Fortnite version, digest-set hash)
is recorded in `TARGET.md`.

Status: Rung 0 (skeleton) — lifecycle and document sync only, no
Verse intelligence yet. Licence: Apache-2.0.

## Honesty rule

verse-ls is advisory tooling. It never claims, in any diagnostic,
message, or document, that Verse code compiles. **Build Verse Code
in UEFN remains the only compile gate** — this server checks
syntax, makes the API surface navigable, and indexes your own code;
compilation is UEFN's word, not ours.

## Layout

Workspace (root `Cargo.toml`, resolver 3, edition 2024, version
0.1.0) with members:

- `crates/verse-ls`
- `crates/verse-ls-db`
- `crates/verse-ls-parser`

Toolchain pinned in `rust-toolchain.toml`; formatting in
`rustfmt.toml`.

## Build / test (evidence: README, Cargo.toml, flake.nix)

On the pinned toolchain:

```sh
cargo build
cargo test
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --check
```

From `flake.nix`: `nix build` is the sandboxed package build
(crane; no network at build time, inputs pinned in `flake.lock`),
`nix flake check` runs the package build, and `nix develop` gives
the dev shell. Cargo remains the fast dev loop on the host.

## Agent memory and skills

- Repo memory, if present, lives under `.agents/memory/`; check it
  before starting.
- Skills slots, if present, are `.claude/skills/` for Claude Code;
  the evidence pack lists no skills entries for this repo.
