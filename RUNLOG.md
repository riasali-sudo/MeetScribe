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

## M4: Florida consent and recording law. DONE

Research notes, not legal advice. Statutes were read on the Florida Legislature's site (2026 Florida Statutes)
and govinfo. Court opinions were read on CourtListener, which republishes them.

| Point | Source |
|---|---|
| **Everyone must agree first.** Recording a wire, oral or electronic communication is lawful for a private person when "all of the parties to the communication have given prior consent". | [s. 934.03(2)(d)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.03.html) |
| A "wire communication" is a transfer containing the human voice, carried even partly by wire or cable. | [s. 934.02(1), (18)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.02.html) |
| Breaking the rule is generally a third-degree felony: up to 5 years in prison and a $5,000 fine. | [s. 934.03(4)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.03.html), [s. 775.082(3)(e)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0700-0799/0775/Sections/0775.082.html), [s. 775.083(1)(c)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0700-0799/0775/Sections/0775.083.html) |
| A recorded person can sue for actual damages (at least $100 a day or $1,000, whichever is higher), punitive damages and attorney's fees. | [s. 934.10(1)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.10.html) |
| An unlawful recording generally cannot be used as evidence in Florida proceedings. | [s. 934.06](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.06.html) |
| Federal law needs only one party's consent, unless the purpose is a crime or tort. Meeting the federal rule does not meet Florida's: relying on it is expressly excluded from Florida's good-faith defense. | [18 U.S.C. 2511(2)(d)](https://www.govinfo.gov/link/uscode/18/2511), [s. 934.10(2)(c)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.10.html) |
| For in-person speech, the law protects only a reasonable expectation of privacy. That test comes from the definition of "oral communication". Do not assume it excuses recording an online call. | [State v. Inciarrano, 473 So. 2d 1272 (Fla. 1985)](https://www.courtlistener.com/opinion/1093944/state-v-inciarrano/) |
| Recording from another state: Florida appeal courts disagree on whether that alone lets someone be sued in Florida. | No: [Kountze v. Kountze, 996 So. 2d 246 (2d DCA 2008)](https://www.courtlistener.com/opinion/1717488/kountze-v-kountze/). Yes: [France v. France, 90 So. 3d 860 (5th DCA 2012)](https://www.courtlistener.com/opinion/5059727/france-v-france/) |
| A bot being visible in the participant list may not prove consent. A federal court in California declined to infer it at an early stage, when considering a Washington State claim. It is not a Florida ruling or a finding of liability. | [In re Otter.AI Privacy Litigation, order of Aug. 13, 2026](https://www.govinfo.gov/content/pkg/USCOURTS-cand-5_25-cv-06911/pdf/USCOURTS-cand-5_25-cv-06911-1.pdf) |
| A Florida decision applying chapter 934 to an AI meeting bot. | **UNVERIFIED**: none found in a limited search |
| Whether staying on a call after a recording notice counts as consent in Florida. | **UNVERIFIED** |
| Extra rules for health, employment, education or out-of-state participants. | **UNVERIFIED**: not researched |

**What this means for the bot:** it has no consent step. The code gives no recording notice, asks nobody, and
includes measures to hide that it is automated (`bot/stealth.py`). Safe practice for any tool: say at the start
that the call is recorded, get a clear yes from everyone, ask again when someone joins late, and stop if anyone objects.

## M5: verdict. DONE

**Make it private now. Do not revive it. Archive it once it is private.**

| | MeetScribe | Otter | Fireflies | Zoom |
|---|---|---|---|---|
| Works today | Transcriber only, after a fix; app does not start | Yes | Yes | Yes |
| Platforms | Webex, Zoom, Meet (joining UNVERIFIED) | Zoom, Teams, Meet | Zoom, Meet, Teams, **Webex** | Zoom; summaries also for Meet and Teams |
| Speaker names | No; merged two voices in the test | Yes | Speaker analytics listed | UNVERIFIED |
| Summaries and action items | No | Yes | Yes (limited on free plan) | Yes (limited on free plan) |
| Consent help | None | Recording-disclaimer email and Teams permission capture listed; plan availability not checked | Email before the meeting and chat message on joining | In-product notices |
| Cost | Free, plus your upkeep | Free tier; paid from $8.33 a month, billed yearly | Free tier; paid from $10 a month, billed yearly | Limited free; Pro $14.16 a month, billed yearly |

Sources: [Otter pricing](https://otter.ai/pricing), [Fireflies pricing](https://fireflies.ai/pricing),
[Fireflies on Webex](https://guide.fireflies.ai/articles/9051677570-how-to-invite-fireflies-to-a-webex-meeting),
[Fireflies notices](https://fireflies.ai/blog/how-to-invite-the-fireflies-ai-notetaker),
[Zoom summaries](https://zoom.com/en/products/ai-assistant/features/ai-note-taking/meeting-summary),
[Zoom AI controls](https://library.zoom.com/ai/ai-whitepaper/administrative-controls).
Vendor claims were read, not tested. Which plan the owner has was not confirmed.

Why:

- **Private:** the files and history hold personal details, and the recording workflow would publish
  meeting links, audio and transcripts while the repository is public.
- **Not revive:** six faults, no tests, no login, no consent step, and page selectors that need constant upkeep.
  Fireflies already covers Webex, which was this project's main advantage.
- **Worth keeping:** the transcriber. It was word-perfect on clean synthetic audio and runs locally, so audio
  need not go to a vendor. A small "transcribe a file I already have permission to use" tool is the only part worth reusing.

Order matters: change visibility first, then archive, because an archived repository is read-only.
Going private does not recall copies that others have already made.

Nothing was made private, archived, deleted or rewritten in this run. Those are the owner's decisions.
