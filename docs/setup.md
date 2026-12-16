# Setup

## 1. Install the skill

Clone the repo and copy `social-post/` to one of these locations (copy it, do not symlink it):

- Codex: `~/.codex/skills/social-post/`
- Claude Code: `~/.claude/skills/social-post/`

Windows PowerShell (Codex):

```powershell
git clone https://github.com/binbalenci/claude-skill-social-post.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse ".\claude-skill-social-post\social-post" "$env:USERPROFILE\.codex\skills\social-post"
```

## 2. Create your private working files

Run this in the installed `social-post/` directory:

```powershell
Copy-Item style_profile.example.md style_profile.md
Copy-Item content_plan.example.md content_plan.md
```

Neither file, nor the `data/` folder created later, should ever be committed to a public fork.

## 3. Initialize your voice and content plan

Tell the agent, in order:

```text
Learn my Facebook style
Plan 14 days of social content for me
```

If you want it to read posts from a logged-in social page or actually publish, the environment also needs a tool that can control a browser. Planning, drafting and data analysis do not need a browser.

## 4. Publishing safety gate

After you tell the agent "post something today", it first produces a draft for each platform. Before sending, it should:

1. Show the full body text.
2. Check the platform and the account currently logged in.
3. Get an explicit confirmation in the current conversation.

Without confirmation it does not publish, and it never logs in for you, changes privacy settings or deletes posts.

## 5. Log performance

First copy the example bundle and replace it with your own numbers:

```powershell
Copy-Item references/outcome-bundle.example.json my-outcome.json
python scripts/log_outcome.py my-outcome.json
```

The first command is a dry run only. Write only after you have checked the content:

```powershell
python scripts/log_outcome.py my-outcome.json --write
python scripts/social_data.py validate
```

When you later append a snapshot for the same post, the bundle may omit `post` and keep only the new `snapshot`; old snapshots are never overwritten.

## 6. Compare series and rules

```powershell
python scripts/social_data.py summary --series your-series-id
python scripts/build_rule_registry.py --write
python scripts/self_test.py
```

Compare only snapshots of similar maturity. If the story, first frame, copy and publish time change together, they must be listed as a confound and cannot be called a clean A/B test.

## Troubleshooting

- `invalid published_at`: the time must use ISO 8601 and include an offset, for example `2026-08-11T19:49:00+08:00`.
- `unknown post_id`: the first write needs `post` + `snapshot`; only appending a snapshot may omit `post`.
- Risk of posting to the wrong account: take a screenshot or read the compose screen before publishing, and have the user confirm the account.
- Platform UI redesign: re-read the current DOM／accessibility state and update the matching platform reference or `references/chrome-comment-adapter.md`; do not treat old CSS selectors as a long-term contract.
- P5 scan rejected: first use `browser-scan-request` to write the current session, account, post and deadline into the local ledger, then have the scan receipt bind back to the printed request ID; never let Chrome declare the scope itself.
- On macOS, if `self_test.py` or `workbench_test.py` fails with "linked workspace is not supported", set `TMPDIR` to a resolved path such as `/private/tmp/sp-test` (`/var` is a symlink).
