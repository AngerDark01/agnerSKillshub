# Install

This repository is managed by `skillshare`.

## Local Setup

```bash
skillshare init --source /home/aseit/桌面/桌面/agener_skillshub/skills --targets codex --mode copy --no-copy --no-skill
skillshare target codex --mode copy
skillshare target codex --target-naming standard
skillshare sync --force
```

Current local config already points to:

```text
/home/aseit/桌面/桌面/agener_skillshub/skills
```

The source is intentionally categorized. `target_naming: standard` keeps synced Codex skill folders flat and clean.

## Verify

```bash
skillshare status
skillshare list
skillshare doctor
skillshare diff
```

Expected state:

```text
65 skills
codex target synced
no sync drift
```

## Web UI

```bash
skillshare ui --port 19420 --no-open
```

Open:

```text
http://127.0.0.1:19420
```

## Windows / customized Skillshare (2026-11-29)

Clone the existing skills branch:

    git clone --branch master https://github.com/AngerDark01/agnerSKillshub.git

Point config.yaml source and Codex Control Center center_source to the clone's
skills directory, keeping your other local configuration and assignments intact.
The current Windows source is:
D:/PROJECT/multiagent_workspcae/skillshare_data/agnerSKillshub/skills

Use skillshare center status to verify the Center. To upload local Codex edits,
use skillshare collect codex --global --json, review skillshare center inbox,
promote reviewed items and place new entries in existing category folders, then
run skillshare push --global -m "Update personal skills".
Review the entire Git working tree first: push stages repository changes.

For recovery of the 43 skills backed up from Codex, use the manifest in
snapshots/codex-2026-11-29/manifest.json. Each entry gives repository_path,
SHA-256, and destination skill/file relative to your Codex skills directory.
Hashes refer to Git blob bytes; normalize an existing checkout's CRLF to LF for
comparison when needed. Keep existing conflicting files before replacing them.
The two older local browser versions are in snapshots; Center versions retain
existing keepalive improvements. Machine paths inside skills need local review.

The old Linux-only setup above documents the previous installation. There are
now 70 Center skills. On a new installation, consult the installed version's init
and codex help; preview selection before applying a plan. Do not force-sync all
70 skills over an existing personalized Codex installation.
