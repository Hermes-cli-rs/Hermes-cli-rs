# Lobotomy Labs in Rust + Rattle

<!-- Updated by automated sweep -->

<img src="docs/icon-256.png" width="88" align="right" alt="Lobotomy Labs app icon — black-ink girl with thorn crown and red cheek streaks on a dark rounded square">

<img src="docs/hero.svg" width="1200" alt="Lobotomy Labs in Rust + Rattle — open-source Rust and Rattle agent stack around the Lobotomy gateway">

An open-source agent stack in Rust and Rattle around the Lobotomy gateway — every part its own repo, its own release and installer. Rattle holds the pure decision cores (proved, with a Rust twin and differential tests); Rust holds the platform plumbing.

[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat-square)](https://github.com/Lobotomy-Labs/lobotomy-stack/blob/main/LICENSE)
[![product release](https://img.shields.io/github/v/release/Lobotomy-Labs/agent-rs?style=flat-square&label=agent-rs)](https://github.com/Lobotomy-Labs/agent-rs/releases)
[![stack release](https://img.shields.io/github/v/release/Lobotomy-Labs/lobotomy-stack?style=flat-square&label=lobotomy-stack)](https://github.com/Lobotomy-Labs/lobotomy-stack/releases)

## What this is · Try it first

- **The product — try it:** [**agent-rs**](https://github.com/Lobotomy-Labs/agent-rs) is the app. One
  egui/eframe codebase for desktop (Linux · macOS · Windows) and Android, talking to the Lobotomy gateway over the same
  WebSocket JSON-RPC and REST API as the official apps — chats, agents, market, library, routines, inbox, terminal,
  voice. Prebuilt binaries are attached to each [release](https://github.com/Lobotomy-Labs/agent-rs/releases)
  (including Android APKs).
- **Install the stack:** [**lobotomy-stack**](https://github.com/Lobotomy-Labs/lobotomy-stack) is the front door. One
  clone, every part as a git submodule in a visible folder, pinned in `stack.json`, with a single installer.

```sh
git clone --recurse-submodules https://github.com/Lobotomy-Labs/lobotomy-stack.git
cd lobotomy-stack
./install.sh            # submodules, stack-sync, powerkit install
./install.sh --list     # per-part install commands in manifest order
```

<img src="docs/stack.svg" width="1200" alt="How the Lobotomy Rust and Rattle stack fits together: clients talk to the Lobotomy gateway; every part is its own Rust repo, pinned by lobotomy-stack">

## Parts

- **Client** — [agent-rs](https://github.com/Lobotomy-Labs/agent-rs): one egui desktop + Android app for the gateway (chats, agents, skills, terminal, stack tools).
- **Toolkit** — [powerkit](https://github.com/Lobotomy-Labs/powerkit): profiles, skills, local models, token switch, hub + egui app.
- **Umbrella** — [lobotomy-stack](https://github.com/Lobotomy-Labs/lobotomy-stack): submodules, `stack.json` manifest, `stack-sync`, `HOW-IT-WORKS`.
- **Terminal** — [tui-rs](https://github.com/Lobotomy-Labs/tui-rs): ratatui front-end, streaming chat, tool cards, session resume.
- **Agent CLI** — [agent-cli-rs](https://github.com/Lobotomy-Labs/agent-cli-rs): clean-room agentic coding CLI (REPL, headless, ACP server). It calls the model API directly — **metered per token** unless you point it at an existing subscription/OAuth login; see its README.
- **Local models** — [littlebit-rs](https://github.com/Lobotomy-Labs/littlebit-rs): tiny models distilled from your own skills, served locally.
- **Multi-agent** — [lobby-multiplayer-rs](https://github.com/Lobotomy-Labs/lobby-multiplayer-rs) + [lobby-hub-rs](https://github.com/Lobotomy-Labs/lobby-hub-rs): parallel bots on one board, group asks from phone or desktop.
- **Free models** — [free-council-rs](https://github.com/Lobotomy-Labs/free-council-rs): councils across free LLM seats.
- **Error fixing** — [errfix-rs](https://github.com/Lobotomy-Labs/errfix-rs): reports errors for a Lobotomy machine (logs, journald, plugins, config, doctor), dedupes by signature, applies fast-path known fixes, and sends the rest to a repair agent.
- **Spend** — [token-spend-rs](https://github.com/Lobotomy-Labs/token-spend-rs): token cost and spending analysis — multi-source scan, savings, burn projection, budget alerts, egui dashboard.
- **Security-minded tools** — [host-exec-rs](https://github.com/Lobotomy-Labs/host-exec-rs) (token-gated loopback bridge for host commands: argv allowlist, path jail, receipts), [license-guard-rs](https://github.com/Lobotomy-Labs/license-guard-rs) (permissive-only licence policy), [audit-agent-rs](https://github.com/Lobotomy-Labs/audit-agent-rs) (build gates, secrets, docs, stack contracts).

## Start here

1. [agent-rs](https://github.com/Lobotomy-Labs/agent-rs) — try the desktop + Android client (grab a release binary).
2. [lobotomy-stack](https://github.com/Lobotomy-Labs/lobotomy-stack) — what the parts are and how they fit; run `./install.sh`.
3. [powerkit](https://github.com/Lobotomy-Labs/powerkit) — `powerkit setup` then `powerkit doctor`.

## Other parts

[platform-dev-rs](https://github.com/Lobotomy-Labs/platform-dev-rs) · [researcher-loop-rs](https://github.com/Lobotomy-Labs/researcher-loop-rs) · [powerkit-android](https://github.com/Lobotomy-Labs/powerkit-android) · [imgrid-rs](https://github.com/Lobotomy-Labs/imgrid-rs) · [bot-avatars-rs](https://github.com/Lobotomy-Labs/bot-avatars-rs) · [config-ref-rs](https://github.com/Lobotomy-Labs/config-ref-rs) · [agent-cli-rs](https://github.com/Lobotomy-Labs/agent-cli-rs) · [artbridge-rs](https://github.com/Lobotomy-Labs/artbridge-rs)

## Built by community, for community

Every part is open source and open to contributions from anyone — you do not need write access:
**fork → branch → pull request**. CI gates (fmt, clippy, tests, doc) must be green, a maintainer
merges, and a release is tagged and built automatically.

- **Contribute:** read `CONTRIBUTING.md` in the repo — branch naming, Conventional Commits, DCO
  (`git commit -s`, no CLA form), the fmt/clippy/test/doc gates, licence MIT OR Apache-2.0.
- **Templates and labels:** issue forms for bug reports, feature requests and **build requests**;
  a PR template; `CODE_OF_CONDUCT.md`; `SECURITY.md`; `docs/LABELS.md` (`good first issue`,
  `help wanted`, `build-request`). Issues and discussions are on for every repo.
- **Ask for a build:** open a **Build request** issue. The community release loop
  ([community-build-rs](https://github.com/Lobotomy-Labs/community-build-rs)) scans issues and
  errfix reports, asks the master brain (the default Lobotomy profile) for a plan, opens a gated PR,
  and cuts the next `vX.Y.Z` when it merges.
- **How it works:** [HOW-IT-WORKS.md §2.15](https://github.com/Lobotomy-Labs/lobotomy-stack/blob/main/HOW-IT-WORKS.md)
  has the flow and the diagram; [lobotomy-stack CONTRIBUTING](https://github.com/Lobotomy-Labs/lobotomy-stack/blob/main/CONTRIBUTING.md)
  has the stack view.

## Commercial / support

Everything here is free to use under its licence — no paid tier, no pricing page. For commercial questions or
support, open an issue on the repo concerned, or email the address on my GitHub profile.

## Licence

Permissive: MIT OR Apache-2.0 for every code part — see `LICENSE-MIT` and `LICENSE-APACHE` in each repo. Use them for your whole stack.

Third-party credits are in [CREDITS.md](CREDITS.md).
