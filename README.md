# Agent Cookbook

Spec-grade recipes for tools your coding agent should build natively in your own environment—rather than packages you install, trust, and maintain adapters for.

## Why Recipes Instead of Repos?

1. **Minimal supply-chain trust:** Developer workflow tools sit next to production shells, SSH keys, and `127.0.0.1` ports. Generating ~3 zero-dependency stdlib files inside your own workspace means there's no third-party code to trust, only a short prompt and the code your agent writes, both of which you can read (see [Read Before You Run](#read-before-you-run)).
2. **Harness-native fit:** Every developer's agent setup differs (`agy`, Claude Code, Gemini CLI, `tmux`, `rex`, Fish, Zsh, sandbox policies). A static package either bloats with brittle adapters or breaks outside the author's setup; a recipe lets your agent inspect your environment and wire the seam natively.
3. **Hard-won invariants included:** Naive one-line prompts walk into predictable UX and security traps. Each recipe encodes the exact state-machine, IPC, and security boundaries discovered through real dogfooding and adversarial review.

## Read Before You Run

A recipe prompt is instructions for an agent that has shell access to your machine, so give it the same scrutiny as a script from the internet. The upside of recipes is that this review is possible: everything is one page of plain text, with nothing hidden in a dependency tree.

1. **Read the whole prompt before pasting it.** Each recipe should only ask your agent to build files in your workspace. Anything that fetches remote code, installs packages, sends data off your machine, or widens your agent's permissions is a red flag.
2. **Run the build with your agent's normal approval prompts on.** Don't use an auto-approve or "yolo" mode, so you see each command and file write as it happens.
3. **Review the code it generates.** The prompt says what *should* be built, but your agent can still get things wrong. Check the security invariants listed in the recipe against the actual code, and run the tests it writes.
4. **Copy from the raw file** (the **Raw** button on GitHub) if you want to be certain the text you paste matches the text you read.

## Recipes

| Recipe | Problem Solved | Footprint | Cold Replay Estimate |
|---|---|---|---|
| [`playbook`](./recipes/playbook.md) | Keep spatial operational/hardware/launch checklists out of terminal scrollback via a live `127.0.0.1` UI tethered to your active agent session | Python 3 stdlib + 1 offline HTML file (`0` deps) | ~10 min |
| [`spine`](./recipes/spine.md) | Write a spec by ruling on one adversarial scenario at a time, with the draft, current scenario, and full ledger in a live `127.0.0.1` UI and rules enforced by an append-only log | Python 3 stdlib + 1 offline HTML file (`0` deps; Quint optional) | Not yet measured |
