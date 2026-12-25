# scribetoany

A transcription CLI for AI agents and people. Turn audio and video files into
text with timestamps or SRT/VTT subtitles, with speaker labels, in about 98
languages, through [ScribeToAny](https://scribetoany.com). Coding agents
(Claude Code, Codex, Cursor, Gemini CLI, OpenClaw) run it like any other
command; the agent skill teaches them the options.

```bash
npm i -g scribetoany          # or: npx scribetoany …
scribetoany auth login        # opens the browser once
scribetoany transcribe meeting.m4a --format srt --speakers
```

Agent skill: `npx skills add scribetoany/skills --skill scribetoany`.

## Commands

| Command | |
|---|---|
| `auth login [--no-browser]` | Sign in with your ScribeToAny account (OAuth in the browser) |
| `auth logout` | Revoke the token and forget it |
| `auth status` | Show the signed-in account |
| `transcribe <file\|url>…` | Upload (or import a public link), wait, save `./<name>.<format>` |
| `get <id> [--wait]` | Save a finished transcript in any format |
| `list [--query q] [--limit n]` | Recent transcripts |
| `usage` | Plan, files today, minutes left this month |

Run `scribetoany --help` for every option. Results go to stdout, progress to
stderr; `--json` gives machine-readable output.

Names, brands and technical terms are easier to get right when you list them:
`--vocabulary "Kubernetes, Siobhan Nguyen"` (up to 30, separated by commas).
Chinese speech comes out in Simplified characters unless you add
`--chinese-script traditional`.

Exit codes: 0 ok, 2 bad input, 3 not signed in, 4 plan limit, 5
transcription failed, 6 network or server error, 7 not ready yet.

The free plan shows the first 30 minutes of a file. When the rest is already
transcribed, the CLI says so (in `--json`: `planLimit.fullReady`). Open it on
the transcript's page, then run `scribetoany get <id> --force` to save all of
it; nothing is uploaded or transcribed again.

When ScribeToAny couldn't tell which language is spoken, the CLI says so on
stderr (and in `--json` as `languageUncertain` / `languageNotice`): run it
again with `--language <code>`. An unsure detection is a common reason for a
failed job or a garbled transcript.

## Sign-in and credentials

`auth login` opens ScribeToAny in your browser, where you sign in and allow
"ScribeToAny CLI" (OAuth with PKCE; the browser hands the result back to the
CLI on your own machine).
Tokens are stored in `~/.config/scribetoany/credentials.json` (mode 0600;
`%APPDATA%\scribetoany` on Windows). The access token lasts an hour and is
refreshed automatically; the refresh token expires after 30 days unused.

Environment: `SCRIBETOANY_BASE_URL` (server), `SCRIBETOANY_TOKEN` (use this
access token instead of the stored one), `SCRIBETOANY_CONFIG_DIR`.
