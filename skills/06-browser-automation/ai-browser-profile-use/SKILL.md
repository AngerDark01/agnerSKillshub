---
name: ai-browser-profile-use
description: Reuse an existing AI-controlled Chrome browser profile and its persistent login state. 优先用于受控 CDP Chrome、受控谷歌浏览器进程、AI 浏览器登录态、共享登录态、浏览器 persona/profile、自动启动已初始化的 CDP Chrome、打开网站但不影响用户默认 Chrome。Use this instead of the raw chrome-cdp skill when the goal is to start or reuse an AI-owned Chrome profile with login state; use raw chrome-cdp only for low-level CDP actions on an already chosen browser.
---

# AI Browser Profile Use

## Purpose

Open and control websites through an initialized AI Chrome profile while keeping the user's normal Chrome separate. Treat the AI browser profile as a shared local resource for the same Windows user across projects and tasks.

## Routing Rule

When a request mentions controlled CDP Chrome, 受控 CDP, 受控谷歌浏览器, AI browser login state, shared login state, persona/profile, or "do not conflict with my default browser", use this skill before `chrome-cdp`. The raw `chrome-cdp` skill is only for direct low-level CDP operations after the correct browser/profile has already been selected.

## Core Rules

- Read the global profile config before launching Chrome.
- If the current project has `cdp-browser.config.json` and `controlled_chrome.py`, prefer that project CDP pool for browser automation in that project.
- Do not use or inspect the user's default Chrome unless explicitly asked.
- Reuse an existing configured AI Chrome instance when healthy.
- Start Chrome only with the configured dedicated `userDataDir`.
- If a port is occupied by an unrelated process, choose a new free port and update the config.
- Never kill a process unless its command line contains the configured `userDataDir`.
- Do not print account emails, cookies, tokens, or other sensitive values unless the user explicitly asks for that exact information.

## Project CDP Pool

When a workspace contains both `cdp-browser.config.json` and `controlled_chrome.py`, treat it as a project-local browser resource pool:

1. Read `cdp-browser.config.json`.
2. Select an environment by URL, `allowedSites`, `tags`, aliases, and labels:

```powershell
python controlled_chrome.py pool-select --url <url>
```

3. Before stateful or long-running work, acquire a lock:

```powershell
python controlled_chrome.py pool-acquire --url <url> --task "<short task>"
```

4. Use the acquired environment for `pool-open`, `pool-list`, and low-level CDP work.
5. Refresh the lock during long work with `pool-heartbeat`.
6. Release the lock with `pool-release` when finished.
7. Do not use an environment whose lock is active unless the user explicitly asks you to take over or the lock is stale.
8. `pool-open` opens a tab in the existing environment window by default; use `--new-window` only when a separate window is required.
9. If the selected environment has `loginRequired` or `loginChecks`, run `pool-login-check --pause-on-logout` before relying on logged-in state. If it reports logged out, pause and ask the user to log in manually in that Chrome window.

## Config Discovery

Resolve the config path in this order:

1. `$env:CODEX_HOME\ai-browser-profiles.json` when `CODEX_HOME` is set.
2. `$HOME\.codex\ai-browser-profiles.json`.

If the config is missing, stop and use `$ai-browser-profile-init` to create a profile first.

## Select a Profile

1. If the user names a persona/profile, use that profile.
2. If the user provides a URL, choose a profile whose `allowedSites` matches the hostname.
3. If exactly one initialized profile exists, use it.
4. If multiple profiles match and the user did not choose, ask one concise question.

Common persona names:

- `shared-google`: Google, GitHub, and broad authenticated browsing.
- `github-work`: GitHub-focused work.
- `research`: logged-in research/documentation sites.
- `no-login-sandbox`: isolated browsing without sensitive sessions.

## Ensure Browser Running

Given `chromePath`, `userDataDir`, `profileDirectory`, and `preferredPort` from config:

1. Check whether the preferred port is healthy:

```powershell
curl.exe -s "http://127.0.0.1:<port>/json/version"
curl.exe -s "http://127.0.0.1:<port>/json/list"
```

2. Confirm the port owner belongs to the configured profile:

```powershell
Get-NetTCPConnection -LocalPort <port> -ErrorAction SilentlyContinue |
  Select-Object LocalAddress,LocalPort,State,OwningProcess

Get-CimInstance Win32_Process -Filter "name = 'chrome.exe'" |
  Where-Object { $_.CommandLine -like '*<userDataDir marker>*' } |
  Select-Object ProcessId,ParentProcessId,CreationDate,CommandLine
```

3. If healthy and owned by the configured `userDataDir`, reuse it.
4. If the port is occupied by another process, select a new free port and update the profile entry.
5. If no healthy instance exists, launch Chrome:

```powershell
Start-Process -FilePath '<chromePath>' -ArgumentList @(
  "--remote-debugging-address=127.0.0.1",
  "--remote-debugging-port=<port>",
  "--user-data-dir=<userDataDir>",
  "--profile-directory=<profileDirectory>",
  "<initialUrl>"
)
```

6. Wait until `/json/version` responds before continuing.

## Open a URL

Use CDP's HTTP endpoint:

```powershell
curl.exe -s -X PUT "http://127.0.0.1:<port>/json/new?<encoded-url>"
curl.exe -s "http://127.0.0.1:<port>/json/list"
```

Return the page target id and URL. If a site is already open and the user wants reuse, navigate that target instead of creating another tab.

## Login Check

When the task requires login:

1. Open a configured `loginCheckUrls` page or the target site.
2. Evaluate only coarse login signals, such as whether a "Sign in" button is present or an account menu exists.
3. Report `logged in`, `not logged in`, or `uncertain`.
4. If login is missing, ask the user to complete login manually in the AI Chrome window, then retry the check.

## Updating Memory

After successful use, update non-secret fields in the global config when useful:

- `preferredPort` if a new port was selected.
- `lastUsedAt`.
- `lastHealthyUrl`.
- New `allowedSites` only when the user intent clearly implies this profile should own that site.

Do not store cookies, local storage, tokens, passwords, page contents, or account identifiers in the config.

## Completion Output

Report:

- Profile/persona used.
- Main Chrome PID if known.
- CDP port.
- Opened URL and target id.
- Login status if checked.
- Any config update made.
