---
name: social-post
description: Plan, draft, publish and learn from social media posts for Facebook, Instagram, YouTube, Threads and X, based on the user's real posts and real performance data. Use when the user asks to write or draft a post, caption or thread, "write it in my voice/format/tone", "Mode C", white-text-on-black-background text posts, plan content, publish a post after confirmation, reply to or triage comments, check traffic or reach, log or train on performance data, compare posts, optimize patterns, or open the local Social Post workbench. Also triggers on the Chinese phrases 發文, 文案, 回覆留言, 查流量, 把數據訓練進去, 比較貼文, 優化 pattern.
---

# Social Post

Keep content generation, actual publishing and performance learning separate. Read only the data the current intent needs; never load the whole case library into context at once.

Before running P5, check the current status in `references/chrome-comment-adapter.md`. A single CUA Threads reply has been sent live and reconciled read-only; the CUA IG candidate is wired in but has no fresh runtime send evidence; FB sending and three-platform batches are not finished, and generic production stays off. Target-only does not mean the whole post or reply thread has been scanned, and semantic UI continuity does not prove a physical document epoch or a persistent node identity. One verified single reply does not upgrade the overall capability, and the existence of fixtures or candidate code is no substitute for evidence from real operation.

## Session start

For P0–P4, read [references/writing-governance.md](references/writing-governance.md) first and check `scripts/social_governance.py status`. The existing voice, F formulas and rule text are locked by a private versioned contract. P1/P4 or a new viral case must never overwrite them directly. New analysis may only create a candidate scoped to one platform/media type; it becomes the formally effective version only after the user reviews the exact diff/digest and separately enables it. A request in the current turn to revise one draft is not authorization to update a permanent rule.

P2 must read the complete effective F formula and voice from the `context` output, and write to its fixed paragraph functions, order, punctuation and CTA. Before delivering, check `check-draft` for the same revision and finish semantic/factual QA. F06 must distinguish F06a from F06b. A structural PASS does not mean the imitation succeeded. If anything is unchecked, the contract has drifted or the F structure does not match, do not claim the final copy is done.

P2 reads `voice_quick.md` by default. Read the full `style_profile.md` (or a voice Skill the user explicitly named) only when P1 is re-learning the voice, the user explicitly asks for deep imitation, or the quick card cannot settle the question. If ChatGPT Chat has no local files or shell, follow the degraded flow in `references/generate_and_publish.md`. Having read only the public template or the GitHub repo does not mean the user's private voice is loaded. Priority: safety and the user's explicit instruction > voice quick card / explicitly named voice Skill > formula.

## Routing

| Trigger | Mode | Must read |
|---|---|---|
| Open the Social Post workbench/GUI, see the mode guide | Workbench | [references/workbench.md](references/workbench.md); only start the local GUI, never run AI covertly or unlock external actions |
| Re-plan, schedule content | P0 Plan | `references/phase0_plan.md` + `current_brief.md` + compact context from `scripts/social_data.py comparables` + the target formula; for X topics also read the algorithm boundaries in `references/x.md` |
| Re-learn the voice | P1 Learn Voice | `references/learn_style.md` + `style_profile.md` |
| Write a post, publish | P2 Draft／Publish | `references/generate_and_publish.md` + `voice_quick.md` + `current_brief.md` + compact context from `scripts/social_data.py comparables` + a single formula; for X drafts read the strategy section of `references/x.md` first, and re-check the platform UI before actually publishing |
| Train on data, log performance | P3 Log Outcome | `references/outcome-workflow.md` + `data/*.jsonl` |
| Compare posts/episodes, find patterns | P4 Optimize Patterns | `references/outcome-workflow.md` + `references/evaluation.md` + the relevant rules; for X algorithm explanations also read `references/x.md` |
| Scan, draft or reply to FB／IG／Threads comments | P5 Comment Ops | `references/comment-operations.md` + `references/chrome-comment-adapter.md` when actually operating + `scripts/comment_chrome_actuator.mjs` + `references/comment-policy.json` + the target platform reference + `voice_quick.md` |
| Look up a historical case | Legacy Case | the `references/case_studies.md` index, then a single `references/cases/case-NN.md` |

Before routing, say in one sentence which Mode you are running. Pure diagnosis does not need Chrome.

Workflow (P0–P5), writing mode (A／B／C) and creative formula (F) are three different choices. The GUI lists only formulas installed locally and does not publish an author's private formula library. Plain-text drafting can be finished directly in the current chat following P2; do not force the GUI every time. The interface currently hands tasks to the AI by copy/paste; never claim a button calls Codex／Claude automatically.

## Source of truth

| Data | Canonical source |
|---|---|
| Posts / captions / publishing conditions | `data/posts.jsonl` |
| Insight snapshots | `data/insight_snapshots.jsonl` |
| Account period overviews | `data/account_snapshots.jsonl` |
| Cross-post hypotheses and confounds | `data/experiments.jsonl` |
| Factual correction events | `data/corrections.jsonl`; original events are never overwritten |
| Image-text / video cohorts | platform × media family × content type × surface × maturity in `scripts/social_cohorts.py`; never ranked together |
| Third-party references / candidates and review | `data/learning_events.jsonl`; external observations and own KPIs are strictly separated |
| Effective writing contract | `data/author_contract.json` + `data/author_contracts/`; frozen original sources, scoped overrides after review, previous versions kept |
| Rule text | `references/rules/RNN.md`; `references/rules.md` is the index |
| Rule lifecycle / experiment backlinks | `references/rules/metadata.json` |
| Machine-readable rule index | `data/rule_registry.json` (generated file) |
| Full text of old cases | `references/cases/` |
| Comments visible in Chrome (observations) | `data/comment_events.jsonl`; private append-only ledger |
| Chrome scan target / deadline | `data/browser_scan_requests.jsonl`; private append-only ledger, created before scanning |
| Reply drafts / permits / sends / reconciliation | `data/reply_events.jsonl`; private append-only ledger |
| Comment automation policy | `references/comment-policy.json` |
| Product capability completion / external canary | The private `.rd/capability-ledger.json` is the only canonical ledger; `comment-capabilities.json` is just a hash-bound generated public projection; fixture and live are kept separate |

New performance data must never be written only to Markdown. Write JSONL first, then update the human-readable summary if needed.

## Single archive hub for traffic and algorithm data

- Whether the material came from `video-autopilot`, a dedicated YouTube Skill, the Meta dashboard or any other flow, all post-publish evidence on traffic, recommendation sources, search, retention, engagement, audience, follows/subscriptions and conversion must be written back to this Skill's `data/*.jsonl`.
- A dedicated Skill may do platform diagnosis or produce editing/packaging suggestions. But observed facts, cross-platform comparison, experiment evidence and rule promotion/demotion use this Skill as the canonical source. Never build a separate performance memory that drifts apart from it.
- For the same content, FB／IG／YouTube metrics each get their own platform-scoped snapshot. A combined Meta card is only a cross-platform reference and must not pass as a platform snapshot when full platform insights are missing.
- Time-sensitive algorithm knowledge may still live in the target platform reference. Whether a private measurement holds can only be promoted from same-maturity, multi-sample data in this Skill.

## P3 Log Outcome

1. Create a new snapshot for each set of insight screenshots; never overwrite old numbers. To fix the publish time, duration or precision of an existing event, append a correction event instead of editing the old row.
   Account 7／30／90-day overviews go in `account_snapshots.jsonl` and must not be tied to a single post.
2. For each new post, first create `analysis_status`, `analysis_version`, `analysis_eligible` and the exact caption's `caption_sha256`. Until semantic analysis is done it can only be `pending` + `analysis_eligible:false`, and must not enter pattern learning yet.
3. A `complete` post must store the full copy / layout / length, line breaks and paragraphs, punctuation, keywords, named entities, number language, opening, hook, mechanism, differentiator, proof, tone and CTA, plus the date, weekday, `HH:mm` and daypart verified from `published_at` + timezone. For white-text-on-black-background posts also store background, text color, font weight, alignment and observed line count. For video also store the vertical layout. Never guess unseen content from a thumbnail.
4. If a caption is truncated, only a stand-in, a placeholder, or still awaiting evidence, mark it `excluded_placeholder` or `pending`, always with `analysis_eligible:false`. State missing values as `null` or an empty list with low confidence. Never fill in a hook, keyword, tone or CTA that does not exist.
5. Record published_at, captured_at, hours_since_publish and maturity. Store IG／FB totals together with any available breakdown; use `null` for missing.
6. Keep UI rates separate from derived rates; eyeballed retention curves go in a note only. Mark abbreviated, capped or eyeballed numbers in `metric_qualifiers` as `rounded／upper_bound／visual_estimate`, never passing them off as exact. Values inside `metrics` use the field name directly; other nested values use a dotted path (for example `benchmarks_reported.views_more_than_usual_approx`).
7. Dry-run `scripts/log_outcome.py` first and add `--write` only when you explicitly write. After writing, run `scripts/social_data.py validate`. It must fail if the caption hash, deterministic counts, date/weekday/minute or analysis eligibility disagree anywhere.
8. New data never rewrites the author contract automatically. Third-party data uses `social_governance.py record-reference` and must not pass as an own post. When the image-text/video cohort is unknown or conflicting, exclude it from learning. New writing/F improvement suggestions go through the candidate review flow instead of editing the voice or F source files directly.

## P4 Optimize Patterns

Run the feature matrix first; the series summary is only a KPI overview. The matrix includes only posts with `analysis_status:complete`, `analysis_eligible:true`, and a valid caption hash and analysis version, and it excludes `awaiting_data`／`aggregation_eligible:false` before choosing the latest, then compares within the same platform scope and maturity. Every row must carry copy length, paragraphs/separators, the full Unicode punctuation profile, keywords, tone, CTA, white-on-black / video layout, date, weekday, minute and performance. Use `--captured-before` to rebuild the historical comparison as it was visible at the time, so later snapshots do not contaminate the judgment.

For cross-platform synchronized content that has verifiable per-platform receipts, use `platform_publications` to record each platform's publish time, IANA timezone, sync mode, caption digest and media digest. If there is only a shared time and no per-platform proof, keep a single `published_at` with explicit confidence and do not invent each platform's minute. When different UI surfaces show differences such as 104.2／104.3 or 211／215, keep every `surface_observations` entry with its surface and evidence. The canonical value is only a query baseline and does not overwrite the raw differences.

When story, first frame, episode, caption, CTA, layout or time slot change together, list them as confounds and do not call it a clean A/B. Publish time can only be a candidate variable. If the same exact minute shows both very high and very low results, never write that minute up as the cause of a hit or a fixed golden slot; it has to be validated separately with independent samples of similar topic, packaging, platform and maturity.

Evidence status uses only: `hypothesis → emerging → validated → deprecated`. Three episodes of one series are n=3 posts but not three independent samples. An experiment may append revisions under the same `experiment_id`; history must not be overwritten. A candidate rule must create backlinks both in the experiment's `rule_ids` and in the rule metadata's `experiment_ids`.

## Actual publishing and comment safety gates

Only the actual publishing in P2 and the actual scanning/replying in P5 need a logged-in Chrome UI tool. P5 uses the currently documented CUA per the runtime reference; the old `chrome:control-chrome` is limited to environments that still provide the matching SDK. Drafting, planning, analysis, data backfill and P5 ledger operations need no browser.

- Before publishing, get an explicit "confirm" in the current conversation.
- If the user explicitly says in the current session "just do it yourself, no need to ask", the private build may skip per-action confirmation; this does not carry across sessions.
- Never log in for the user, change account/privacy settings, delete posts, or auto-like/follow/mass-comment.
- Before a full P5 scan, create a time-limited browser scan request in the current session. A Chrome receipt may only bind back to the predetermined account/post scope, and finishing the scan appends a completion event that can distinguish zero comments. The production scan module contains no fixture factory and accepts only source-controlled, trusted-host-resolved, versioned, deep-frozen and process-branded FB／IG／Threads plans. Currently the generic full-scan registry is entirely unavailable, and target-only backfill of a specified comment is a separate scope. Full expansion must be proven by a versioned exhaustion contract showing cursor traversal, monotonic discovered count, an explicit terminal and terminal coverage. Two empty viewport reads, a raw selector, a fake tab, a caller resolver or a `threadExpansionComplete` declaration are all invalid. P5 defaults to `batch_confirm`. `bounded_auto` is enabled only after the user names the platform, account, post and scope of this round in the current session, through a ledger grant that is time-limited, scope-specific and limited in count. Every reply needs a one-time permit: recompute the reply hash and bind the action, a fresh locator, the correct parent comment and a zero exact-own baseline. Before touching the trigger, consuming a durable claim, finish and recovery reinspection, the generic send contract also proves with version 1 exhaustion the target-scoped cursor/count/traversal/terminal stable coverage. `0` replies or `0` expanders do not establish absence. A later page / lazy expander, no terminal, virtualization or stable-node replacement cannot serve as generic complete evidence; if found before the claim, make zero claims and zero submits, and recovery must not infer not-sent. The single-reply Threads candidate additionally uses the native explicit-zero marker, two stable reads and an empty modal opened from the source click. It only provides semantic selection and does not gain generic complete/absence or persistent-node authority. Only after that may it go through a durable atomic claim, a process-wide single send and native result verification. Finish/reconcile also needs a versioned one-time capability held by a shell:false branded bridge; the ledger stores only the nonce hash, the scope binding and the receipt digest. A bare `WRITE_OK`, a raw/fixture receipt, a forged nonce, a replayed capability, or a partial reply thread posing as a full scan are all rejected. Running in batches must not reset the grant limit.
- In the official build of `comment-policy.json`, `live_browser_actuation_enabled` defaults to `false`; source-bound read-only backfill is controlled separately by `live_browser_scan_enabled`. Generic sending remains off. A single-reply candidate may only use a canonical canary lease that the user explicitly authorized in the current session, bound to the approved action/source digest, at most 300 seconds and limited to one reply, executed through the source-held `executeCanaryReply`. CUA wires single-reply preparation for Threads and IG, but their evidence status must be checked separately. The lease does not turn on production, does not upgrade a capability and does not let a caller forge a preparation. IG's native `@author` pre-fill and Threads' truly empty modal are each recorded honestly. Success is recognized only by a new exact-own reply under the correct parent comment plus a valid ledger settlement. If unknown, stop immediately and never resend. Reconciliation only expands and reads; it must never go through the pre-send selection or typing flow.
- When a send's outcome is unknown, mark `needs_reconcile` and stop the whole batch; do not resend until the screen has been re-read. Zero-API Chrome mode does not claim 24/7 background listening.
- After `send_started`／`needs_reconcile`, if Node／Chrome restarts or the receipt capability expires, only the fused actuator may enter reconcile recovery with a fresh session. The bearer stays inside the private Node closure, the original attempt is kept, the submit claim must not be reissued, and the state must not fall back to `approved`.
- P5 does not handle DMs, media/GIF replies or crawling a whole account's history. For mass keyword requests, use a single public author comment that provides a self-serve entry instead.
- By default, repackage per platform. But when the user explicitly says "publish in sync / one copy for all", share one body and let only platform-required fields reuse the body text (for example, the YouTube title takes the first sentence), rather than maintaining several versions of copy.
- Do not put external links in FB／Threads body text; per R25, use a comment or a place the platform allows.
- If there is no IG image/video, stop and let the user choose: provide the asset, skip IG, or switch to Threads.

## Platform rules

Platform specs change. Time-sensitive rules such as hashtags, character counts, publishing UI and algorithms are maintained only in the target platform reference, marked with last verified; when Skills conflict, check the authoritative source first and never keep two hard numbers at once. For X's For You mechanics, source versions and observable boundaries, see `references/x.md`. Never treat the predicted weights in source code as actual engagement exchange rates or as a writing formula that guarantees reach.

For UI redesigns, update only the reader／selection／result modules of authorized platforms and the matching tests; never rewrite or loosen the shared ledger, permit and single-claim contracts. On permission denial, CAPTCHA, checkpoint or platform limits you must pause, and never work around them by switching URL, runtime or account or by auto-retrying, and never promise uninterrupted operation.

## Maintenance

- After every outcome update, run data validate, the rule registry build and the cleanup drift audit.
- After every outcome／analysis update, also run `python scripts/social_data.py coverage`. Only when `coverage_complete=true` and every applicable platform outcome subtree passes its own exact-compare dimension may you claim that the copy, length, layout, keywords, tone, full punctuation, date/weekday/minute and all outcomes of every eligible post are in the matrix available to P0／P2. New platform analytics outside the fixed fields go automatically into `extended_analytics` and must not be dropped just because the schema has not named them yet.
- After modifying any `rules/RNN.md`, run `split_rule_archive.py --refresh-manifest`, then build the rule registry.
- `case_studies.md` keeps only the index; write a new Case as its own file or replace it directly with a structured outcome.
- Public export uses an allowlist: publish only the generic engine, anonymous examples and snapshot-free operation cards. Never publish the full `style_profile.md`, `content_plan.md`, `drafts/`, any outcome／correction JSONL, private rules／formulas／cases or `.rd/`. The sync tool must run the privacy preflight first, and on BLOCK it must not write to the mirror.
- When maintaining the public version, sync first and then verify the public mirror. Hand it to the R&D external-change gate to push only when the user explicitly authorizes the release in the current turn. One authorization must never be made permanent.
- Change capability status only in `.rd/capability-ledger.json`, then rebuild the public comment projection with `python scripts/comment_capability_gate.py --write-projection`. The gate must reject missing items, extra obligations, status drift, source hash drift and hand-edited projections.
- Read the private/public build paths only from `audit.config.json`; if unset, report NOT_CHECKED and never guess a sibling repo.
- After modifying Chrome comment JavaScript, you must first run `node scripts/comment_js_architecture_gate.mjs --self-test`, then save the actual closed-graph receipt with `--output .rd/receipts/js-architecture-gate.json`, and finally run `comment_self_test.py`. This product-native gate only supplies JS graph evidence and must not rewrite Cleanup's cross-language `NOT_CHECKED` into a provider PASS.

```powershell
$env:PYTHONUTF8='1'
python scripts/social_data.py validate
python scripts/social_data.py coverage
python scripts/social_data.py summary --series <series-id>
python scripts/social_data.py matrix --series <series-id> --platform <platform> --maturity <maturity>
python scripts/build_rule_registry.py --write
python scripts/comment_assistant.py validate
node scripts/comment_js_architecture_gate.mjs --self-test
node scripts/comment_js_architecture_gate.mjs --output .rd/receipts/js-architecture-gate.json
python scripts/comment_self_test.py
python ../code-cleanup-helper/scripts/audit.py . --mode all
```
