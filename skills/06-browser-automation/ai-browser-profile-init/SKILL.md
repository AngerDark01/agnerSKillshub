---
name: ai-browser-profile-init
description: Initialize reusable AI-controlled Chrome browser profiles with persistent login state. 优先用于首次配置受控 CDP Chrome、AI 专用谷歌浏览器、共享登录态、浏览器 persona/profile、初始化 CDP user-data-dir、新人傻瓜式配置、让 AI 使用登录态但不冲突默认浏览器。Use this instead of raw chrome-cdp when setup, login persistence, profile isolation, or reusable AI browser environments are involved.
---

# AI Browser Profile Init

## Purpose

Create a dedicated Chrome `user-data-dir` for AI use, guide the user through one manual login, and record a non-secret global profile entry so future tasks can reuse the same login state without touching the user's default Chrome.

## Routing Rule

When a request is about first-time setup, 初始化, 配置, 新人使用, shared login state, or creating a controlled CDP browser profile/persona, use this skill before `chrome-cdp`. Raw `chrome-cdp` does not define login persistence or profile registry behavior.

## Core Rules

- Never use the default Chrome user data dir for CDP automation.
- Never copy passwords, cookies, tokens, or a live default profile as the main login strategy.
- Never kill or restart a Chrome process unless its command line contains the configured AI `userDataDir`.
- Store only non-secret metadata: profile name, paths, port preference, allowed sites, and health-check URLs.
- Let the user perform login and MFA manually in the opened Chrome window.
- Prefer one AI browser profile per persona or risk boundary, such as `shared-google`, `github-work`, `research`, or `no-login-sandbox`.

## Global Config

Resolve the config path in this order:

1. `$env:CODEX_HOME\ai-browser-profiles.json` when `CODEX_HOME` is set.
2. `$HOME\.codex\ai-browser-profiles.json`.

Use this schema:

```json
{
  "schemaVersion": 1,
  "profiles": {
    "shared-google": {
      "displayName": "Shared Google",
      "chromePath": "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe",
      "userDataDir": "C:\\Users\\USER\\AppData\\Local\\AIChromeProfiles\\shared-google",
      "profileDirectory": "Default",
      "preferredPort": 9333,
      "allowedSites": ["google.com", "accounts.google.com", "github.com"],
      "defaultUrls": ["https://www.google.com/"],
      "loginCheckUrls": ["https://myaccount.google.com/", "https://github.com/"],
      "status": "initialized",
      "notes": "User signs in manually once inside this controlled Chrome profile."
    }
  }
}
```

## Initialization Workflow

1. Inspect the existing global config. If the requested persona already exists, summarize it and ask before overwriting only if a destructive change would be required.
2. Choose a persona name. If the user does not specify one, use `shared-google` for Google/GitHub style shared login tasks.
3. Find Chrome:
   - Windows candidates:
     - `C:\Program Files\Google\Chrome\Application\chrome.exe`
     - `C:\Program Files (x86)\Google\Chrome\Application\chrome.exe`
     - `$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe`
4. Choose a dedicated profile path. On Windows prefer:
   - `$env:LOCALAPPDATA\AIChromeProfiles\<persona>`
   - If the current project already has a deliberate `.chrome-cdp\user-data\<persona>` convention, reuse it only when the user wants project-local storage.
5. Choose a port. Start with the requested or configured port; otherwise use `9333`, then increment until a free port is found. If a port is occupied by an unrelated process, choose another port instead of killing anything.
6. Launch Chrome with a non-default profile:

```powershell
$chrome = 'C:\Program Files\Google\Chrome\Application\chrome.exe'
$userDataDir = "$env:LOCALAPPDATA\AIChromeProfiles\shared-google"
$port = 9333
New-Item -ItemType Directory -Path $userDataDir -Force | Out-Null
Start-Process -FilePath $chrome -ArgumentList @(
  "--remote-debugging-address=127.0.0.1",
  "--remote-debugging-port=$port",
  "--user-data-dir=$userDataDir",
  "--profile-directory=Default",
  "https://accounts.google.com/"
)
```

7. Wait for CDP readiness:

```powershell
curl.exe -s "http://127.0.0.1:9333/json/version"
curl.exe -s "http://127.0.0.1:9333/json/list"
```

8. Ask the user to sign in manually in the opened Chrome window. Do not request passwords or MFA codes in chat.
9. After the user confirms login, run a light login check. Prefer boolean checks and avoid printing account identifiers unless the user explicitly asks.
10. Write or update the global config entry with `status: "initialized"`, the selected paths, preferred port, allowed sites, and login check URLs.

## Login State Model

The login state lives in the dedicated Chrome profile directory. Future AI runs reuse it by launching the same `userDataDir`. This is reliable for the same machine and same Windows user. It is not a portable cross-machine login sharing mechanism.

## Completion Output

Report:

- Persona name.
- `userDataDir`.
- Preferred CDP port.
- Whether CDP responded.
- Whether login appears ready or still needs manual user action.
- Exact next command or instruction for using `$ai-browser-profile-use`.
