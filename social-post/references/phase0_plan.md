# P0 Content planning

## Goal

Write the next executable content sequence into `current_brief.md`. It stores only direction, platform policy and next steps, never performance numbers; publishing and performance go into the structured ledgers respectively.

## Flow

1. Determine the primary goal from the conversation: stranger reach, stars, customer DMs, community conversion, follows or brand trust. If the information is already enough, plan directly and do not ask again.
2. You must first run the compact comparables context: `python -B scripts/social_data.py comparables --platform <platform> --content-type <content_type> --surface <surface> --maturity <maturity> --limit 2 --format json`. Use only the same-platform／same-maturity cohort. It must bring out the original text, length／layout, keywords, tone, punctuation, date／weekday／minute and outcomes, and the plan must actually cite those fields. If there is no qualifying sample, say plainly "no comparable case" and then fall back to the brief／rules, never fabricating a pattern.
   - If any of the four filters is missing, the output is marked `cohort_is_exact:false` and `outcome_comparison_allowed:false`, and can be used only to find data, not to compare performance.
   - Sampling always takes the most recent cases by publish time and states `performance_ranked:false`; it is not a "best copy leaderboard", and the return order must never be read as a win-lose result or a viral score.
3. Run the latest summary only to look at KPIs and whether the previous post is still growing. Differences in topic, archetype, CTA and format are always read from the comparables context, and never compare different time windows head to head.
   For X content, also read the For You sources and boundaries in `x.md`. Treat the hook, media, links, hashtags and publish time as variables to test, and do not estimate reach from the public weights.
4. Pick 3–5 content slots. Each slot records only: topic, primary goal, platform, archetype, the single CTA and the hypothesis to validate.
5. Keep a gap between the same narrative intent and archetype; while the previous post is still growing in the long tail, change the intent or delay the next post.
6. When the user explicitly asks for sync publishing, each slot maintains only one canonical copy.
7. Update the current direction in `current_brief.md`. If the old 14-day table needs to be traced, leave it in the `content_plan.md` legacy archive and stop appending performance to it.

## Output

- First give an explicit recommendation for the next post.
- Then give the following 2–4 slots and the purpose of each.
- Write the differences to be validated as an experiment plan; when several variables change at once, mark a confound and do not call it an A/B test.

## Do not

- Do not force-fill the 14 days just to complete them.
- Do not turn a single hit directly into an iron rule.
- Do not copy performance numbers into the plan／voice／platform prose.
- Different platform definitions, different maturity or different topics must never be ranked into a win-lose table directly.
- Publish date, weekday and exact minute are only candidate variables; when comparables show high and low results at the same minute, never recommend a fixed golden slot or claim causation.
