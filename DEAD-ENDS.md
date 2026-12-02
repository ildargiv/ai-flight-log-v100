# DEAD ENDS — already proven not to work on a Tesla V100 32 GB (do not repeat)

Each row: **verbatim symptom → why → what to do instead**. The symptom is the exact line you see in
the log, so it can be found by search. Source: the journal, links at the end.

Scope: **32 GB** cards. The 16 GB line has its own catalogue in
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).

## Hardware and driver

| Symptom | Diagnosis | Do instead |
|---|---|---|
| `nvidia-smi` does not see the card after a new driver install | Driver **595-open does not support Volta**: the branch itself + the open module (Turing+) | `nvidia-driver-580-server` (`580.178.04`). R580 is the last branch with Volta |
| decode **47.5** instead of 75+, same card | PCIe link fell to **`LnkSta: 8GT/s x1 (downgraded)`** — bad SXM2 adapter seating | Reseat the card; check `lspci -vvv` → `LnkSta` before any measurement |
| decode dropped after the first service reboot, card looks "quiet" | A leftover RTX 3060 service capped power to **187 W** | `nvidia-smi -pl 300` + a unit with the limit; check `power.limit` after every change |
| `BF16` is "accepted" but slow | On sm_70 BF16 is **emulated**: 9.78 TF/s vs FP32 13.69 and FP16→FP32 90.75 | Never run BF16 on Volta; the engine correctly converts to FP16 (`STRATA_BF16_TC`) |
| you want CUDA 13 / new features | CUDA 13 and the SM100 stack physically do not run on Volta; Volta support is security-only to ~2028 | CUDA 12.x, sm_70 builds |

## Engine and installation

| Symptom | Diagnosis | Do instead |
|---|---|---|
| `404` on the cuda12 asset in GitHub releases | The ready **cuda12 engine lives only in the signed feed**, not in releases | `strata update` / `strata components` from the feed |
| `setup.py --cuda 12` starts re-downloading the 47 GB model | It does not see the component manager | Symlink `engine-cuda12/` + the `--gguf-dir` flag |
| `An engine is serving; waiting for it to stop before updating.` ×10, RC 7, GPU free (`5 MiB`) | `strata components install-file` cannot switch the engine after its own test start | `strata update --force --no-control --stop-model --start-again --yes` (No. 015) |
| after the update port 8080 serves the wrong profile | `--start-again` brings up the default run config | Stop the profile that came up and start the needed one fresh |

## Lapilli/Basalt on Volta

| Symptom | Diagnosis | Do instead |
|---|---|---|
| `no kernel image is available for execution on the device` (window-gemm) building v0.6 for sm_70 | `basalt_arch_120a` on CUDA 12.8+ compiles Qwen/Jina kernels only for `sm_120a` | Local `CMakeLists.txt` patch (Volta-compatible headers, `CUDA_ARCHITECTURES=70`), backup `CMakeLists.txt.pre-sm70-fix` (No. 021) |
| downloaded `Inkling-2-Mini-NVFP4-DQ8.basalt` or `Hy4-flash-NVFP4.basalt` does not load | The binary was built with `BASALT_MODELS=qwen4exp` — no `inkling2`/`hy4flash` families in it | Rebuild with `BASALT_MODELS=qwen4exp,inkling2,hy4flash` (No. 020, No. 021) |
| `kill -INT` does not stop `basalt serve`, port 8080 stays busy | The `.venv/bin/python -m serve.server` process ignores SIGINT | `SIGTERM` → check `ss -ltnp \| grep :8080` → `SIGKILL` (No. 020) |
| `basalt-bench` reports `--max-context 133249` although the service is 262144 | bench brings up the engine with its own context | For arms ≥131k, start the server manually with `--max-context 262144` and measure through the API (No. 020) |

## Config and "improvements" that never reach the engine

| Symptom | Diagnosis | Do instead |
|---|---|---|
| `PF_WMMA` gives `−0.1%` against a promised `+10%` | **The toggle never reached the process**: preset-extra is lost on migration-restart | Check the live engine environ before measuring: `pid=$(pgrep -x strata-host); tr '\0' '\n' < /proc/$pid/environ \| grep '^STRATA_'`. Restart with `--set STRATA_PF_WMMA=1` |
| `tr '\0' '\n' < /proc/$pid/environ` is empty although `STRATA_*` is definitely set | The proof caught the wrong process (`pgrep -f 'strata --serve'` matches its own command line) or a bash wrapper | `pgrep -x strata-host` (the binary is named `strata-host`) |
| an env key without a prefix is not read | In the config `env`, a key without `STRATA_` is silently ignored | Only `STRATA_…` |
| manual edits to `args` in the run config disappeared | The runtime regenerates the config from the preset | Edit only `user_args`; profile migration — `--allow-source-migration --if-source-sha256` from `--plan` |
| `--conversation-cache-mib 0` did not disable parking | The default of 4 slots / 8 GiB remains | Disable through explicit `user_args`, verify by the `conversation cache:` log line |
| the engine locks the PLE table and decode drops 13–18% | The lock evicts the page cache through which the expert arena is read | Starter with `ulimit -l 8192` (see `WORKING.md`) |

## Measurements that mean nothing

| Symptom | Diagnosis | Do instead |
|---|---|---|
| decode "90.8" on a short prompt | speculative-acceptance noise (73–114 within one arm) | the short arm is not anchorable |
| the first A/B round after a pause loses everything | cold model cache (78 GB do not fit 64 GiB RAM) | the round after a pause = warm-up, discard |
| `strata bench run --profile iq3_s` → `profile 'iq3_s' is not saved` | the installed run config is not a saved profile | `strata profile create NAME --from-config <file>` |
| `strata bench compare` → `unsupported benchmark report` | the validator expects a serving suite with `phases`, not standard-v1 | compute deltas from `results.json` via the `summaries` block |
| browser/HTTP-stream numbers do not match the log | stream timings lie | take engine timings and the `prompt N = reused + read` line |
| an entry was published before the run finished | No. 008: the 134.5 / 113.7 TF/s numbers never existed | do not commit until raw files exist in `results/` |

## Common operator traps (already paid for)

- `sudo -S` and a heredoc fight over the same stdin → the password gets eaten.
- Killing the wrong PID (it matched your own command in `pgrep`).
- A service autostart raced a manual engine start → double instance and a false 66–75% hit rate.
