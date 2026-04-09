# Silent Failure Triage 🩺

A Claude Code agent skill for debugging batch jobs that silently produce wrong or missing results.

> When a batch job says "success ✅" but some records are missing and no errors were logged, your first instinct (patch the transform function) is almost always wrong. This skill forces the right discipline: localize the failure stage before committing to a fix.

## What It Does

- **Pattern-matches the symptom to the actual cause** — "zero errors + partial success" = silent upstream drop, not a transform bug
- **Splits incident response into two tracks** — Track 1 (manual unblock for the deadline) + Track 2 (actual root-cause fix)
- **Enforces credential hygiene under pressure** — stops stressed engineers from escalating to service-role or pasting tokens into REPLs
- **Provides a 5-minute localization diagnostic** — walk the pipeline stages backwards until you find where the data dropped
- **Lists the red flags to stop on** — try/catch "to make the error go away", scoped re-runs of the same broken code, belt-and-suspenders compromises
- **Includes a rationalization table** — counter-arguments for every excuse under deadline pressure
- **Ships a worked example** — full Supabase/Shopify batch sync scenario with both tracks executed

## When to Use

Fires on symptoms like:
- "The import job says it succeeded but 13 of 500 records are missing"
- "The sync ran clean but the output is wrong for some items"
- "I'm about to wrap this in try/catch and re-run"
- "Zero errors logged but the result is wrong"

**NOT for:** single-record bugs, UI issues, or debugging code you're writing for the first time. This skill is for pipelines that normally work and silently broke for a subset of records.

## Install

### Claude Code

```bash
git clone git@github.com:jeremyknows/silent-failure-triage.git ~/.claude/skills/silent-failure-triage
```

### Other agent runtimes

Clone the repo into your agent's skill directory. The only required file is `SKILL.md` with its YAML frontmatter — all other files are GitHub-facing documentation.

## How It Fires

The skill is a **discipline skill** — it doesn't execute code or dispatch subagents. When Claude encounters a batch debugging scenario matching the trigger conditions, it loads `SKILL.md` and follows the numbered diagnostic steps.

Example prompt that would fire the skill:

> "I'm running a Supabase sync from Shopify. It reported success but 13 products are missing from the database. I'm going to wrap the trim() call in a try/catch and re-run — CEO demo in 90 minutes."

Claude will load this skill, recognize the "zero errors + partial success" signature, and push back on the try/catch approach while offering a Track 1 manual fix that saves the demo.

## The Core Framework

### Symptom table

| Symptom | Likely cause | Where to look |
|---------|--------------|---------------|
| Zero errors + partial success | Silent upstream drop | Fetch, filter, or persist (NOT the transform) |
| All-or-nothing failure | Environment/config issue | Auth, connection, env vars |
| Consistent failures on specific data shapes | Transform bug (yes, edit the transform here) | Transform or validate step |
| Random failures on same items across runs | Race condition or data quality | Source data, concurrent writers |

### Two-track response

- **Track 1** — Unblock the business manually (direct INSERT, direct API pull, narrow scope). Preserves the deadline.
- **Track 2** — Diagnose the actual failure stage and fix it properly. Time-boxed.

Start Track 1 first. Begin Track 2 once Track 1 has a clear path to completion.

### The key heuristic

**Loud code is rarely the culprit when the symptom is silence.** If the `.trim()` call you're staring at were actually throwing, you'd see a stack trace. The *absence* of errors is a signal — it points upstream.

## Commands / Usage

This skill has no commands or scripts. It's pure discipline guidance loaded at runtime when Claude matches the trigger conditions.

To manually invoke from a Claude Code session:

```
Load the silent-failure-triage skill and help me debug this batch sync issue: [symptoms]
```

## Configuration

No configuration. The skill assumes:

- Access to the failing items' IDs (or ability to get them)
- Ability to run the pipeline locally, add per-stage logging, or re-run in staging
- A stage-based mental model of the pipeline (`source → fetch → filter → transform → validate → persist` — or equivalent)

If any of these assumptions don't hold, the `Known Limitations & Gotchas` section suggests substitutions.

## Security Notes

The skill explicitly addresses two operational security risks that appear during incident response:

1. **Credential escalation under pressure.** Track 1's "bypass the broken code path" guidance includes a directive to use the same credential tier the application normally uses — not service-role or root. Manual fixes must respect row-level security and audit triggers.

2. **Token hygiene during direct API pulls.** When pulling records from an external API during triage, the skill directs engineers to use read-only or narrowly-scoped credentials and avoid pasting tokens into shared terminals, chat messages, or REPL sessions.

Both were added after a PRISM security review flagged the risk that stressed engineers default to the highest-privilege credential available.

## Limitations

- **Stage-based pipeline assumption.** If your batch job is a monolithic function, the diagnostic needs adaptation — instrument around logical boundaries even if they aren't structural.
- **Deterministic failure assumption.** For genuinely intermittent/flaky failures, the "localize then fix" pattern still applies but needs more runs to identify the pattern.
- **Not a substitute for structured observability.** This skill is triage. If you're running it often on the same pipeline, the real fix is adding per-stage logging — not getting faster at diagnosis.
- **Time budgets are heuristics, not contracts.** Low-observability environments will take longer than the 5-minute / 15-minute estimates. Track 1 keeps the business safe while you take as long as you need for Track 2.

## File Structure

```
silent-failure-triage/
├── SKILL.md          # The skill itself — loaded by Claude at runtime
├── README.md         # This file — GitHub-facing documentation
├── LICENSE.txt       # MIT License
└── .gitignore        # Standard ignores
```

## Development Notes

This skill was developed using a TDD-for-skills methodology:
1. **Baseline pressure test** — a subagent faced a realistic batch migration scenario under deadline pressure without the skill loaded, to capture the exact rationalizations that surface naturally
2. **Green** — skill written targeting those specific rationalizations
3. **Re-test + refactor** — two rounds of closing loopholes as new rationalizations surfaced in subsequent pressure tests
4. **PRISM review** — 7-reviewer audit (Devil's Advocate, Security, Performance, Simplicity, Integration, Blast Radius, Contrarian, Synthesis)
5. **Tier 1 fixes applied** — Track 1/Track 2 sequencing clarity, credential guardrails, API token hygiene
6. **Shipped**

## Contributing

Issues and PRs welcome. If the skill fires on a scenario where it shouldn't, or fails to fire on one where it should, that's the most valuable feedback.

## License

MIT — see [LICENSE.txt](LICENSE.txt).
