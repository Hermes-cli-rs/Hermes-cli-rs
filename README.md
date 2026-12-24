# Lobotomy Labs — AI built by Lobotomy Labs

![Lobotomy Labs icon](docs/icon-256.png){width=88 align=right}

![Lobotomy Labs hero](docs/hero.svg){width=1200}

**Lobotomy Labs** is an open‑source AI stack written entirely in Rust and our own tools. We ship:

- **Lobotomy Labs Agent** – desktop (Linux·macOS·Windows) and Android client built with `egui`/`eframe`.
- **Lobotomy Labs TUI** – terminal UI (`ratatui`) for headless use.
- **The OS** – `lobotomy-stack` orchestrates every part as a separate repo, submodule, and release.
- **Free Council** – free‑LLM seat aggregation and benchmarking.
- **Benchmarks** – reproducible performance and cost measurements.

### Core repositories

- **agent-rs** – the main desktop/Android app: https://github.com/Lobotomy-Labs/agent-rs
- **tui-rs** – terminal UI: https://github.com/Lobotomy-Labs/tui-rs
- **lobotomy-stack** – the meta‑repo with submodules and installer: https://github.com/Lobotomy-Labs/lobotomy-stack
- **free-council-rs** – free‑model council: https://github.com/Lobotomy-Labs/free-council-rs
- **benchmarks** – benchmark suite: https://github.com/Lobotomy-Labs/benchmarks
- *(and many more under the `lobotomy-*` prefix)*

### Build & install

```sh
# clone the stack (includes all lobotomy-* repos as submodules)
git clone --recurse-submodules https://github.com/Lobotomy-Labs/lobotomy-stack.git
cd lobotomy-stack
# install dependencies, sync submodules, and build all parts
./install.sh            # submodules, stack‑sync, powerkit install
./install.sh --list     # shows per‑part install commands in manifest order
```

Pre‑built binaries for `agent-rs` (desktop & Android) and `tui-rs` are attached to each release.

### License

All code is licensed **MIT OR Apache‑2.0** (dual permissive). See `LICENSE-MIT` and `LICENSE-APACHE` in each repository.

### Credits

Upstream projects and libraries are listed in [CREDITS.md](CREDITS.md). No third‑party trademarks appear in this README.


<!-- Updated by automated sweep -->

<img src="docs/icon-256.png" width="88" align="right" alt="Lobotomy Labs app icon — black-ink girl with thorn crown and red cheek streaks on a dark rounded square">

<img src="docs/hero.svg" width="1200" alt="Lobotomy Labs — open-source agent stack around the Lobotomy gateway">

An open-source agent stack around the Lobotomy gateway — every part its own repo, its own release and installer.

[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat-square)](https://github.com/Lobotomy-Labs/lobotomy-stack/blob/main/LICENSE)
[![product release](https://img.shields.io/github/v/release/Lobotomy-Labs/agent-rs?style=flat-square&label=agent-rs)](https://github.com/Lobotomy-Labs/agent-rs/releases)
[![stack release](https://img.shields.io/github/v/release/Lobotomy-Labs/lobotomy-stack?style=flat-square&label=lobotomy-stack)](https://github.com/Lobotomy-Labs/lobotomy-stack/releases)

<!-- news:start -->
## Christmas Eve 2026: what you can get now

**31 tools you can download today.** Each download link answered and its tests passed when this was written.

What we have made since 2026-12-18:

| When | What | It is | Download |
|---|---|---|---|
| 2026-12-18 | [agent-cli-rs](https://github.com/Lobotomy-Labs/agent-cli-rs) | Lobotomy Labs CLI for agents | [v0.3.0](https://github.com/Lobotomy-Labs/agent-cli-rs/releases/latest) |
| 2026-12-18 | [agent-rs](https://github.com/Lobotomy-Labs/agent-rs) | Unofficial Rust desktop + Android client for the Lobotomy gateway (egui/eframe): chats, agents… | [v0.1.6](https://github.com/Lobotomy-Labs/agent-rs/releases/latest) |
| 2026-12-18 | [announce-rs](https://github.com/Lobotomy-Labs/announce-rs) | Lobotomy Labs announce new GitHub releases to X and LinkedIn: watch repos, compose honest short… | [v0.1.0](https://github.com/Lobotomy-Labs/announce-rs/releases/latest) |
| 2026-12-18 | [artbridge-rs](https://github.com/Lobotomy-Labs/artbridge-rs) | Rust bridge, control client and headless CLI wrapper for 19 installed design apps: per-app auth… | in progress |
| 2026-12-18 | [audit-agent-rs](https://github.com/Lobotomy-Labs/audit-agent-rs) | Rust audit CLI: parallel score card for build, docs, licence, secrets, git/CI hygiene and stack… | [v0.1.0](https://github.com/Lobotomy-Labs/audit-agent-rs/releases/latest) |
| 2026-12-18 | [ballast-rs](https://github.com/Lobotomy-Labs/ballast-rs) | Rust investor toolkit: measured strategy library, portfolio sizing and drift, bootstrap contribution… | [v0.1.0](https://github.com/Lobotomy-Labs/ballast-rs/releases/latest) |
| 2026-12-18 | [bot-avatars-rs](https://github.com/Lobotomy-Labs/bot-avatars-rs) | Realistic bot avatar generator and app icon set builder for Lobotomy Labs | [v0.4.0](https://github.com/Lobotomy-Labs/bot-avatars-rs/releases/latest) |
| 2026-12-18 | [ciphersphere-rs](https://github.com/Lobotomy-Labs/ciphersphere-rs) | Encrypted messaging core rebuilt in Rust for Lobotomy Labs | [v0.1.0](https://github.com/Lobotomy-Labs/ciphersphere-rs/releases/latest) |
| 2026-12-18 | [config-ref-rs](https://github.com/Lobotomy-Labs/config-ref-rs) | Rust CLI: inspect agent CLI (Claude Code) config and import/export commands, agents, skills and… | [v0.1.0](https://github.com/Lobotomy-Labs/config-ref-rs/releases/latest) |
| 2026-12-18 | [demiurge-rs](https://github.com/Lobotomy-Labs/demiurge-rs) | Demiurge studio core for Lobotomy Labs (Rust): requests -> kinds -> measured gate -> pricing ->… | [v0.2.0](https://github.com/Lobotomy-Labs/demiurge-rs/releases/latest) |
| 2026-12-18 | [errfix-rs](https://github.com/Lobotomy-Labs/errfix-rs) | Report errors for Lobotomy Labs: collect errors from logs, journal, plugins, config and doctor… | [v0.2.0](https://github.com/Lobotomy-Labs/errfix-rs/releases/latest) |
| 2026-12-18 | [free-council-rs](https://github.com/Lobotomy-Labs/free-council-rs) | Rust CLI + token-gated phone page: track free LLM models, paste keys on your phone, run councils… | [v0.1.0](https://github.com/Lobotomy-Labs/free-council-rs/releases/latest) |
| 2026-12-18 | [host-exec-rs](https://github.com/Lobotomy-Labs/host-exec-rs) | Token-gated loopback HTTP bridge and CLI for host-only commands: argv allowlist, path jail… | [v0.1.0](https://github.com/Lobotomy-Labs/host-exec-rs/releases/latest) |
| 2026-12-18 | [imgrid-rs](https://github.com/Lobotomy-Labs/imgrid-rs) | Image-grid cut/pack, grid prompts and text-to-PNG token-savings toolkit: one Rust CLI, a skill and a… | [v0.1.0](https://github.com/Lobotomy-Labs/imgrid-rs/releases/latest) |
| 2026-12-18 | [jarvis-vr-rs](https://github.com/Lobotomy-Labs/jarvis-vr-rs) | Clean-room Rust rebuild of Jarvis VR: voice assistant core (wake, intent, route, LLM bridge) and… | [v0.3.0](https://github.com/Lobotomy-Labs/jarvis-vr-rs/releases/latest) |
| 2026-12-18 | [license-guard-rs](https://github.com/Lobotomy-Labs/license-guard-rs) | Licence policy CLI: classify dependency licences and enforce permissive-only for anything sold or… | [v0.1.0](https://github.com/Lobotomy-Labs/license-guard-rs/releases/latest) |
| 2026-12-18 | [littlebit-rs](https://github.com/Lobotomy-Labs/littlebit-rs) | Local skill runtime and tiny-model toolkit: abstain-first packs built from your own skills… | [v0.1.0](https://github.com/Lobotomy-Labs/littlebit-rs/releases/latest) |
| 2026-12-18 | [lobby-hub-rs](https://github.com/Lobotomy-Labs/lobby-hub-rs) | Mobile-first group chat hub + Lobotomy desktop/phone plugins for lobby group asks | [v0.1.0](https://github.com/Lobotomy-Labs/lobby-hub-rs/releases/latest) |
| 2026-12-18 | [lobby-multiplayer-rs](https://github.com/Lobotomy-Labs/lobby-multiplayer-rs) | Rust multi-agent board + group router for Lobotomy profiles: claims, parallel workers, auto effort by… | [v0.1.0](https://github.com/Lobotomy-Labs/lobby-multiplayer-rs/releases/latest) |
| 2026-12-18 | [lobotomy-stack](https://github.com/Lobotomy-Labs/lobotomy-stack) | One clone, every part — separate repos, visible folders | in progress |
| 2026-12-18 | [oldpy-rs](https://github.com/Lobotomy-Labs/oldpy-rs) | Lobotomy Labs oldpy Rust parity | [v0.1.0](https://github.com/Lobotomy-Labs/oldpy-rs/releases/latest) |
| 2026-12-18 | [platform-dev-rs](https://github.com/Lobotomy-Labs/platform-dev-rs) | Platform development tools for Lobotomy Labs across Android, Apple, Windows, Linux | [v0.4.1](https://github.com/Lobotomy-Labs/platform-dev-rs/releases/latest) |
| 2026-12-18 | [port-rs](https://github.com/Lobotomy-Labs/port-rs) | - | [v0.2.0](https://github.com/Lobotomy-Labs/port-rs/releases/latest) |
| 2026-12-18 | [powerkit-android](https://github.com/Lobotomy-Labs/powerkit-android) | Powerkit Android plugin for Lobotomy Labs | [v0.1.0](https://github.com/Lobotomy-Labs/powerkit-android/releases/latest) |
| 2026-12-18 | [powerkit](https://github.com/Lobotomy-Labs/powerkit) | Rust toolkit for the Lobotomy stack — profiles, skills, local models, knowledge compression, token… | in progress |
| 2026-12-18 | [researcher-loop-rs](https://github.com/Lobotomy-Labs/researcher-loop-rs) | Free research worker: nine keyless sources and open science APIs, free LLM planning, cited digests… | [v0.1.0](https://github.com/Lobotomy-Labs/researcher-loop-rs/releases/latest) |
| 2026-12-18 | [secure-tree-rs](https://github.com/Lobotomy-Labs/secure-tree-rs) | Secure Tree backup and restore tool for Lobotomy Labs | [v0.1.0](https://github.com/Lobotomy-Labs/secure-tree-rs/releases/latest) |
| 2026-12-18 | [token-spend-rs](https://github.com/Lobotomy-Labs/token-spend-rs) | Token cost and spending analysis for Lobotomy Labs: multi-source scan, in-depth report, savings, burn… | [v0.1.0](https://github.com/Lobotomy-Labs/token-spend-rs/releases/latest) |
| 2026-12-18 | [triad-forge-rs](https://github.com/Lobotomy-Labs/triad-forge-rs) | Lobotomy Labs security testing CLI (triad-forge) | [v0.1.0](https://github.com/Lobotomy-Labs/triad-forge-rs/releases/latest) |
| 2026-12-18 | [tui-rs](https://github.com/Lobotomy-Labs/tui-rs) | Ratatui terminal front-end for the Lobotomy Labs CLI: streaming chat, markdown, tool cards, @file… | [v0.1.0](https://github.com/Lobotomy-Labs/tui-rs/releases/latest) |
| 2026-12-19 | [backup-rs](https://github.com/Lobotomy-Labs/backup-rs) | Back up, verify and restore Lobotomy profiles without copying secrets | [v0.1.0](https://github.com/Lobotomy-Labs/backup-rs/releases/latest) |
| 2026-12-19 | [community-build-rs](https://github.com/Lobotomy-Labs/community-build-rs) | Community release loop for the Lobotomy stack | in progress |
| 2026-12-19 | [context-meter-rs](https://github.com/Lobotomy-Labs/context-meter-rs) | Estimate Lobotomy chat context usage by kind and rank tool results to compact first | [v0.1.0](https://github.com/Lobotomy-Labs/context-meter-rs/releases/latest) |
| 2026-12-19 | [dag-run-rs](https://github.com/Lobotomy-Labs/dag-run-rs) | DAG node runs for Lobotomy Labs Agent | in progress |
| 2026-12-19 | [gateway-trust-rs](https://github.com/Lobotomy-Labs/gateway-trust-rs) | Trust-on-first-use TLS pinning for Lobotomy Labs gateways and credential hygiene audit | [v0.1.0](https://github.com/Lobotomy-Labs/gateway-trust-rs/releases/latest) |
| 2026-12-19 | [lane-router-rs](https://github.com/Lobotomy-Labs/lane-router-rs) | - | in progress |
| 2026-12-19 | [nedo-strix-rs](https://github.com/Lobotomy-Labs/nedo-strix-rs) | Lobotomy Labs stack part packaging NeDO GPU cloth solver (Apache-2.0) | in progress |
| 2026-12-19 | [parity-rs](https://github.com/Lobotomy-Labs/parity-rs) | Standing parity agent group for every Lobotomy version: capability snapshot, parity matrix… | in progress |
| 2026-12-19 | [skill-review-rs](https://github.com/Lobotomy-Labs/skill-review-rs) | Review, approve exact skill revisions, roll back and protect Lobotomy Labs skills | [v0.1.1](https://github.com/Lobotomy-Labs/skill-review-rs/releases/latest) |
| 2026-12-19 | [skill-router-rs](https://github.com/Lobotomy-Labs/skill-router-rs) | Skill router for Lobotomy Labs: index the shared skill library and route tasks to expert skills | in progress |
| 2026-12-19 | [verified-core-rs](https://github.com/Lobotomy-Labs/verified-core-rs) |  | in progress |
| 2026-12-20 | [artcraft-stitch-rs](https://github.com/Lobotomy-Labs/artcraft-stitch-rs) | ArtCraft Stitch – Lobotomy Labs tool for stitching AI‑generated parts into videos | in progress |
| 2026-12-20 | [limbs-rs](https://github.com/Lobotomy-Labs/limbs-rs) | Many-limb shape planner for Lobotomy Labs | in progress |
| 2026-12-21 | [license-guard-rs-lobotomy](https://github.com/Lobotomy-Labs/license-guard-rs-lobotomy) | - | in progress |
| 2026-12-21 | [lobotomy-license-guard-rs](https://github.com/Lobotomy-Labs/lobotomy-license-guard-rs) | - | in progress |
| 2026-12-24 | [Lobotomy-Labs](https://github.com/Lobotomy-Labs/Lobotomy-Labs) | Lobotomy Labs — open-source agent stack | in progress |
<!-- news:end -->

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

<img src="docs/stack.svg" width="1200" alt="How the Lobotomy stack fits together: clients talk to the Lobotomy gateway; every part is its own Rust repo, pinned by lobotomy-stack">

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
