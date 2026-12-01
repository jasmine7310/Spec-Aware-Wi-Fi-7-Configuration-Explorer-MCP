# Fresh-clone walk-through (#117)

On 2026-11-30, Michelle followed only [`README.md`](../README.md) from a fresh clone on an Intel Mac,
end to end: setup, the image build, then the three "Try it" prompts over MCP in a new
Claude Code session opened in the clone. Jasmine checked the README on Windows/WSL2 on
2026-11-24 ([`plan.md`](plan.md), #117 row); this covers the macOS side.

## Machine

| | |
|---|---|
| Machine | Intel Core i5-1030NG7 (x86_64, 4 cores / 8 threads), 8 GB RAM |
| OS | macOS 15.8.1 (24H32) |
| Docker | Docker Desktop, engine 27.4.0; 6 CPUs, ~5.2 GB memory |
| Python | `python3` is 3.14.4 (python.org build); the README asks for 3.11 or newer |
| Agent | Claude Code (desktop app), session opened in the clone |
| Clone | a new folder next to the working repo, `main` at `32bf062` (after PR #128) |

## Steps

| README step | Time | Result |
|---|---|---|
| 1. Clone | 25 s | OK |
| 2. `python3 -m venv .venv` | 15 s | OK |
| 2. `pip install -e ".[dev]"` | 57 s | OK (pip's download cache was likely warm) |
| 2. `pytest -q` | 7 min 58 s | 1273 passed, 10 skipped, 1 warning (picire's `pkg_resources` deprecation) |
| 3. `scripts/build-env.sh --fresh` | 15 min 5 s (build 874 s) | `smoke test: eht_mld_sae_two_links PASS`; hostap 43ee60e1, kernel 21b4248b |
| 5. MCP server | | OK: approved `wifi7-explorer`; the tools listed |
| Try it 1: `why_pruned` | seconds | OK, as the README describes; `permitted_alternatives` followed |
| Try it 2: 3-candidate campaign | ~1.5 min | Plan `seed7-b3-fresh-fde71513`: 4,608 assignments, 3,456 pruned at P1, 864 executable. All 3 `ACCEPTED`, no retries. 2 booted (1796105614, 1796105678); c01 was a cache hit on the held-out campaign's committed run 1795691871 (the README says this can happen) |
| Try it 3: `replay_contrast("c1")` | ~2 min | `REPRODUCED`: 3 fresh runs per side, no cache hits, same facts as committed. Baseline 1796106394, …420, …439 (reason 15 ×4); minimal 1796106460, …479, …500 (reason 3, locally generated) |
| Cleanup | | `rm -rf campaigns/readme-trial && git checkout -- pruning_counts.json`; the clone is clean again |

The image was built with `--fresh` (no Docker cache, base image pulled again), so the build
time is a clean build's. The README's plain `scripts/build-env.sh` reuses the cache. The
run IDs above are git-ignored trials in the clone's `runs/hwsim-logs/`, not evidence.

## Problems hit, and fixes

- Docker Desktop wasn't running at first. Starting it was enough; the README's
  troubleshooting table already covers this.
- Three of the README's time estimates were off on this machine, so they now give the
  measured times:
  - Unit tests: "a few minutes" → ~8 min.
  - First build on an Intel Mac: "up to ~45 min" → about 15 min (also in
    `scripts/build-env.sh`'s comment). The 45 min was an estimate from before anyone timed a
    build from scratch on a Mac.
  - The c1 replay: "about a minute" → about 2 minutes.

Nothing else needed changing: every command and prompt worked as written.
