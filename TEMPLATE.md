# Entry template

Append-only. Copy, fill every field, **never invent data** — write `not measured`. Rules:
[`RULES.md`](RULES.md). Terminology: [`GLOSSARY.md`](GLOSSARY.md). Next number = previous + 1
(`No. NNN`); never renumber. Corrections are new `correction` entries.

```markdown
## No. NNN · YYYY-MM-DD · engine X.Y.Z · <title: what and why was measured/tried>

Search axes (mandatory, verbatim, one line — this is how the entry is found from outside):
Card: <Tesla V100 SXM2 32 GB (10de:1db5)> | VRAM: <32 GB> | RAM: <96 GB>
Model: <Qwen3.8-Flash-Next IQ3_XXS, 71 GB, 2 shards> | Context: <262144> | KV: <int8>
Result: <prefill … / decode … tok/s; or "failure: <symptom>">

**Conditions:** <card, driver, link, temperature, power limit, what else is on the server>
**Config:** <dev links / key args; user_args hash>
If the setting is proven working — line "See WORKING.md, section <model>"; if a dead end —
"See DEAD-ENDS.md, <symptom>".

### What worked
- <number/observation> — <how to reproduce>

### What failed  (class: hardware|driver|engine|config|operator|harness)
- <what broke / surprised>
  - **How to recognize it:** <signal, log line, anomalous number>
  - **What to do instead:** <fix / workaround>

### Numbers (if measured; class engine|client; n=repeats)
| arm | prompt t | reused | prefill tok/s | decode tok/s | note |

### Conclusion
<what was learned today; what remains unexplained; what to measure next>
Links: results/<date>-<protocol>-<card>/ (results.json, outputs.jsonl, engine.log), configs/…, commits.
```

**Machine part.** Add one matching line to `journal/feed.jsonl` (schema in `RULES.md` rule 7).
Keep numbers identical to those in the entry.

**Language.** English. Quoted engine output verbatim. Units explicit. `not measured` instead of
empty/invented fields. Non-anchor entries set `anchor: false`.

**Scope.** 32 GB cards only. A 16 GB-card test belongs in
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
