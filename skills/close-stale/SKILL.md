---
name: close-stale
description: Close stale iOS simulators and stop Claude desktop chats that have sat idle too long but still hold a running process. Use when the user says "close stale sims", "close stale chats", "clean up running sessions", "kill stale stuff", or types /close-stale. Optional arg is the idle cutoff in hours (default 6).
---

# Close stale sims and chats

Free the Mac from leftovers without touching anything mid-work. Don't ask before acting: the user wants this done on command. Idle cutoff for chats: the arg in hours, default 6.

## 1. Survey (one pass, in parallel)

- `xcrun simctl list devices booted`
- `pgrep -fl 'xcodebuild|XCTest|xctest' | cut -c1-150` (ignore long-lived MCP servers such as `xcodebuildmcp ... mcp`; those are idle, not builds)
- `mcp__ccd_session_mgmt__list_sessions` with `limit: 60` (Claude desktop app only; load it via ToolSearch first if deferred)

## 2. Simulators

- Skip a sim only if a build or test is running on it, or a chat with `isRunning: true` / `state: "working"` is using it. Say why.
- Otherwise: `xcrun simctl shutdown all` (or per-UDID for just the stale ones), then `osascript -e 'quit app "Simulator"'`. Confirm with `xcrun simctl list devices booted`.
- Shutdown only; never erase or delete simulators.

## 3. Claude chats: stop, don't archive, don't ask

- Stop a chat when all hold: `live: true`, `isRunning: false`, `state` is not `working` or `needs_input`, and `lastActivityAt` is older than the cutoff. `list_sessions` already excludes the current chat.
- Stop it by ending its process: check `ps -o command= -p <pid>` shows the Claude Code binary (`.../claude.app/Contents/MacOS/claude ... --output-format stream-json`), then `kill -TERM <pid>`. Confirm with `ps -p <pid>` and a second `list_sessions` (it should show `live: false`).
- This keeps the chat in the sidebar, unarchived and not failed; its process restarts if the user messages it again.
- Never stop a chat that is working (mid-turn) or waiting on the user. Never `archive_session` or `delete_session` here.
- Chats with `live: false` already use nothing; ignore them.
- Outside the desktop app (no `list_sessions` tool), skip this step and say so.

## 4. Leave alone

Non-Claude apps and their helpers (Codex, Xcode, browsers), working chats, worktrees and git state.

## Report

Short list: sims shut down (names), chats stopped (titles, idle since), anything skipped and why.
