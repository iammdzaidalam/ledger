# Changelog

## Unreleased (0.2.0)

- Checker rewritten into one rule per claim kind, checked against an evidence
  log of every Bash, Write, Edit and git call, with real diffs for edits.
- Validation modes, including `--validate revise`, plus permissions, git tools,
  saved sessions and an Ink TUI.
- Write and Edit confined to the workspace; Bash runs under `sandbox-exec` on
  macOS.
- Ollama provider for fully local runs.
- Eval harness with dev, held-out and fresh scenarios, and a score on 13,664
  real OpenHands turns.
- Go service with a Postgres job queue, and `ledger swarm` with a planner,
  workers and a merge queue.
- Project site and a browser playground that runs the checker as WebAssembly.

## First version (July 2026)

- Terminal coding agent with 7 tools and providers for Claude, Gemini and Groq.
- First Go grounding checker, with unverified claims flagged in the terminal.
