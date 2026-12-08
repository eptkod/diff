<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" width="96" alt="diff icon" />
</p>

<h1 align="center">diff</h1>

<p align="center">
  <b>Something great just happened on your screen. Say “diff clip that”.</b><br />
  diff always remembers the last few seconds, and saves them as a video when you ask.
</p>

<p align="center">
  <a href="https://github.com/eptkod/diff/releases/latest/download/diff.dmg"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/eptkod/diff/releases/latest/download/diff-setup.exe"><b>Download for Windows</b></a>
</p>

<p align="center">
  <img src="docs/hero.png" width="860" alt="A game with diff's menu open, and a notification saying a clip was saved" />
</p>

## How it works

1. **diff waits in the background.** It keeps only the last 15 seconds to 5 minutes of your screen, in memory.
2. **You see something worth keeping.** Press `⌥⇧C` on Mac or `Alt+Shift+C` on Windows, or say **“diff clip that”**.
3. **The clip is saved.** It's a normal video file with your computer's sound and your microphone.

You never have to press record first.

## All your clips in one place

Search, star, rename and delete clips. Filter them by date or length.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/library-dark.png" />
    <img src="docs/library-light.png" width="760" alt="The clips library, showing a grid of saved clips" />
  </picture>
</p>

## Keep only the best part

Drag the two handles and save a trimmed copy.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/player-dark.png" />
    <img src="docs/player-light.png" width="760" alt="A clip playing, with handles to trim its start and end" />
  </picture>
</p>

## Record what you want

<img align="right" src="docs/settings-light.png" width="300" alt="The settings window" />

- **A display, a window, or part of the screen.**
- **Automatic mode** follows the game or app you're using.
- **Clip length** from 15 seconds to 5 minutes.
- **Your own shortcut**, if you don't like the default.
- **Voice clipping** you can turn off.
- **Quality** up to 1080p at 60 fps.

## Private

Nothing leaves your computer. There are no accounts and no uploads. Voice detection runs on your computer too, and the audio it checks is never saved.

<br clear="right" />

## Install

- **Mac:** open [`diff.dmg`](https://github.com/eptkod/diff/releases/latest/download/diff.dmg) and drag diff to Applications. macOS asks for Screen Recording and Microphone access the first time.
- **Windows:** run [`diff-setup.exe`](https://github.com/eptkod/diff/releases/latest/download/diff-setup.exe).

diff isn't signed yet, so both systems show a security warning when you install it.

Clips are saved to `Movies/diff` on Mac and `Videos\diff` on Windows. Everything else is in the menu bar or tray icon.

<sub>The pictures above show the real app with sample clips. The first one is an illustration of a desktop.</sub>

## Develop

Needs Node, Rust, and on macOS the Xcode Command Line Tools. Building the Windows installer on a Mac also needs `llvm`, `nsis` and `cargo-xwin`.

```
npm install
npm run tauri dev
```

| Command | What it does |
|---|---|
| `npm run builds` | Builds `diff.app` and `diff-setup.exe` into `builds/` |
| `npm run app` / `npm run exe` | Builds just one of them |
| `npm run dmg` | Builds `diff.app` and packages it as `diff.dmg` |
| `npm run release` | Builds all three release files |
| `npm run check` | Type-checks the interface |
| `cd src-tauri && cargo test` | Runs the Rust tests |

See [RELEASES.md](RELEASES.md) for how to publish a release.
