# Flight-log rules

English-only. Append-only measurement log for the **32 GB** Tesla V100 line. These rules keep
entries comparable and honest. The machine-readable schema in rule 7 must match
`journal/feed.jsonl`. See `TEMPLATE.md` for the entry shape and `GLOSSARY.md` for terminology.

**Scope.** This repository is the journal of the **Tesla V100 32 GB** cards (SXM2 `10de:1db5` and
PCIe 32 GB). Tests made on a **16 GB** V100 belong to the sibling repository
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). One 16 GB test
(No. 019) was published here before that split; it stays in place (append-only), is marked as a
16 GB-card entry, and its canonical copy is No. 013 in the sibling log (see No. 022).

1. **Append-only.** Entries are never edited retroactively. If a number was wrong, add a new
   **correction** entry (`kind: correction`, title `Correction to No. NNN`). The old entry stays
   as-is: the value of a flight log is seeing *what was known, and when*. Language normalization
   to English does not change measured numbers. (See entries 006 → 012 and 008 → 008-i for worked
   corrections.) **Append-only concerns facts, not byte-identity.** The English rendering
   translates, reformats, fixes stale metadata, and normalizes schema **without changing any
   measured number**; original-language originals remain in git history; raw `logs/`, `results/`,
   `configs/` are untouched.
2. **Failure is a first-class entry, same rank as success.** Every failed/aborted measurement
   requires two fields: **how to recognize it** (signal / log line / anomalous number) and
   **what to do instead** (fix / workaround). Otherwise it is a complaint, not data. Never invent
   data; write `not measured`.
3. **Failure class** — one of: `hardware` / `driver` / `engine` / `config` / `operator` (my own
   action error) / `harness` (measurement error). `operator` = the human ran it wrong; `harness`
   = the measuring tool was wrong; `engine` = the inference engine; `hardware` = the card/host;
   `driver` = GPU driver; `config` = wrong settings. Classifying failures shows where the system
   breaks most often. (An entry may also carry topic `class` tags — see rule 7; failure class is
   separate.)
4. **Anchor.** One comparison line, re-measured at every stable engine release:
   **V100 SXM2-32GB + Qwen3.8-Flash-Next IQ3_XXS + 262,144 context + `--kv int8` + the bit-exact
   sm_70 switches.** Experimental branches (other models / quantizations / toggles / engines /
   hosts) are separate, **non-anchor** entries and do not move the anchor. The anchor numbers were
   measured on 2026-11-05 (No. 002/005) while host 1 still had the 32 GB card; that card now sits in
   host 2, so the anchor line is not currently re-measurable on host 1. Do not substitute a 16 GB
   number for it, and never merge the 16 GB and 32 GB series in one table.
5. **Noise.** Decode without **n=4 repeats on an idle server** is an observation, not a conclusion.
   Differences **< 3 tok/s** are recorded as **"within noise"**. Runs under agent traffic are
   tagged **`under-traffic`**.
6. **Two number classes are never mixed.** **`engine`** = engine timings (`strata bench run`, log
   line `prompt … = … reused + … read`, llama.cpp / basalt-bench counters); **`client`** = harness
   measurements over HTTP (`tools/ab_bench.py`: **TTFT** + total time + tok/s). `client` prefill
   is lower because it includes TTFT and network/queue overhead. Tables always state the class.
7. **Machine-readable part.** Every entry is duplicated as one line in `journal/feed.jsonl`.
   Fields:
   - `id` (string, `"NNN"`, append-only, no renumbering),
   - `date` (ISO `YYYY-MM-DD`),
   - `kind` ∈ **`success` | `failure` | `neutral` | `mixed` | `correction`**,
   - `class` (array of topic tags, e.g. `hardware`, `driver`, `engine`, `config`, `operator`,
     `harness`, `bench`, `tuning`, `probe`, `ops`, `lapilli`, `inkling2`, `non-anchor`; distinct
     from the failure class in rule 3),
   - `anchor` (boolean; `true` only for the anchor line; default `false`),
   - `hardware`, `engine` (string or object),
   - `summary` (one line),
   - `numbers` (object; `{}` if none; **no new numbers here that aren't in the entry**),
   - `links` (array of repo-relative paths and/or URLs).
   Failure `kind` entries also carry `failure_class`. (Feed lines are append-only too.)
8. **Links to raw.** `results/` = JSON per protocol + raw A/B runs; `logs/` = raw engine log
   excerpts; `configs/` = launch configs. **No secrets** are published. Original-language fragments
   are preserved verbatim; measured numbers are authoritative. Raw `logs/`/`results/` retain
   original host paths such as `/home/linux1/...`, `127.0.0.1`, and the host alias `linux1`;
   `configs/` keep original absolute paths. This English rendering does not add secrets, does not
   change measured numbers, and documents this rather than claiming full anonymization. Non-anchor
   raw evidence may live in a fork (e.g. `ildargiv/lapilli-v100`).
9. **Publish only after raw.** No run file → no entry. Nothing is published without evidence.
10. **English, standardized data.** Entries, rules, template, index, and feed are English (US).
    Units are explicit (`MiB`/`GiB`, `MHz`, `W`, `°C`, `tok/s`, `s`, `tokens`, `MiB/s`, `n=`).
    Numbers use standard form; no thousands ambiguity. Quoted engine output is verbatim (it may
    contain original-language text).
11. **Env toggles are proven, not assumed.** A `STRATA_*` key counts as applied only after proof
    from the live engine's environment (`/proc/$(pgrep -x strata-host)/environ`), **before** the
    first measurement. Channels are unreliable: preset-extra does not survive a migration-restart;
    an `env` key without the `STRATA_` prefix is silently ignored. "It did not apply" ≠ "there is
    no effect" (lesson 006 → 012).
12. **Public surface.** Copy-ready working settings live in [`WORKING.md`](WORKING.md), confirmed
    dead ends in [`DEAD-ENDS.md`](DEAD-ENDS.md), the card/model/memory summary in
    [`journal/INDEX.md`](journal/INDEX.md). They are updated together with an entry, never instead
    of it.
