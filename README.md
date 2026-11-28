# AngerDark01 Skill Hub

Personal AI agent skills managed through `skillshare`.

## Layout

```text
skills/       Categorized skillshare source, grouped for UI management
templates/    Skill templates
```

`skills/` is the actual skillshare source. Categories are real folders, so the CLI and web UI can manage the hub by group instead of reading a generated flat copy.

## Current Skillshare Source

```text
/home/aseit/桌面/桌面/agener_skillshub/skills
```

Configured target:

```text
codex -> /home/aseit/.codex/skills
mode: copy
target_naming: standard
```

`target_naming: standard` keeps Codex skill folders as clean names such as `skillshare` and `requesting-code-review`, even though the source is grouped under category folders.

## Common Commands

```bash
skillshare status
skillshare list
skillshare diff
skillshare sync --dry-run
skillshare sync --force
skillshare doctor
```

## Web UI

Official skillshare dashboard:

```bash
skillshare ui --port 19420 --no-open
```

Open:

```text
http://127.0.0.1:19420
```

## Publish

Use the existing remote:

```text
git@github.com:AngerDark01/agnerSKillshub.git
```

Normal publish flow:

```bash
git status
git add .
git commit -m "Organize skills by function"
git push origin master
```

Use a normal push unless branch history must also be replaced.

## Codex skills backup (2026-11-29)

The Center now contains 70 categorized skills. Five personal skills were collected
through Skillshare's review inbox and promoted into the existing categories.
The manifest at snapshots/codex-2026-11-29/manifest.json maps all 59 files of the
43 local Codex personal skills to repository paths and SHA-256 hashes.

Existing browser keepalive improvements in the Center remain unchanged. The two
machine-local browser variants are retained separately in that snapshot directory.
Built-in .system skills, accounts, credentials, chats, browser profiles, and raw
Codex configuration are excluded. No sync was applied to the active Codex install.

Current Windows Skills Center:
D:/PROJECT/multiagent_workspcae/skillshare_data/agnerSKillshub/skills

The active repository branch is master (main is an older branch). New clones should
use git clone --branch master https://github.com/AngerDark01/agnerSKillshub.git.
See INSTALL.md for recovery instructions.
