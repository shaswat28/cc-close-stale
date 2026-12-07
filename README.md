# cc-close-stale

**A Claude Code skill that cleans up after your AI coding sessions with one command: shuts down leftover iOS simulators and stops Claude chats that have sat idle for too long.**

Type `/close-stale` and it runs without asking: booted simulators nobody is using get shut down, and Claude desktop chats that have been idle past a cutoff have their background process stopped. Anything mid-work is left alone.

## Why

Running several Claude Code chats at once leaves a trail. Each chat that ran an iOS build can leave one or more simulators booted, and every open chat in the Claude desktop app keeps its own Claude Code process alive, even days after you last touched it. Together they eat memory and CPU, and cleaning them up by hand means hunting through `simctl`, Activity Monitor and the sidebar every time.

## What it does

1. **Surveys** booted simulators, running `xcodebuild` / XCTest jobs, and your Claude desktop chats, in one pass.
2. **Simulators:** shuts down every booted simulator and quits the Simulator app, unless a build or test is running on it or a working chat is using it. It never erases or deletes a simulator.
3. **Chats:** stops the process of any chat that is idle past the cutoff (6 hours by default). The chat stays in your sidebar, unarchived and not failed, and comes back the moment you message it. Chats that are mid-turn or waiting for your answer are never touched, and nothing is archived or deleted.
4. **Reports** what it shut down, what it stopped, and anything it skipped and why.

Change the cutoff with an argument: `/close-stale 24` only stops chats idle for more than 24 hours.

Claude also loads it when you say things like "close stale sims", "clean up running sessions" or "kill stale stuff".

## Install

```
/plugin marketplace add shaswat28/cc-close-stale
/plugin install close-stale@cc-close-stale
```

Or copy `skills/close-stale/` into `~/.claude/skills/`.

## Requirements

- macOS with Xcode command line tools (`xcrun simctl`) for the simulator step.
- The Claude desktop app (Code tab) for the chat step: it uses the app's session tools to find idle chats. In the plain CLI the chat step is skipped.

## Safety

- Shutdown only: no simulator is erased, no chat is archived or deleted, no files or git state are touched.
- Before stopping a process it checks the PID really belongs to a Claude Code chat.
- Never stops the chat it is running in, a chat that is working, or one waiting on you.

## License

[MIT](LICENSE)
