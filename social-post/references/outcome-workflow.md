# Outcome learning workflow

## Contents

- Data source hierarchy
- Log Outcome
- Post analysis contract
- Optimize Patterns
- Schema principles
- Causation and evidence boundaries
- Commands

## Data source hierarchy

1. `data/posts.jsonl`: the post body, publishing conditions and caption variants.
2. `data/insight_snapshots.jsonl`: one post can have several time snapshots; always keep `captured_at` and maturity.
3. `data/account_snapshots.jsonl`: rolling 7／30／90-day account overviews; not tied to any single post.
4. `data/experiments.jsonl`: cross-post hypotheses, variables, confounds, evidence status and the next round of testing.
5. `data/corrections.jsonl`: factual corrections to existing events; append-only, and original rows are never overwritten.
6. `data/rule_registry.json`: navigation generated from `references/rules/RNN.md`, not the rule text.
7. `references/case_studies.md`: the old case index; individual full texts are in `references/cases/` and serve only as historical evidence.

Never again write new data only into prose. Structured data is the canonical source of performance facts; Markdown keeps only interpretation and human-readable summaries.

Whenever any other Skill receives traffic, algorithm, retention, audience or conversion evidence for FB／IG／YouTube／Threads／X, it must route it to this data layer. A dedicated Skill may keep its diagnostic methods but must not keep a second outcome memory that drifts apart. For the same content across platforms, share a permanent `post_id` and let each platform create its own snapshot. With only a combined Meta card, record a reference only and never invent the missing full platform insights.

An X snapshot records only the impressions／views, engagement categories, clicks, dwell, follows and downstream conversions that the platform actually provides; missing fields stay `null`. The weights in the public For You source code correspond to predictions for individual readers, and must not be applied to a post's total engagement to generate an "algorithm score". If you propose an experiment hypothesis from the public mechanism, record the source commit, observable metrics, maturity and confound in the experiment. Whether a rule holds is still decided by private measurement; see `x.md`.

## Log Outcome

1. Confirm the post's identity, platform, publish time and timezone.
2. Treat each set of screenshots as one snapshot, never overwriting the previous one. Record the screenshot time; if unknown, mark `captured_at_confidence: low` and never guess it as the final value.
   Account period overviews use `account_snapshot_id`, `platform`, `window_days` and `captured_at`; never create a fake `post_id`.
   An event that has only a publish confirmation but no performance values yet keeps `measurement_status:awaiting_data` and sets `aggregation_eligible:false`; a null／placeholder snapshot must not enter latest outcome or pattern aggregation.
3. For a combined IG／FB dashboard, keep the total and also record any available platform split. Add a scope note for follower／follow metrics that were not split out.
4. Keep the UI-displayed rates in `rates_reported`; a hand-calculated derived metric never overwrites the UI value.
5. When a retention chart has no exact coordinates, write only a curve note and never fake percentages.
6. Platform-abbreviated values, `<0.1%` and values eyeballed from a chart are marked in `metric_qualifiers` as `rounded`, `upper_bound` and `visual_estimate` respectively; only unmarked values count as exact. Values inside `metrics` use direct field names; values inside benchmark, audience or other nested objects use a dotted path relative to the snapshot root.
7. When you find an error in a publish time, a video duration or the precision of an old snapshot, the bundle appends a `correction`; never rewrite an existing JSONL event directly. A correction must not change any identity field.
8. Dry-run the bundle first, then write with `--write`; finally run validate.

## Post analysis contract

Every learned post must state the following statuses explicitly; whether it can be learned from must not be judged by whether the caption is non-empty alone:

- `analysis_status` uses only `pending／complete／excluded_placeholder`.
- `analysis_version` records the version of the analyzer that produced the current features; a new unanalyzed post uses `pending`.
- `analysis_eligible` can be `true` only for a real caption that is complete and has enough evidence.
- `caption_sha256` binds the UTF-8 caption original text; after the caption changes, the old analysis must be invalidated and regenerated.
- `published_at_confidence`, `caption_confidence` and `analysis_evidence` state the evidence boundaries of the time, the copy and the analysis.

`analysis_status:complete` must keep the full features that can be recomputed and compared:

1. `format_features`: surface, caption layout, word count, count without whitespace, content count, spaces, paragraphs, explicit line breaks, separator blocks, commas／enumeration commas／periods／question marks／exclamation marks, quotes／title brackets, links, hashtags, emoji and the number of explicit CTAs. For Facebook white-on-black posts, also record background, text color, font weight, centering and the actual observed line count. For Reel／Short／short drama, also record `vertical_9_16`, and never use caption line breaks to pose as the UI's automatic wrapping.
2. `wording_features`: opening, hook, mechanism, differentiator, proof style, keywords, named entities, numbers observed, numeric language, voice, punctuation style and CTA. Use `null`／an empty list for unknown values and never fill them in by guessing. When the full caption can confirm that something "really is absent", use fields such as `proof_present:false`, `cta_type:none` and `explicit_cta:0` to distinguish "known not to exist" from "not yet obtained".
3. `publication_context`: recompute and verify `local_date`, `weekday_zh_tw`, `local_time` (`HH:mm`) and daypart from `published_at` and timezone; never guess the publish minute from the phone status-bar time in a screenshot.
4. For the same copy across platforms, if there is per-platform evidence, also store `platform_publications`: each platform's own `published_at`, IANA timezone, `sync_mode`, caption SHA-256 and media SHA-256. Without a per-platform receipt or media digest, do not fill in fake values; keep the shared publish time and confidence.
5. Stable copy and packaging features belong to the post and are not hidden in one platform's insight snapshot; the snapshot stores only that observation's performance and platform context.

When a caption is truncated, only a title／episode stand-in is visible, or the full data is still awaited:

- Use `excluded_placeholder` or `pending`, and force `analysis_eligible:false`.
- A placeholder may keep the actually visible string and the exclusion reason, but must not treat an unknown hook, layout, keywords, tone or CTA as an observed fact.
- Pending／placeholder posts do not enter voice, keyword, timing or pattern aggregation; once the original evidence is obtained, upgrade them with an append-only correction.

## Optimize Patterns

Before analysis, use the feature matrix to link post features with the latest eligible snapshot of the same platform and same maturity; the series summary is only a KPI overview. First exclude `pending`, `excluded_placeholder`, `analysis_eligible:false`, a mismatched caption hash, an invalid analysis version, `awaiting_data` or `aggregation_eligible:false`. Comparison order:

The matrix's outcome does not just validate the fixed KPIs. Every applicable platform subtree that the fixed schema does not name (for example YouTube search terms, 48-hour sources, external sources, recommended content, monetization and content packaging) must enter `extended_analytics` with its original value, and `coverage` exact-compares it subtree by subtree. A missing subtree, a drifted value or a subtree out of nowhere all block any claim of completeness; private evidence paths and digests stay only in the canonical ledger and never enter the generated context.

1. Whether the platform scope, observation time and maturity are similar and whether it has plateaued; different maturities are never directly ranked for a final win.
2. Watch quality: average watch as a share of duration, skip rate, opening／ending curves.
3. Distribution: Reels + Explore, profile, non-followers.
4. Conversion: follow／play, follow／reach, profile／reach.
5. Content and packaging: cold open, standalone premise, subtitles／language, caption length, paragraphs／separators, punctuation, keywords, tone, CTA, white-on-black or video layout, first frame and time slot.

If two episodes changed the story, first frame and caption together, never call it an A/B test. First list the covariates and confounds, then say which explanation is currently strongest.

## Schema principles

- IDs never change: `post_id`, `snapshot_id`, `experiment_id`.
- Times use ISO 8601 + offset, for example `2026-08-11T14:56:00+08:00`.
- A learned post must have verifiable `analysis_status／analysis_version／analysis_eligible／caption_sha256`; only `complete + true` may enter pattern learning.
- The date, weekday and `HH:mm` are verifiable fields derived from the publish timestamp; an inconsistent derived value must fail, and the different fields must not each become a drifting source of truth.
- Percentages are always stored as 0–100, never 0–1.
- A missing value uses `null`, never 0.
- Measurement qualifiers use only `exact／rounded／lower_bound／upper_bound／visual_estimate／not_reported`; a nested measurement points to an actually existing value with a dotted path, and the validator rejects invalid paths.
- Evidence status uses only `hypothesis／emerging／validated／deprecated`.
- Several episodes of one series are not independent samples; state this in `independent_samples`.

## Causation and evidence boundaries

- A caption can be a categorization／search／conversion signal, but cannot replace video retention.
- An early snapshot can only report a trend, never a final win.
- Publish date, weekday and minute can only be listed as candidate variables first, and cannot be inferred directly as causes from a single post or from covarying data within a series; if the same exact minute shows both very high and very low results, it is not a validated hit slot.
- `n=3` within a series can reduce single-point luck, but cannot be promoted directly into a cross-topic law.
- A rule promotion must meet the evidence-strength convention at the top of the `references/rules.md` index, and the text is written back to the matching `references/rules/RNN.md`.
- Platform specs and algorithms change; if a conclusion depends on the current official rules, check the authoritative source first and record last verified.

## Commands

```powershell
$env:PYTHONUTF8='1'
python scripts/social_data.py validate
python scripts/social_data.py summary --series <series-id>
python scripts/social_data.py matrix --series <series-id> --platform <platform> --maturity <maturity>
python scripts/social_data.py matrix --series <series-id> --captured-before <ISO-8601-with-offset>
python scripts/log_outcome.py outcome-bundle.json
python scripts/log_outcome.py outcome-bundle.json --write
python scripts/build_rule_registry.py --write
python scripts/split_rule_archive.py --refresh-manifest
```
