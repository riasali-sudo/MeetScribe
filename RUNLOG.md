# RUNLOG: repository health check, 2027-01-01

Findings give path and kind only. No values are written here.
No application code was changed. No meeting was joined and no person was recorded.

## M1: history scan. DONE, with findings

Scope: every commit on every branch, all file versions, commit messages and author
metadata, unreachable objects, GitHub Actions runs and artifacts.
Tools: gitleaks 8.21.2 (all history, redacted) and a custom personal-detail pattern scan.

**Secrets: none found** (gitleaks: no leaks; pattern scan: no keys, tokens, passwords or private keys).

**Personal details: found.**

| Where | Kind | In current files? | In history? |
|---|---|---|---|
| `bot/engine.py` (docstring of `_extract_meeting_id`) | Organization-specific Webex site name | Yes | Yes, 4 commits |
| `bot/engine.py` (same docstring) | Personal meeting-room handle | Yes | Yes, 4 commits |
| `bot/engine.py` (same docstring) | Shortened meeting identifier (prefix only; not a usable link) | Yes | Yes, 4 commits |
| Commit author and committer metadata | Personal name and computer hostname | n/a | Yes, 16 commits |
| `LICENSE` | Copyright line (not assessed as a leak) | Yes | Yes |

Checked and harmless: sample addresses in `bot/platforms/webex.py`, `README.md` and
`dashboard/templates/join.html` are placeholders; IP addresses are bind-all or browser versions.

Actions: the API returned 0 workflow runs and 0 artifacts, so no meeting link, recording or
transcript is exposed there now. Runs deleted earlier, and copies made by others, cannot be checked.
Actions caches could not be checked (access refused).

**Standing risk:** `.github/workflows/run_bot.yml` takes the meeting link as an input, prints it to the
log, and uploads the audio (30 days) and transcript (90 days) as artifacts. In a public repository,
other people can read those. Do not run it while this repository is public.
