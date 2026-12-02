# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal collection of standalone command-line scripts (bash and Python 3), installed by symlinking the whole repo to `~/bin` (`make install` runs `ln -s <repo> ~/bin`). Because `~/bin` *is* this repo, any executable file at the top level is immediately on `PATH`, and edits take effect without reinstalling.

There is no build, lint, or test setup. To check a change, run the script directly (e.g. `./gweb -h`, `./ccenv list`).

## Conventions

- Each tool is a single executable file at the repo root with no file extension (`get_skip_tests.py` is the exception) and a shebang line. New scripts need `chmod +x`.
- Python scripts use only the standard library where possible (`ccenv` relies on `tomllib`, so Python 3.11+). `censor-eyes` is the exception: it needs `opencv-python` and `numpy`, optionally `ffmpeg`, and downloads `yunet.onnx` next to itself on first run.
- Scripts target macOS: they use `open`, `pbcopy`, `osascript`, and BSD `sed -i ''`. `open_or_focus` is a leftover from a Linux/X11 setup (`wmctrl`).
- `gweb` opens a repo page in the browser, detecting GitHub vs GitLab from the git remote and defaulting to `https://gitlab.infini-ai.com/infini-cloud/<repo>`. It used to be named `glab`, which collided with the official GitLab CLI (`/opt/homebrew/bin/glab`), so do not rename it back.

## Zsh completions

`completion/` holds zsh completion functions (`_<command>`). `~/.zshrc` adds `~/bin/completion` to `fpath`, so a new completion file only needs the `#compdef <command>` header. When you change a command's flags or subcommands, update its completion file too.

`ccenv` also embeds its completion script (`COMPLETION_SCRIPT`, printed by `ccenv completion`). Keep it in sync with `completion/_ccenv`.

## Notable scripts

- `ccenv`: switches Claude Code API profiles. It reads profiles from `~/.claude/profiles.toml`, writes the `ANTHROPIC_*` keys listed in `PROFILE_KEYS` into the `env` block of `~/.claude/settings.json`, and records the active profile name in `~/.claude/current_profile`. A profile's `model` key is the default for all four model tiers (opus/sonnet/haiku/fable); a specific `<tier>_model` key overrides it. It edits the user's real settings file, so test carefully. `ccenv run <profile> [args...]` instead execs `claude` with the profile's env set in-process, leaving `settings.json` untouched.
- `get_skip_tests.py`: reads `skipped_tests.txt` in the current directory (`#` comments allowed) and prints a `-skip 'A|B'` flag for `go test`.
- `cpgoversion`: in a Go module repo, works out the pseudo-version for `HEAD` from `origin` via `go list -m` and copies it to the clipboard.

## Ignored local files

`.git/info/exclude` and the global `~/.gitignore` hide some local-only scripts (for example `safari-close-tabs` and `*.bak` files). Leave them out of documentation and commits.
