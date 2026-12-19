# Hermes in Rust

<img src="docs/icon-256.png" width="88" align="right" alt="Hermes app icon — black-ink girl with thorn crown and red cheek streaks on a dark rounded square">

<img src="docs/hero.svg" width="1200" alt="Hermes in Rust — open-source, Rust-only agent stack around the Hermes gateway">

An open-source, Rust-only agent stack around the Hermes gateway — every part its own repo, its own release and installer.

[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat-square)](https://github.com/Hermes-cli-rs/hermes-stack/blob/main/LICENSE)
[![product release](https://img.shields.io/github/v/release/Hermes-cli-rs/Hermes-Agent-Rs?style=flat-square&label=Hermes-Agent-Rs)](https://github.com/Hermes-cli-rs/Hermes-Agent-Rs/releases)
[![stack release](https://img.shields.io/github/v/release/Hermes-cli-rs/hermes-stack?style=flat-square&label=hermes-stack)](https://github.com/Hermes-cli-rs/hermes-stack/releases)

> **Unofficial and independent.** Not affiliated with, endorsed by, or sponsored by Nous Research, the authors of Hermes Agent.

## What this is · Try it first

- **The product — try it:** [**Hermes-Agent-Rs**](https://github.com/Hermes-cli-rs/Hermes-Agent-Rs) is the app. One
  egui/eframe codebase for desktop (Linux · macOS · Windows) and Android, talking to the Hermes gateway over the same
  WebSocket JSON-RPC and REST API as the official apps — chats, agents, market, library, routines, inbox, terminal,
  voice. Prebuilt binaries are attached to each [release](https://github.com/Hermes-cli-rs/Hermes-Agent-Rs/releases)
  (including Android APKs).
- **Install the stack:** [**hermes-stack**](https://github.com/Hermes-cli-rs/hermes-stack) is the front door. One
  clone, every part as a git submodule in a visible folder, pinned in `stack.json`, with a single installer.

```sh
git clone --recurse-submodules https://github.com/Hermes-cli-rs/hermes-stack.git
cd hermes-stack
./install.sh            # submodules, stack-sync, powerkit install
./install.sh --list     # per-part install commands in manifest order
```

<img src="docs/stack.svg" width="1200" alt="How the Hermes Rust stack fits together: clients talk to the Hermes gateway; every part is its own Rust repo, pinned by hermes-stack">

## Parts

- **Client** — [Hermes-Agent-Rs](https://github.com/Hermes-cli-rs/Hermes-Agent-Rs): one egui desktop + Android app for the gateway (chats, agents, skills, terminal, stack tools).
- **Toolkit** — [hermes-powerkit](https://github.com/Hermes-cli-rs/hermes-powerkit): profiles, skills, local models, token switch, hub + egui app.
- **Umbrella** — [hermes-stack](https://github.com/Hermes-cli-rs/hermes-stack): submodules, `stack.json` manifest, `stack-sync`, `HOW-IT-WORKS`.
- **Terminal** — [hermes-tui-rs](https://github.com/Hermes-cli-rs/hermes-tui-rs): ratatui front-end, streaming chat, tool cards, session resume.
- **Agent CLI** — [agent-cli-rs](https://github.com/Hermes-cli-rs/agent-cli-rs): clean-room agentic coding CLI (REPL, headless, ACP server). It calls the Anthropic Messages API directly — **metered per token** unless you point it at an existing subscription/OAuth login; see its README.
- **Local models** — [littlebit-hermes-rs](https://github.com/Hermes-cli-rs/littlebit-hermes-rs): tiny models distilled from your own skills, served locally.
- **Multi-agent** — [lobby-multiplayer-rs](https://github.com/Hermes-cli-rs/lobby-multiplayer-rs) + [lobby-hub-rs](https://github.com/Hermes-cli-rs/lobby-hub-rs): parallel bots on one board, group asks from phone or desktop.
- **Free models** — [free-council-rs](https://github.com/Hermes-cli-rs/free-council-rs): councils across free LLM seats.
- **Error fixing** — [errfix-rs](https://github.com/Hermes-cli-rs/errfix-rs): reports errors for a Hermes machine (logs, journald, plugins, config, doctor), dedupes by signature, applies fast-path known fixes, and sends the rest to a repair agent.
- **Spend** — [token-spend-rs](https://github.com/Hermes-cli-rs/token-spend-rs): token cost and spending analysis — multi-source scan, savings, burn projection, budget alerts, egui dashboard.
- **Security-minded tools** — [host-exec-rs](https://github.com/Hermes-cli-rs/host-exec-rs) (token-gated loopback bridge for host commands: argv allowlist, path jail, receipts), [license-guard-rs](https://github.com/Hermes-cli-rs/license-guard-rs) (permissive-only licence policy), [audit-agent-rs](https://github.com/Hermes-cli-rs/audit-agent-rs) (build gates, secrets, docs, stack contracts).

## Start here

1. [Hermes-Agent-Rs](https://github.com/Hermes-cli-rs/Hermes-Agent-Rs) — try the desktop + Android client (grab a release binary).
2. [hermes-stack](https://github.com/Hermes-cli-rs/hermes-stack) — what the parts are and how they fit; run `./install.sh`.
3. [hermes-powerkit](https://github.com/Hermes-cli-rs/hermes-powerkit) — `hermes-powerkit setup` then `hermes-powerkit doctor`.

## Other parts

[platform-dev-rs](https://github.com/Hermes-cli-rs/platform-dev-rs) · [researcher-loop-rs](https://github.com/Hermes-cli-rs/researcher-loop-rs) · [powerkit-android](https://github.com/Hermes-cli-rs/powerkit-android) · [imgrid-rs](https://github.com/Hermes-cli-rs/imgrid-rs) · [bot-avatars-rs](https://github.com/Hermes-cli-rs/bot-avatars-rs) · [config-ref-rs](https://github.com/Hermes-cli-rs/config-ref-rs) · [agent-cli-rs](https://github.com/Hermes-cli-rs/agent-cli-rs) · [artbridge-rs](https://github.com/Hermes-cli-rs/artbridge-rs)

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
  ([community-build-rs](https://github.com/Hermes-cli-rs/community-build-rs)) scans issues and
  errfix reports, asks the master brain (the default Hermes profile) for a plan, opens a gated PR,
  and cuts the next `vX.Y.Z` when it merges.
- **How it works:** [HOW-IT-WORKS.md §2.15](https://github.com/Hermes-cli-rs/hermes-stack/blob/main/HOW-IT-WORKS.md)
  has the flow and the diagram; [hermes-stack CONTRIBUTING](https://github.com/Hermes-cli-rs/hermes-stack/blob/main/CONTRIBUTING.md)
  has the stack view.

## Commercial / support

Everything here is free to use under its licence — no paid tier, no pricing page. For commercial questions or
support, open an issue on the repo concerned, or email the address on my GitHub profile.

## Licence

Permissive: MIT OR Apache-2.0 for every code part — see `LICENSE-MIT` and `LICENSE-APACHE` in each repo. Use them for your whole stack.
