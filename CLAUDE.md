# CLAUDE.md — verse-ls

Read `AGENTS.md` first: it is the primary instruction file for this
repo. Do not assume another instruction file was auto-loaded. If
anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: `.claude/skills/` if present; the evidence pack
  lists no skills entries for this repo.
- Memory: repo memory, if present, lives under `.agents/memory/`.
- Preferred verification route, from the README: `cargo build`,
  `cargo test`, `cargo clippy --workspace --all-targets -- -D warnings`,
  and `cargo fmt --check` on the pinned toolchain.
- Keep the honesty rule in any text you write here: never claim
  Verse code compiles; Build Verse Code in UEFN is the only
  compile gate. Check `TARGET.md` for the recorded target before
  changing digest-related work.
