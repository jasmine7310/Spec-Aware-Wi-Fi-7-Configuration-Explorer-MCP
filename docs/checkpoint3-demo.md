# Checkpoint 3 demo

How to run the Checkpoint 3 demo (#118). It runs in a **Claude Code session that talks to
our MCP server** (`wifi7-explorer`), in the order the roadmap asks for:

> malformed candidate → rule-invalid candidate → passes modeled rules but unsupported by the
> chosen version → accepted candidate → bounded constrained search → minimized reproducible
> contrast. Show exact source for a violated rule, plus honest limits of the formalized
> subset and evidence for all claimed outcomes.

Every expected result below was checked on 2026-12-01 against `main` at `b22b270`, on
Windows 11 + WSL2 with Docker Desktop, by calling the real server over stdio (the way
Claude Code starts it from `.mcp.json`) with the same tool calls and JSON. The run IDs in
this page are from that check: trials in the git-ignored `runs/hwsim-logs/`, not evidence.
Your run IDs will differ; the statuses and facts shouldn't.

| Roadmap item | Step |
|---|---|
| Malformed candidate | 2 |
| Rule-invalid candidate, with the rule's exact source | 3 |
| Passes modeled rules but unsupported by the chosen version | 4 |
| Accepted candidate | 5 |
| Bounded constrained search | 6 |
| Minimized reproducible contrast | 7 |
| Honest limits, evidence for every claimed outcome | 8 |

## Part 1: Setup

Follow [`README.md`](../README.md) steps 1–5 once: clone, `.venv`, `scripts/build-env.sh`,
and Claude Code connected to `wifi7-explorer` (on Windows, `WIFI7_MCP_LAUNCHER=wsl.exe` and
the session opened on the WSL repo folder).

## Part 2: Pre-check, just before presenting

1. **Start Docker Desktop** and wait until it's running. Steps 5–7 boot guests; without
   Docker they fail with "Docker isn't running; start Docker Desktop".
2. In the repo (WSL on Windows):

   ```bash
   git pull
   scripts/build-env.sh                       # seconds when cached; ends with the smoke test PASS
   .venv/bin/python scripts/freeze_versions.py --check   # "frozen versions hold"
   .venv/bin/pytest -q                        # ~5 min (WSL2) to ~8 min (Intel Mac)
   git status --short                         # nothing: no leftover campaigns/ trial folder
   ```

3. Open a **new** Claude Code session on the repo and ask *"List the wifi7-explorer MCP
   tools"*: 15 tools, from `get_model` to `get_campaign`.

## Part 3: The demo script

Do the whole demo in **one** session, so the transcript is one record. Paste the JSON as
given; the wording around it can change. Guests boot only in steps 5–7 (about 4 minutes
together on WSL2).

### Step 1: What the explorer covers

*"Use get_model and summarize the stages, the rules and the pinned versions."*

Expect P0, P1, P2, P3, the campaign and P4 (contrasts) all implemented. P1 is "a modeled
subset, not full 802.11be": 10 security/setting rules, 9 action-order rules and 3 open
questions. Pinned: hostap `43ee60e1`, kernel `21b4248b`. hostap's own MLD tests show up as
`SPEC_RULE_VIOLATION` (`SEC.EHT_BEACON_PROT`) and our `_client_bp` wrappers as
`PASSES_MODELED_RULES`. 11 admitted dimensions.

### Step 2: Malformed candidate (P0)

*"Validate this candidate:"*

```json
{"config": {"ap": {"links": [{"link_id": "0", "channel": 1, "akms": ["SAE-EXT-KEY"]}, {"link_id": 1, "channel": 6, "akms": ["SAE-EXT-KEY"]}]}, "sta": {"akms": ["SAE-EXT-KEY"]}}, "actions": [{"action": "associate"}]}
```

Expect `MALFORMED` at P0: `P0.TYPE_ERROR`, "config.ap.links[0].link_id must be an integer".
The rules aren't checked: the input doesn't fit the model (P0 never coerces `"0"` to `0`).

### Step 3: Rule-invalid candidate (P1), with the rule's exact source

*"Validate this candidate, then explain the rule it breaks:"*

```json
{"config": {"ap": {"links": [{"link_id": 0, "channel": 1, "akms": ["SAE-EXT-KEY"]}, {"link_id": 1, "channel": 6, "akms": ["SAE-EXT-KEY"]}]}, "sta": {"akms": ["SAE-EXT-KEY"], "beacon_protection": false}}, "actions": [{"action": "associate"}]}
```

Expect `SPEC_RULE_VIOLATION` at P1, one finding: `SEC.EHT_BEACON_PROT`, "beacon protection
is off on an EHT client that uses RSN". `explain_rule` gives the exact source:

- **IEEE 802.11be-2024 §12.12.9 "Security constraints for EHT", PDF 446 (printed 445), a
  "shall"**: EHT APs and EHT non-AP STAs that use RSN must have beacon protection enabled.
- Supporting: §9.4.2.25 Table 9-192 bit 84 (PDF 209, unclassified), WFA WPA3 guide Table 4
  (p. 12, guidance: Enabled is MAND for EHT), and hostap's `test_eht.py:694, 767-773`.
- Who checked each citation, and when (Michelle in the PDF on 2026-10-31, re-read for the
  #64 audit).

Point out the note: most of hostap's own MLD tests leave the client's beacon protection
off, so they break this rule; our anchor families use `_client_bp` wrappers instead.

### Step 4: Passes the modeled rules, but the pinned version can't run it (P2)

*"Validate this candidate. If it's pruned, why?"*

```json
{"config": {"ap": {"links": [{"link_id": 0, "channel": 1, "akms": ["SAE-EXT-KEY"]}, {"link_id": 1, "channel": 6, "akms": ["SAE-EXT-KEY"]}]}, "sta": {"akms": ["SAE-EXT-KEY"]}}, "actions": [{"action": "associate"}, {"action": "link_remove", "link_id": 1, "count": 4}, {"action": "disable_enable_mld", "command": "DISABLE_MLD"}, {"action": "sta_disconnect_reconnect", "command": "DISCONNECT"}, {"action": "disable_enable_mld", "command": "ENABLE_MLD"}, {"action": "sta_disconnect_reconnect", "command": "RECONNECT"}]}
```

Expect `PASSES_MODELED_RULES` (no rule objects), then P2 `UNSUPPORTED_IMPLEMENTATION`,
limit `P2.DISABLE_MLD_AFTER_LINK_REMOVE`: hostapd's `DISABLE_MLD` fails on the link
`LINK_REMOVE` already disabled (`hostapd/ctrl_iface.c:3670-3708`,
`src/ap/hostapd.c:3744-3757`). It cites four recorded refusals from the first campaign,
`1794557044`, `1794557059`, `1794557071`, `1794557082`. `why_pruned` says it's pruned at P2:
an implementation limit with recorded refusals, **not a Wi-Fi rule**. P2 never infers this
status from missing evidence; it needs a committed refusal.

### Step 5: Accepted candidate (P3), in a fresh guest

*"Validate this candidate, then run it."*

```json
{"config": {"ap": {"links": [{"link_id": 0, "channel": 1, "akms": ["SAE-EXT-KEY"], "pairwise_cipher": "GCMP-256"}, {"link_id": 1, "channel": 6, "akms": ["SAE-EXT-KEY"], "pairwise_cipher": "GCMP-256"}], "gtk_rekey_interval_s": 5}, "sta": {"akms": ["SAE-EXT-KEY"]}}, "actions": [{"action": "associate"}]}
```

`validate_candidate`: `PASSES_MODELED_RULES`, P2 `UNRESOLVED` with
`all_values_evidenced: true`: no committed run has this exact combination, but every value
has a passing run (each listed by ID), so it's a support probe. `run_candidate` boots a
fresh guest (20–40 s) and returns **`ACCEPTED`** (checked as run `1796151236`): the client
associates on both links (valid/active links `0x3`), negotiates SAE-EXT-KEY with
**GCMP-256**, completes 2 GTK rekeys, and passes traffic on links 0 and 1 after the last
one; the run ends with the test's own local disconnect (reason 3).

### Step 6: Bounded constrained search

*"Plan a campaign with seed 5, budget 3 and build_on_runs false, then run it with
campaign_id demo-trial."*

`plan_campaign` (about 12 s, nothing boots) shows the funnel before anything runs:
**4608 assignments enumerated → 4608 pass P0 → 1152 pass P1** (3456 rejected:
`SEC.SAE_PWE_NEEDS_SAE` 2560, `SEC.MLD_CLIENT_COMMON_AKM` 2304, `SEC.SAE_H2E_ONLY_NEEDS_STA_H2E`
128; a candidate can break several) **→ 864 executable after P2** (288
`UNSUPPORTED_IMPLEMENTATION`, step 4's limit) **→ 3 planned** (14 more cut by the budget).
Plan ID `seed5-b3-fresh-7bb100a2`; the three candidates mix OWE and SAE-EXT-KEY, both
ciphers, rekeys, `link_remove`, `indicate_disabled` and `disable_enable_mld`.

`run_campaign` runs them: **3/3 `ACCEPTED`, 3 guest boots, 0 cache hits** (52 s). A
candidate that already ran under the same versions would come back from the cache without
booting; that's expected.

Then show the committed evidence: *"Show the campaign heldout-seed2-2026-11-26."* It's the
held-out campaign (#114), planned and run after the `checkpoint3-freeze` tag: 13/13
`ACCEPTED`, 13 boots, 0 cache hits, 10 distinct signatures, 74 pairs with a fact difference
at any distance, and `guest_boots_avoided_by_pruning: 3744`.

**After the demo**, remove the trial (it isn't evidence, and it makes coverage tests fail):

```bash
rm -rf campaigns/demo-trial && git checkout -- pruning_counts.json
```

### Step 7: Minimized reproducible contrast

*"List the contrasts, show me c1, then replay it."*

- `list_contrasts`: 9 contrasts found among accepted runs one input apart (8 reproduced
  3/3; `x0734551bea`, from a held-out run, has one run on that side), and the three
  minimized ones, c1–c3, all `MINIMIZED`.
- `get_contrast("c1")`: two accepted candidates 8 inputs apart; minimization (Picire, each
  probe through P0, P1 and P2 first) reduced them to **one** change,
  `config.ap.ptk_rekey_interval_s: 5 → null`. With a 5 s PTK rekey after `link_remove`, the
  AP disconnects the client with **reason 15** (4-way handshake timeout); without it, the
  run ends with only the local reason 3. Probes that broke a rule stopped at P1 without
  booting (`INVALID`).
- `replay_contrast("c1")`: 6 fresh guests (~100 s), no cache hits. Expect **`REPRODUCED`**
  and `same_facts_as_committed: true`: every baseline run gets reason 15 from the AP (four
  times per run, each with its log line), every minimal run ends with only reason 3. Checked
  as `1796151267`, `…285`, `…301` (baseline) and `1796151318`, `…332`, `…348` (minimal).

### Step 8: Honest limits and the evidence (files, or ask Claude to read them)

**Evidence for every claimed outcome:**

| Claim | File |
|---|---|
| Frozen versions (rules, model, harness, pins, pipeline code) | `freeze.json`, tag `checkpoint3-freeze` |
| Held-out funnel through signatures and contrasts | `campaigns/heldout-seed2-2026-11-26/` (`pruning_counts.json`) |
| Boots avoided, checker time, suite and audit numbers | `metrics.json` (#115) |
| 3+ frozen runs per anchor family; c1–c3 3/3 per side | `final_verification.csv` (#116) |
| What each contrast means, with log lines | `contrasts/README.md` |
| Every rule's citations and who checked them | `rules.yaml`, `spec_coverage.csv` |
| Where a rule could prune too much or too little | `docs/rule-audit.md` (#109) |

**Limits of the formalized subset** (say these out loud):

- **A subset, not 802.11be.** 11 admitted dimensions (24 values), 10 security/setting rules,
  9 action-order rules and 3 open questions (`SPEC_UNDETERMINED`). "Passes the modeled
  rules" never means compliant.
- **One fixed layout.** Two AP links on 2.4 GHz channels 1 and 6. In the campaign space,
  PMF (required) and beacon protection are fixed, and the client's PMF is always required.
- **WFA per-mode tables aren't coded** (audit F9, F13): a CCMP-only AP is admitted though
  the guide makes GCMP-256 MAND for EHT. c1 was rerun with GCMP-256 and behaves the same; c2
  and c3 only ran on CCMP-only APs.
- **P2 is basic.** `SUPPORTED` only for an exact tested combination; one recorded
  implementation limit (step 4).
- **Observed, not specified.** `indicate_disabled` is hostapd's static test option, not the
  standard's TTLM procedure; ML probe and BTM aren't calibrated yet (`UNKNOWN`).
- **Counts include a config echo.** Distinct signatures count `station_status`, which
  echoes the configured cipher and AKM (`metrics.json` gives the counts without it).
- **Simulation, one version.** mac80211_hwsim in a UML guest at one hostap commit, not
  hardware. 7 spec rows from #75 (none a rule) still wait for a person's check.

## Part 4: Save the transcript

Export the session's transcript and save it as `docs/checkpoint3-transcript.md`, like
`docs/demo-transcript.md`: prompts, replies and every MCP call verbatim, with a header
naming the date, commit, machine and anything that went differently. Then remove the trial
campaign (step 6) and check `git status` is clean apart from the transcript.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Docker isn't running; start Docker Desktop" (steps 5–7) | Start Docker Desktop, wait until it's up (on WSL2, `docker info` answers), retry. |
| `wifi7-explorer` failed to connect | Open the session on the WSL repo folder; check `WIFI7_MCP_LAUNCHER` is `wsl.exe` and the app was restarted after `setx`. |
| "campaigns/demo-trial already exists" | A trial from an earlier rehearsal: remove it (step 6), or pick another `campaign_id`. |
| Coverage or metrics tests fail after the demo | The trial campaign is still there: remove it (step 6). |
| Step 5 says P2 `SUPPORTED`, or a campaign candidate is a cache hit | Someone committed a run of that exact candidate since this page was checked; the result is still valid. |
| The P2 counts in step 6 (`supported`, `probe`) differ | They grow as runs are committed. 4608, 1152 and 864 only change if the rules or model change, which the freeze forbids. |
