# Hermes in Rust

An open-source, Rust-only agent stack around the Hermes gateway — every part its own repo, its own release and installer.

- **Client** — [Hermes-Agent-Rs](https://github.com/hunterlaidlawwork/Hermes-Agent-Rs): one egui desktop + Android app for the gateway (chats, agents, skills, terminal, stack tools).
- **Toolkit** — [hermes-powerkit](https://github.com/hunterlaidlawwork/hermes-powerkit): profiles, skills, local models, token switch, hub + egui app.
- **Umbrella** — [hermes-stack](https://github.com/hunterlaidlawwork/hermes-stack): submodules, `stack.json` manifest, `stack-sync`, `HOW-IT-WORKS`.
- **Terminal** — [hermes-tui-rs](https://github.com/hunterlaidlawwork/hermes-tui-rs): ratatui front-end, streaming chat, tool cards, session resume.
- **Local models** — [littlebit-hermes-rs](https://github.com/hunterlaidlawwork/littlebit-hermes-rs): tiny models distilled from your own skills, served locally.
- **Multi-agent** — [lobby-multiplayer-rs](https://github.com/hunterlaidlawwork/lobby-multiplayer-rs) + [lobby-hub-rs](https://github.com/hunterlaidlawwork/lobby-hub-rs): parallel bots on one board, group asks from phone or desktop.
- **Free models** — [free-council-rs](https://github.com/hunterlaidlawwork/free-council-rs): councils across free LLM seats.
- **Security-minded tools** — [host-exec-rs](https://github.com/hunterlaidlawwork/host-exec-rs) (token-gated loopback bridge for host commands: argv allowlist, path jail, receipts), [license-guard-rs](https://github.com/hunterlaidlawwork/license-guard-rs) (permissive-only licence policy), [audit-agent-rs](https://github.com/hunterlaidlawwork/audit-agent-rs) (build gates, secrets, docs, stack contracts).

## Start here

1. [hermes-stack](https://github.com/hunterlaidlawwork/hermes-stack) — what the parts are and how they fit.
2. [hermes-powerkit](https://github.com/hunterlaidlawwork/hermes-powerkit) — the installable toolkit.
3. [Hermes-Agent-Rs](https://github.com/hunterlaidlawwork/Hermes-Agent-Rs) — the desktop + Android client.

```sh
git clone https://github.com/hunterlaidlawwork/hermes-stack
cd hermes-stack
./install.sh            # submodules, stack-sync, powerkit install
./install.sh --list     # per-part install commands in manifest order
```

## Other parts

[platform-dev-rs](https://github.com/hunterlaidlawwork/platform-dev-rs) · [researcher-loop-rs](https://github.com/hunterlaidlawwork/researcher-loop-rs) · [powerkit-android](https://github.com/hunterlaidlawwork/powerkit-android) · [imgrid-rs](https://github.com/hunterlaidlawwork/imgrid-rs) · [bot-avatars-rs](https://github.com/hunterlaidlawwork/bot-avatars-rs) · [claude-ref-rs](https://github.com/hunterlaidlawwork/claude-ref-rs) · [claude-code-rs](https://github.com/hunterlaidlawwork/claude-code-rs) · [craft-bridge-rs](https://github.com/hunterlaidlawwork/craft-bridge-rs)

## Licence

Permissive: MIT (Hermes stack parts) — MIT OR Apache-2.0 for the newer parts. Use them for your whole stack.
