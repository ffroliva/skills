---
type: Knowledge
title: Parallel agents on features
description: Headless coding agents building independent features, one box each or one box between them.
tags: [sbx, use-case, agents]
status: stable
date: 2026-11-05
state: measured
trust: trusted
source: https://github.com/ffroliva/sbx-team-kit/blob/b25e1d28a135bcc2d6f643b3b95f129bc53008b1/bench/README.md#L145
---

# Parallel agents on features

Three features on a Java 25, Spring Boot service, [two rounds each](https://github.com/ffroliva/sbx-team-kit/blob/b25e1d28a135bcc2d6f643b3b95f129bc53008b1/bench/README.md#L145):

| | 3 boxes, 4 CPU / 4 GB | 1 box, 12 CPU / 12 GB, 3 worktrees |
|---|---|---|
| Agent wall | 140 s, 144 s | 137 s, 130 s |
| Token cost | $0.53, $0.54 | $0.41, $0.38 |
| Merged, full verify | 3/3, 3/3 | 3/3, 3/3 |

Separate boxes buy isolation, not speed: a blast radius, a policy and limits per agent. One box shares `~/.m2` safely,
because locks work on one kernel. Agent time is mostly model time.

**Steps:** `sbx create --clone --cpus 4 --memory 4g claude <repo>`, `claude -p` through `sbx exec`, `git fetch
sandbox-<name>` the moment an agent exits, merge on the host, run the real build there.

**Runner:** [parallel_features.py](https://github.com/ffroliva/sbx-team-kit/blob/b25e1d28a135bcc2d6f643b3b95f129bc53008b1/bench/parallel_features.py), and an
[orchestrator proof of concept](https://github.com/ffroliva/sbx-team-kit/blob/b25e1d28a135bcc2d6f643b3b95f129bc53008b1/orchestrator/README.md) with a single-writer host inbox, one run.

**Cloud:** no host workspace. Each worker clones, then pushes a scratch branch with the proxy-held token.
[One run](https://github.com/ffroliva/sbx-team-kit/blob/b25e1d28a135bcc2d6f643b3b95f129bc53008b1/bench/README.md#L97).

**Pitfalls:** one worker named a commit that does not exist, so trust git refs, not prose. A
[stopped box serves no remote](../pitfalls/lifecycle-billing.md). Files must be independent, or merges conflict.

## Agent hooks and settings in a box

The box sees no host file, so an agent's host-side hooks and settings (`~/.codex/hooks.json`, `config.toml`) never
reach the agent in the box: a guard that blocks a command on the host does not run there. Install it inside, after
`create`. Measured with the `codex` agent, 2026-12-08, sbx 0.54.0 and 0.55.0, one box each:

| Fact | Consequence |
|---|---|
| No `node`; `/usr/bin/python3` is Python 3.14.10; `codex-cli` 0.174.0; Debian (Docker Hardened Images); `HOME=/home/agent`, `CODEX_HOME=/home/agent/.codex` | a Node hook needs a Python port, or a kit that adds Node |
| Codex runs a user hook only once it is trusted by a hash that Codex computes itself | read the hash inside the box from `codex app-server` (`initialize`, `initialized`, then `hooks/list`), write `[hooks.state.'<key>'] trusted_hash` into the box's `config.toml`, and read `hooks/list` again: trusted and enabled. A hash from the host never carries over. About 2 s; a second run in the same box changes nothing |
| `sbx exec NAME cmd args` passes each argument unchanged: quotes, backslashes, newlines, and `$HOME` unexpanded | send a script and its input as arguments (`python3 -c SCRIPT INPUT`) when the caller closes stdin |
| `sbx rm NAME` with no terminal asks for confirmation and exits 1, leaving the box | `sbx rm -f NAME` in scripts |

End to end, one run on sbx 0.54.0: with the hook installed and trusted this way, Codex in the box refused a
command the hook denies and ran a clean one; in a box without it, the same command ran. Fail closed: if the
install does not report the hook trusted and enabled, remove the box and start no agent.
