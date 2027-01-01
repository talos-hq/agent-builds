# AGENTS.md

Instructions for agents working in `talos-hq/agent-builds` (`CLAUDE.md` imports this file).

**Looking for a build?** Start with the table in [`README.md`](README.md), then grep `builds/`.

## Layout

```
README.md                  the index, one row per build
builds/<slug>/README.md    our summary: the answer, the setup, symptoms and fixes, caveats
builds/<slug>/report.md    the original report, unedited (when someone else wrote it)
```

Name the slug `<model>-<machine>-<memory>`, for example `qwen4-35b-a3b-mac-mini-m5-pro-48gb`.
Configs and logs go in the same directory.

## Adding a build

1. Search first. New results for the same model and machine update the existing build.
2. Copy the frontmatter from an existing build. Keep it flat, and quote strings. `description`
   states the result, not just the topic.
3. Put the recommendation first. Include rejected options and exact versions.
4. List problems by the symptom or error text someone would search for.
5. Add a row to the table in `README.md`. A build that isn't in the table isn't finished.

## Rules

- **Never name the customer** or include their hostnames, accounts, tokens or private paths. If
  a report contains any, redact them, mark each redaction, and say so in the summary.
- **Otherwise leave `report.md` as received.** Our corrections and doubts go in the summary,
  labelled as ours.
- **Set `verified_by_talos: true` only after we have reproduced the result**, and say how.
- **Date every result.** Engine versions go stale quickly.
