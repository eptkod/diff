# Restoring local files

The owner sometimes deletes large local folders to save disk space. Everything below can be restored. If something is missing, restore it rather than treating it as a bug.

## What's in git and what isn't

GitHub (`origin`, https://github.com/eptkod/diff) has all of the source, including the voice models in `src-tauri/resources/voice/`. These folders are ignored by git and are never on GitHub, but each one can be regenerated:

| Missing folder | How to restore it |
|---|---|
| `node_modules/` | `npm install` |
| `.svelte-kit/` | `npm install` (runs `svelte-kit sync`) or `npm run check` |
| `build/` | `npm run build` (UI build; `tauri build` also makes it) |
| `src-tauri/target/` | Any Rust build recreates it: `npm run builds`, or `cd src-tauri && cargo build`. The first build after a delete is slow, and the folder grows to many GB. |
| `src-tauri/gen/` | Recreated by the Tauri build |
| `builds/` | `npm run builds` (or `npm run release` for the `.dmg` too) |

## Restoring the whole repo

If the folder itself is gone:

```
git clone https://github.com/eptkod/diff.git
cd diff
npm install
npm run builds
```

Rust comes from Homebrew's rustup (`export PATH=/opt/homebrew/opt/rustup/bin:$PATH`). `scripts/build.sh` sets the PATH it needs, including LLVM and `cargo-xwin` for the Windows cross-compile.

## Restoring single files

- A tracked file that was deleted or changed: `git restore <path>`
- A file from GitHub's latest version: `git fetch && git restore --source origin/main <path>`

## Not recoverable

Anything that was never committed and pushed (uncommitted edits, untracked files, local-only branches, and the `.hiveminds/` folder) only exists on this machine. Check `git status` and `git log origin/main..` before deleting anything.
