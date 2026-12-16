# social-post skill (English fork)

> **This is an English-language fork** of [Hao0321/claude-skill-social-post](https://github.com/Hao0321/claude-skill-social-post), created by Hao (駱君昊) and released under the MIT License. All credit for the design and engine goes to the original author. This fork is not affiliated with or endorsed by them.
>
> **What this fork changes:** the drafting core is translated into English (`SKILL.md`, the voice／brief／profile／plan templates, formulas F1–F5, rules R01–R08 and the P0／P2／P3–P4 reference docs), and the skill description now triggers on English requests. The code, data schemas and tests are unchanged apart from three archive-split scripts that now accept English headings. The original Chinese README is kept as [README.zh-TW.md](README.zh-TW.md), including its detailed v2.4–v2.5.1 release notes; the English release history is in [CHANGELOG.md](CHANGELOG.md).

A social media content skill you can install into Claude Code or Codex (a trimmed ChatGPT Chat version also exists). It can learn your local voice, plan content, draft platform-specific posts, publish after you confirm, manage FB／IG／Threads comments through your logged-in Chrome under tight controls, and store cross-platform insights as verifiable structured data.

## Platform coverage

| Capability | Facebook | Instagram | Threads | X | YouTube |
|---|---|---|---|---|---|
| Learn voice, plan, draft (P0–P2) | yes | yes | yes | yes | captions |
| Log and learn from outcomes (P3–P4) | yes | yes | yes | yes | yes |
| Publish via logged-in Chrome (P2, after your confirmation) | yes | yes | yes | strategy notes only | no |
| Comment operations (P5) | limited | limited | limited | no | no |

## Known limitations of this fork

- **Comment operations (P5) are not usable on an English-language Meta UI.** The Chrome reader/surface scripts match **Traditional Chinese** UI labels (for example `留言`, `回覆`, `查看更多`, `載入中`). They have not been translated or tested against English Facebook, Instagram or Threads. Leave `live_browser_actuation_enabled` at `false` in `references/comment-policy.json`.
- Full auto-reply is not finished upstream for any platform, and only one Instagram canary reply has been verified live. Publishing needs explicit per-turn confirmation.
- The local workbench GUI labels (`workbench_contract.py`) are still Chinese. Plain chat does the same job.
- `chatgpt-socialpost/SKILL.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `ROADMAP.md` and the platform-specific comment docs are not translated.
- `scripts/sync_public.py` can overwrite the translated managed files (`SKILL.md`, `references/generate_and_publish.md` and others listed in `social-post/.social-post-managed.json`) with upstream's Chinese versions. Do not run it against upstream without re-merging the translation.

## Install

```bash
git clone https://github.com/binbalenci/claude-skill-social-post.git
```

Claude Code (macOS／Linux). **Copy** the folder; do not symlink it, because the workbench and governance code reject a linked workspace:

```bash
mkdir -p ~/.claude/skills
cp -R claude-skill-social-post/social-post ~/.claude/skills/social-post
```

Codex: copy to `~/.codex/skills/social-post/` instead. Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse ".\claude-skill-social-post\social-post" "$env:USERPROFILE\.claude\skills\social-post"
```

First use: create your local-only personal files.

```bash
cd ~/.claude/skills/social-post
cp style_profile.example.md style_profile.md
cp content_plan.example.md content_plan.md
```

Then edit `voice_quick.md` and `current_brief.md` and replace every angle-bracket placeholder with your own direction. The governance bootstrap refuses to lock a `voice_quick.md` that still contains `<your …>` placeholders.

After your own voice, rules and installed F formulas are set up, explicitly create the local initial contract. This does not learn any author's voice from the public template:

```bash
python3 -B scripts/social_governance.py bootstrap --write
python3 -B scripts/social_governance.py status
python3 -B scripts/social_governance.py channels
```

Use `bootstrap` only once. Afterwards, new hit cases go through candidate → author review → separate enablement instead of editing the source files. If a source drifts, do not hide it by re-initializing. The contract, learning records, candidates and review events live only in the local `data/` folder; never commit them to a public repo. See [writing governance](social-post/references/writing-governance.md).

Requires Python 3.10+ (and Node.js 22 for the JavaScript tests). On macOS, if you run the test suites, point `TMPDIR` at a resolved path (for example `TMPDIR=/private/tmp/sp-test`), because `/var` is a symlink and the guard rejects linked paths.

## Using it in English

Just talk to Claude Code. Examples:

- "Draft a Facebook post about <topic> in my voice."
- "Plan my next week of posts."
- "Log the performance of this post" (paste the insights).
- "Compare my last five posts and find patterns."
- "Learn my style from these samples."

`SKILL.md` has the English triggers; before routing it says which Mode it is running.

## Six modes

| Mode | Use |
|---|---|
| P0 Plan | Plan content and experiments |
| P1 Learn Voice | Learn your local voice from samples you authorize |
| P2 Draft／Publish | Draft; publish only after confirmation in the current turn |
| P3 Log Outcome | Store posts, snapshots, account overviews and corrections |
| P4 Optimize Patterns | Compare across posts／platforms after aligning maturity |
| P5 Comment Ops | Scan, draft and approve comment replies via Chrome; live replies need a separate canary unlock (see limitations above) |

## Local workbench

A local GUI (Chinese labels) that builds task prompts to paste into your AI. It does not call the AI itself. From the repo root:

```bash
python3 -B social-post/scripts/workbench.py
```

Open http://127.0.0.1:8766. It listens on localhost only. See [the workbench guide](social-post/references/workbench.md).

## Outcome quick start

```bash
export PYTHONUTF8=1
python3 social-post/scripts/log_outcome.py social-post/references/outcome-bundle.example.json   # dry run
python3 social-post/scripts/social_data.py validate
python3 social-post/scripts/social_data.py coverage
```

Add `--write` to `log_outcome.py` only when you really want to write. To correct an existing event, see [`correction-bundle.example.json`](social-post/references/correction-bundle.example.json). Full setup walkthrough: [docs/setup.md](docs/setup.md).

## Privacy boundary

The public repo contains only schemas, tools, anonymous rules and examples explicitly marked fictional. Never commit:

- `style_profile.md`, `content_plan.md`, `drafts/`
- real outcome／correction rows in `data/*.jsonl` (these paths are already in `.gitignore`)
- real comments, authors, replies or scan targets in `comment_events.jsonl`, `reply_events.jsonl`, `browser_scan_requests.jsonl`
- raw insight screenshots, caption archives, account names, personal paths
- `.rd` receipts／canonical ledger
- cookies, sessions, access tokens, browser profiles, login data
- rules, formulas or cases promoted from private data

## Verification

```bash
export PYTHONUTF8=1
python3 tools/check_public_contribution.py
python3 -m unittest discover -s tools -p "test_*.py"
python3 social-post/scripts/social_data.py validate
python3 social-post/scripts/social_data.py coverage
python3 social-post/scripts/self_test.py
python3 -B social-post/scripts/workbench_test.py
node social-post/scripts/workbench_architecture_test.mjs
```

## Contributing and upstream

Upstream project, issues and discussions: https://github.com/Hao0321/claude-skill-social-post. The upstream maintainer keeps sole governance over that repository (see [GOVERNANCE.md](GOVERNANCE.md), in Chinese). This fork is independent.

## License

[MIT](LICENSE). Copyright (c) 2026 Hao0321 contributors. This fork keeps the original copyright and permission notice unchanged, as the license requires. Translations and fork-specific changes are contributed under the same MIT terms.
