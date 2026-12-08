# Fork inventory and proposed plan

Row: R-agent-zero-01
Repo: cryptonomicsed-byte/agent-zero
Checked: 2026-12-08
Status: written for Bino to approve. This pull request does not tick the row and does not merge anything.

## What this fork is

This is a fork of [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero). Agent Zero is an open-source AI agent that runs in its own Linux workspace (terminal, browser, and desktop apps), with a web screen on top.

The starter card said "no code language". That is out of date. On this date GitHub reports real code, mostly Python, then JavaScript and HTML.

| Language | Bytes on GitHub |
| --- | ---: |
| Python | 7,050,328 |
| JavaScript | 2,091,594 |
| HTML | 1,712,679 |
| CSS | 183,022 |
| Shell | 28,615 |
| Dockerfile | 2,212 |

A shallow copy of `main` at `a6e41ca` (2026-11-20) has 3,368 files, not counting git history. The largest groups are 984 Python files, 725 Markdown files, and 689 JavaScript files.

The root holds the agent entry (`agent.py`), the web UI (`webui`), tests, prompts, skills, Docker files, and `requirements.txt` (75 lines).

## Branches

`main` on this fork matches upstream `main`: both are `a6e41ca`.

These branches match upstream at the same commits: `development`, `ready`, `testing`, and `codex/plugin-a0-version-compatibility`.

`v3` does not match. This fork's `v3` is `58df763` (2026-12-01). Upstream `v3` is `5a501ae` (2026-12-08), 83 commits ahead of this fork. This plan does not bring those 83 commits in. The row does not ask for that.

There is no open or closed pull request on this fork besides the one that adds this document. Issues are turned off.

## Proposed plan

1. Treat the "no code language" label as wrong. This fork is a Python and web-UI project.
2. Leave `main` where it is until Bino picks a tracking branch. Do not merge `v3` into `main` as part of this row.
3. After Bino approves this document, the next decision is only this: stay a tracking fork of upstream, or name one specific change this fork should own. No product code until that choice is written down.
4. If the choice is "catch up", catch up `v3` to upstream `v3` in its own pull request, with a review, and still do not merge it from this row.
5. Keep house rules: no secrets in the repo, no service restarts, no deploys, and no tick of R-agent-zero-01 until Bino approves this plan.

## Evidence

- GitHub languages API for cryptonomicsed-byte/agent-zero, 2026-12-08.
- Commit `a6e41ca` on fork `main` and upstream `main`.
- Compare of fork `v3` to upstream `v3`: upstream is 83 commits ahead, this fork has no unique commits on `v3`.
- File counts from a depth-1 checkout of fork `main`.
