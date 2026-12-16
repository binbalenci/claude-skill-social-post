# P2 Draft and publish

## Draft context (start small, then add)

1. Read `voice_quick.md` and `current_brief.md`.
2. You must first run `python -B scripts/social_data.py comparables --platform <platform> --content-type <content_type> --surface <surface> --maturity <maturity> --limit 2 --format json`, and actually use the original text and feature fields it returns when choosing the hook, layout, length, keywords, tone, punctuation and CTA. It takes only 2 posts by default, to avoid stuffing the whole library into context. If the result is empty, say plainly that there are no same-cohort samples and never invent a winning rule.
   - The platform, maturity, content type and surface filters must all have values; otherwise `outcome_comparison_allowed:false` and performance must not be used to make choices.
   - The return order only reflects the most recent publishing, `performance_ranked:false`; never call the first post the champion or derive a general viral score.
3. The date, weekday and exact minute in comparables are only for proposing hypotheses to test. They must not be used as a generation score, a causal weight or a fixed golden slot; when the same minute has both high and low counterexamples, never rank copy by time.
4. Find the task-relevant rules in `data/rule_registry.json` and open only the necessary `rules/RNN.md`.
5. Find one target formula in the formula index and open only that formula file; do not read the whole formula library.
6. For X drafts, also read the algorithm boundaries and Social Post usage in `x.md`; do not read the platform UI flow at the draft stage. Check the target platform's UI and limits only after the user confirms they want to actually publish.
7. Read the full `style_profile.md` or a voice Skill the user explicitly named only when re-learning the voice or doing deep imitation.

## ChatGPT Chat／when local data is missing

- When ChatGPT Chat can use the Skill, still follow P2, but first work out whether what you can actually read is the private installed version or only the public GitHub template. The blank fields of the public `voice_quick.md` are not the user's voice. Never claim "done in your format", and never substitute a generic Mode C definition for real samples.
- Without a shell, never pretend to have run `social_data.py comparables`. Instead read the private quick card, the matching `style_profile.md` sections and the original text／screenshots the user provided that you can currently access. Compare qualitatively using samples of the same platform, same surface and same intent, and state plainly that no performance ranking was done. If even private samples are unreadable, first ask for one original post, or ask the user to explicitly select an available private Skill／project source in ChatGPT. At most, deliver a draft labeled "uncalibrated", and never treat it as the author's personal version that can be published directly.
- With a shell but an exact cohort that returns 0 posts, you also must not borrow another surface's length or timing as hard rules. You may borrow the tone and rhythm of similar samples, and list performance and word count only as hypotheses to test.
- When revising the same post, keep the constraints the user has already removed, such as periods, emoji and Markdown emphasis, and do not add them back in later versions. These are that post's explicit revisions, and unless the user asks, they cannot be widened into a permanent ban for all posts.

## Three checks before posting

- Use the structured latest snapshot to judge the previous post's maturity, whether it is still growing, the last three posts' stranger distribution and the topic／intent cooldown. Do not read old performance from `content_plan.md`.
- Confirm the draft's decisions come from comparables of the same platform／maturity／content type／surface. Across cohorts you may list differences only, and must not rank a win-lose table.
- If the user has already stated the topic, assets, platform and "one copy for sync", use it directly and do not ask again.
- Content no-go areas for a personal account／channel are read only from `current_brief.md`; generic platform documents must not hard-code the user's private policy.
- Enable the browser only when the user asks for actual publishing; writing a draft does not need it.

## Producing the draft

1. First decide the single primary goal of this post: stranger reach, discussion, follows, stars, DMs or community conversion.
2. Pick one content archetype, one hook and one CTA; do not stack several formulas into a dashboard.
3. When the user explicitly asks for sync, produce only one canonical copy. A YouTube title may take the first sentence or be given as a separate required title line, but never maintain a second body.
4. For Mode C, first judge whether it is a data／process retrospective, an opinion piece or a series caption; "long-form" does not mean longer is better. Follow the rhythm of actual samples that match that surface, and cut repeated inference, explainer-style exposition and questions forced in to drive engagement. With no same-cohort samples, give a lean, readable draft first and never force another surface's word count or timing onto the target platform.
5. After generating, do a quick QA:
   - The first paragraph can be understood within 5 seconds, with no layered meta.
   - Every number has a source; inference is never written as fact.
   - The tone sounds like `voice_quick.md`, with no consultant or AI-summary voice.
   - There is only one CTA, and no unnecessary hashtags, emoji or external links.
   - Actually count the words, paragraphs, line breaks, punctuation, emoji and Markdown symbols once, and compare item by item against the chosen samples or the format the user stated. If the FB body requires plain text, never insert `**bold**`, headings or analysis notes in the copy.
   - A Reels／Shorts caption never pretends it can rescue in-video retention.
6. If any item fails, rewrite before delivering; never make the user do the first round of cuts for the system.

## Confirmation and publishing

1. Show the user the final copy and the full list of platforms.
2. Get an explicit confirmation in the current conversation; if the user has authorized skipping per-action confirmation for this session, follow SKILL.md.
3. Read this run's target platform reference and its `last_verified`. If the UI／limits may have changed, check the official source first.
4. Publish in order, and report the result and link for each platform. If any platform fails, stop and explain what is done and what is stuck.

## After publishing

- Write the publishing facts to `posts.jsonl` through an outcome bundle; if there are no insights yet you may create an awaiting snapshot, using `null` for missing values.
- Do not update the performance rows in `content_plan.md`. New data goes only into the structured ledgers.
- When the user sends back insights, switch to P3; for cross-post comparison, switch to P4.

## No topic

Only if the user truly has no topic, propose 3 mutually exclusive options based on the current brief: daily observation, a showable result, or a data retrospective. Better to skip than to pad the calendar with a post.
