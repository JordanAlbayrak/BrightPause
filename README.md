# BrightPause

A small break reminder for Windows that I made for myself and decided to share. Every 20 minutes it covers your screens for 20 seconds so you can look away, blink or roll your shoulders. Every third break is a 5-minute one to get up and move.

![A break screen](docs/screenshots/break.png)

Get it free from the [Microsoft Store](https://apps.microsoft.com/detail/9N9B4C21TLDL), or build it yourself (below). More on [brightsuite.app](https://brightsuite.app/pause/).

## What it does

- Warns you a few seconds before a break, so you can snooze or skip it. Strict mode takes those buttons away.
- Waits while you're in a full-screen game or video, presenting, or in a call that uses your microphone.
- Counts 5 minutes away from the keyboard as a break.
- Pauses from the tray for 30 minutes, an hour, or until tomorrow.
- Lets you change the timing, the colours or background picture, and the shortcuts.
- Speaks English, French, Spanish, German, Portuguese, Italian, Dutch, Polish, Turkish, Japanese, Korean and Simplified Chinese.
- Stays light: between breaks only the tray icon and a timer run.

| Settings | Break screen picker |
|---|---|
| ![Settings](docs/screenshots/settings.png) | ![Background picker](docs/screenshots/settings-backgrounds.png) |

No accounts, no ads, no tracking. Your settings and break history stay on your PC. The Store version never goes online; the one you build only checks GitHub for updates if you ask it to. [A bit more on that](PRIVACY.md).

## Build it

You need Rust, the Visual Studio C++ Build Tools and Node.js 20 or later.

    npm install
    npx tauri dev        # run it
    npx tauri build      # make an installer
    cargo test --manifest-path src-tauri/Cargo.toml

Found a bug or have an idea? Open an issue. It's a side project, so I get to things when I can.

[MIT licence](LICENSE).
