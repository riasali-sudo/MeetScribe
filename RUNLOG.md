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

## M2: install and tests. DONE: installs, but there are no tests and the app does not start

| Check | Result |
|---|---|
| `pip install -r requirements.txt` (Python 3.13) | Passes |
| `pytest` | **0 tests collected. The repository has no tests.** |
| Known vulnerabilities (`pip-audit`) | None found |
| `import api.main` (the dashboard and API) | **Fails** |
| Other 11 modules | Import correctly |

Faults found:

1. **The dashboard and API cannot start.** `api/routes.py`, `api_download_transcript`: FastAPI rejects
   the return annotation. It fails the same way on the newest version and on 0.109.0, the oldest the
   project allows, so this is an original bug, not ageing.
2. **The three dashboard pages return error 500** once fault 1 is bypassed. `api/routes.py` uses an
   old `TemplateResponse` argument order that current Starlette no longer accepts.
3. **The Docker build should fail.** `Dockerfile` uses Debian bookworm but installs `libasound2t64`,
   which bookworm does not have. Confirmed from Debian's package index; the build itself was not run.
4. **No login.** The API listens on all interfaces, allows any origin, and lets anyone who can reach
   it read or delete transcripts and send a bot to a meeting.

In a scratch copy with faults 1 and 2 patched, 13 of 13 smoke requests behaved as expected
(pages, search, three download formats, bad-format rejection, delete). Those patches are not in this branch.

## M3: transcribe a generated sample. DONE, works

Sample: 19 seconds of computer-generated speech, two synthetic voices, 37 words. No real person's voice.
Audio files were kept out of the repository.

| Test | Result |
|---|---|
| Transcribe, fresh install exactly as `requirements.txt` allows | **Fails**: `TypeError` in audio decoding |
| Transcribe, with PyAV held below 19 (18.1.1, 17.1.0, 16.1.0 and 15.1.0 open audio; 15.1.0 used for the full run) | **0 word errors in 37**, about 5 seconds on CPU, `small` model |
| Full chain: local web page in Chromium, virtual sink, project recorder, transcriber | **0 word errors in 37** |
| Same chain without the `PULSE_SERVER` variable | **Silent recording, no error raised** |
| Tell the two voices apart | **Fails**: both labelled "Speaker 1" despite a 3-second gap |

More faults found:

5. **A fresh install cannot transcribe.** `requirements.txt` has no upper limits. The newest PyAV (19.2.0)
   dropped an option that faster-whisper 1.2.1 uses.
6. **Recordings can be silently empty.** In this test environment Chromium reached the virtual sink only when
   `PULSE_SERVER` was set. The GitHub workflow sets it; `docker-entrypoint.sh`
   and `scripts/start_virtual_devices.sh` do not. Not tested inside Docker.

Not tested: joining Webex, Zoom or Google Meet. The rules of this run forbid joining a meeting, so whether
the bot can still get into one is **UNVERIFIED**. Those page selectors were last changed in March 2026.
