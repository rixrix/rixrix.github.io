---
title: 'I built a KeePass-compatible password manager in a 12-hour AI-assisted marathon'
date: 2026-12-05 20:05:49 +1300
show_time: true
category: Field notes
tags: ['keepass', 'password-manager', 'kdbx', 'rust', 'ai', 'claude', 'fable', 'subagent', 'agenticflox', 'sdd', 'weekend', 'offline-first', 'local-first']
description: ''
source_issue: 11
---

There are just too many cybersecurity incidents lately. The FBI gets hacked, online password managers get breached, and it makes you wonder where your secrets really live.

So I decided: why not create a KeePass-compatible password manager of my own, using [Rust](https://rust-lang.org/) and [GPUI](https://gpui.rs/)?

That became [OxideVault](https://github.com/rixrix/oxidevault) https://github.com/rixrix/oxidevault. Your vault is a file on your own machine. No online account, no built-in cloud sync, no telemetry.

I still have a few months left on my current subscriptions. Once I've migrated all my stuff to OxideVault, I might just cancel them.

## The marathon

I had a 12-hour marathon of AI-assisted coding with Claude Fable and various subagents, spec-driven using my own [AgenticFlowX](https://agenticflowx.github.io/) https://agenticflowx.github.io/. Specs came first, the agents built against them, and every change had to pass tests and lint checks.

## What it does

- Opens and creates KDBX vaults, with a password, a key file or both
- Groups, tags, attachments, history, one-time codes and a password generator
- Imports from Bitwarden, 1Password, LastPass and CSV
- Opens a vault read-only if it can't show that a save would keep everything
- Verifies every save and keeps an encrypted backup of the previous one

Compatibility is tested in both directions against KeePassXC.

## A word of caution

It's early days. OxideVault targets macOS and has not had an independent security audit. Try it on a copy of your vault, and keep a backup.

It's open source under the MIT licence: [github.com/rixrix/oxidevault](https://github.com/rixrix/oxidevault)

<img width="1232" height="865" alt="vault-view" src="https://github.com/user-attachments/assets/a6943deb-72c1-4d6d-9062-cca3359a6bdd" />
