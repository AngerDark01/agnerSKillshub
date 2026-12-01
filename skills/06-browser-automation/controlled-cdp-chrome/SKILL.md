---
name: controlled-cdp-chrome
description: Route controlled CDP Chrome requests to the AI browser profile workflow. Use when the user says 受控 CDP Chrome、受控谷歌浏览器进程、打开一个受控 CDP 的谷歌浏览器、AI 使用我的登录态、共享登录态、不要和默认 Chrome 冲突、browser persona/profile, or asks to start/reuse a CDP Chrome browser with persistent login. Prefer this over raw chrome-cdp unless the user explicitly asks for the old chrome-cdp skill or low-level CDP commands.
---

# Controlled CDP Chrome

## Purpose

This is a routing alias for the AI-controlled Chrome profile system. It exists so common phrases like "受控 CDP 谷歌浏览器进程" trigger the reusable profile workflow instead of the older raw `chrome-cdp` workflow.

## Route

1. For first-time setup, new machine, new persona, missing config, or login initialization, load and follow:
   `C:\Users\12074\.codex\skills\ai-browser-profile-init\SKILL.md`
2. For opening a site, reusing login state, auto-starting Chrome, listing tabs, or checking login in an existing profile, load and follow:
   `C:\Users\12074\.codex\skills\ai-browser-profile-use\SKILL.md`
3. Use raw `chrome-cdp` only after the correct AI browser profile is selected, or when the user explicitly asks for raw `chrome-cdp`.

## Decision Rule

- Config missing: initialize with `ai-browser-profile-init`.
- Config present: use `ai-browser-profile-use`.
- User says "用旧的 chrome-cdp" or asks for direct CDP eval/click/screenshot on a known target: raw `chrome-cdp` is acceptable.

## Config

The shared profile registry is:

`C:\Users\12074\.codex\ai-browser-profiles.json`

Do not store passwords, cookies, tokens, local storage, or account identifiers in that file.
