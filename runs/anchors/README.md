# Anchor family runs

Real runs kept as evidence that each scenario family in
[`anchor_coverage.csv`](../../anchor_coverage.csv) reproduces: the roadmap asks for at
least three independent clean runs per family. Each family's other runs are in
`runs/smoke/` and `runs/calibration/`; `anchor_coverage.csv` lists all three.

All runs: 2026-11-03 (UTC), Windows 11 + WSL2 Ubuntu 24.04 + Docker Desktop (Docker
29.9.2), the `wifi7-env` image built from `docker/Dockerfile` (hostap `43ee60e1`,
wireless-next `21b4248b`), run through `explorer.runner.run_test()`, one fresh UML guest
per run. Full details are in each `manifest.json`. All six passed in hostap.

| Run ID | Family | Test |
|---|---|---|
| `1793694450` | F02 | `eht_mld_sae_ext_two_links` |
| `1793694455` | F02 | `eht_mld_sae_ext_two_links` |
| `1793694461` | F08 | `eht_mld_ptk_rekey` |
| `1793694467` | F09 | `eht_mld_gtk_rekey` |
| `1793694474` | F06 | `eht_mld_link_removal` |
| `1793694480` | F06 | `eht_mld_link_removal` |

For every family, the behavior signatures (`BehaviorRecord.signature()`) of its three
runs are identical; `tests/test_anchor_coverage.py` checks this. For F08 and F09 that
includes a run on an Intel Mac (`runs/calibration/`) and two on Windows + WSL2. In F06,
the three GTK rekeys and the disconnect after the last link's removal (see
`runs/smoke/README.md`) reproduced in all three runs.

## Client beacon protection on (current evidence)

Added 2026-11-05. The runs above leave the client's `beacon_prot` unset, which breaks
`SEC.EHT_BEACON_PROT`, so `anchor_coverage.csv` now lists runs of our `_client_bp` wrappers
(`docker/test_eht_client_bp.py`): each family's first run is in `runs/smoke/`, the other two
here. `tests/test_anchor_coverage.py` checks that the logs show the setting and the key.

All on one Intel Mac (macOS 15.8.1, Docker 27.4, image `sha256:d2309acc…`, hostap `43ee60e1`),
one fresh UML guest per run, so these no longer span Mac and Windows. Each manifest has
`repo_docker_dir_modified: true`, because the wrapper wasn't committed yet when they ran.

| Family | Test | Run IDs |
|---|---|---|
| F02 | `eht_mld_sae_ext_two_links_client_bp` | `1793897968`, `1793898029` |
| F08 | `eht_mld_ptk_rekey_client_bp` | `1793897981`, `1793898055` |
| F09 | `eht_mld_gtk_rekey_client_bp` | `1793897995`, `1793898073` |
| F06 | `eht_mld_link_removal_client_bp` | `1793898008`, `1793898088` |

## Reruns on the frozen versions (#116)

Added 2026-11-29. The runs above can't count as "on the frozen versions" for the final
verification (`final_verification.csv`): they ran with `docker/` modified, so their harness
isn't known. These 12 ran after the #114 freeze (`checkpoint3-freeze`), from commit `9dc3628`
with `docker/` unmodified, so their harness is the frozen one (`5c0fe724…`), on the pinned
hostap and kernel commits. One Intel Mac (macOS 15.8.1, Docker 27.4, image
`sha256:6823a260…`), `docker/run-test.sh`, one fresh UML guest per run, 2026-11-29
19:21–19:23 UTC. All 12 passed, and each run's behavior signature is identical to its
family's runs above.

| Family | Test | Run IDs |
|---|---|---|
| F02 | `eht_mld_sae_ext_two_links_client_bp` | `1795980065`, `1795980078`, `1795980087` |
| F08 | `eht_mld_ptk_rekey_client_bp` | `1795980095`, `1795980104`, `1795980112` |
| F09 | `eht_mld_gtk_rekey_client_bp` | `1795980121`, `1795980130`, `1795980138` |
| F06 | `eht_mld_link_removal_client_bp` | `1795980147`, `1795980155`, `1795980164` |

`anchor_coverage.csv` lists all six runs per family; `final_verification.csv` shows which three are on the frozen versions.
