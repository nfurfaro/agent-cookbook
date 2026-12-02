# Agent Cookbook

Spec-grade recipes for tools your coding agent should build natively in your own environment—rather than packages you install, trust, and maintain adapters for.

## Why Recipes Instead of Repos?

1. **Zero supply-chain trust tax:** Developer workflow tools sit next to production shells, SSH keys, and `127.0.0.1` ports. Generating ~3 zero-dependency stdlib files inside your own workspace means nothing opaque runs on your machine.
2. **Harness-native fit:** Every developer's agent setup differs (`agy`, Claude Code, Gemini CLI, `tmux`, `rex`, Fish, Zsh, sandbox policies). A static package either bloats with brittle adapters or breaks outside the author's setup; a recipe lets your agent inspect your environment and wire the seam natively.
3. **Hard-won invariants included:** Naive one-line prompts walk into predictable UX and security traps. Each recipe encodes the exact state-machine, IPC, and security boundaries discovered through real dogfooding and adversarial review.

## Recipes

| Recipe | Problem Solved | Footprint | Cold Replay Estimate |
|---|---|---|---|
| [`playbook`](./recipes/playbook.md) | Keep spatial operational/hardware/launch checklists out of terminal scrollback via a live `127.0.0.1` UI tethered to your active agent session | Python 3 stdlib + 1 offline HTML file (`0` deps) | ~10 min |
