# herdr-app (smilexth fork)

This is a fork of [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app),
the Herdr 2 desktop app: a native GPUI (Rust) client of herdr-core, with most of
its UI written as JavaScript mods. We use the fork to send fixes upstream as
pull requests. Upstream's rules apply to all of that work:

@AGENTS.md

## Fork rules

- Remotes: `origin` is `smilexth/herdr-app` (ours) and `upstream` is
  `herdrdev/herdr-app`.
- Fork `master` holds only fork-local files on top of an older upstream:
  this `CLAUDE.md` and `notes/`. Never put them in a PR branch.
- Start every PR branch from `upstream/master`, not fork `master`:
  `git fetch upstream && git switch -c fix/<name> upstream/master`.
  Those branches don't contain this file, so the notes below also live in
  Claude's memory for this project.
- Fork `master` lags upstream. Pushing a branch based on newer upstream
  sends upstream's `.github/workflows/` changes too, and GitHub refuses that
  unless the `gh` token has the `workflow` scope. Fix it once with
  `gh auth refresh -h github.com -s workflow`.
- Don't touch other people's issues or PRs (comments, reviews) unless asked.
  Force-pushing our own PR branches after a rebase is fine.

## What's in the repo (upstream master, December 2026)

| Path | What it is |
| --- | --- |
| `src/` | The app in Rust: `window.rs` (the window, layout, commands), `terminal.rs` + `vt.rs` (terminal views on a vendored Ghostty VT), `model.rs` (spaces, tabs, panes), `mods.rs` (the mod host API), `settings.rs`, `keys.rs`, `links.rs`, `update.rs`, `hc.rs` (talking to herdr-core). `src/SKILL.md` is the window manual (`herdr-app --skill`). |
| `src/mods/` | Rust tests that load real mods (`render_tests.rs`, `lifecycle_tests.rs`). |
| `crates/herdr-shell` | The mod runtime (QuickJS, view materialization). It has its own tests. |
| `crates/ghostty-sys` | Builds `libghostty-vt` from `vendor/ghostty` (a git submodule) with Zig. |
| `defaults/` | What ships in the box: `mods/` (agents, changes, files, spaces, tabs, menu, picker, ...), `layouts/` (main, terminals, win98), `themes/`, `keys.json` / `keys.macos.json`, `programs.json` + `icons/`, `frame/` (settings, palette, welcome, what's new), `AGENTS.md` (the guide users' agents read), and `herdr.d.ts`. |
| `api/` | The locked mod API (`gpui-kit.d.ts`, `herdr.d.ts`, `released/`). Run `just api-update` after adding to it. |
| `vendor/` | Patched copies of gpui-kit, gpui-pre-*, QuickJS, Ghostty and others. Patches carry a `HERDR:` marker and are listed in `vendor/PATCHES.md`, one `fix(vendor):` commit each. |
| `scripts/` | Bun tests for the shipped mods (`*.test.ts`, which run the real mod source against mocked `herdr` / `gpui-kit`), docs and API checks, install, signing and release scripts, and `sandbox` (Linux UI testing). |
| `tests/` | Rust integration tests (API lock, commands, notices, skill, pixels). |
| `docs/` | Commands, labels, mods and security docs. |
| `distribution/` | Installers (`install.sh`, `install.ps1`) and macOS packaging. |
| `notes/` | Fork only: our research notes (see below). |

## Building and testing on this Mac

- Zig 0.16 isn't on the default PATH:
  `export PATH="/opt/homebrew/opt/zig@0.16/bin:$PATH"`.
- A fresh worktree has an empty `vendor/ghostty`, and the build fails with
  "no build.zig file found". Run `git submodule update --init vendor/ghostty`.
- `codeberg.org` is gone, but a Ghostty dependency still points there.
  Seed Zig's cache from the Wayback Machine copy of the pinned
  `translate-c` tarball with `zig fetch` (details in Claude's memory).
- `bun install --frozen-lockfile` fails with bun 1.3.9. Run `bun install`,
  then `git checkout bun.lock`.
- Another worktree can reuse this build's cache with
  `CARGO_TARGET_DIR=<this repo>/target`.
- `just test` runs `bun run test:scripts` and
  `cargo test --locked -p herdr-app -p herdr-shell`. The vendored gpui-base
  tests run with `just test-base` (Linux only).
- Known failures on clean master on this Mac:
  `a_readonly_script_editor_remains_selectable` (herdr-shell), and
  `websocket_sends_ordinary_and_custom_protocol_headers`, which is flaky.
  Check against master before blaming a change.
- `herdr-app check <mod>` doesn't work here (its launchd checker never
  connects). Test mods with the bun harness in `scripts/`.
- When piping cargo output, read its real exit code (`${pipestatus[1]}` in
  zsh), not the last command's.
- UI checks on macOS: use a scratch `HERDR_APP_HOME` and its own core
  session, and never fake input on the real display.

## Sending a fix upstream

- CONTRIBUTING.md: shipped mods and layouts take fixes only. Features belong
  in personal mods, and bigger changes start with an issue.
- Before picking an issue, search open and closed PRs by issue number and by
  keywords. Many PRs never link their issue, and good issues get taken
  within days. Also check whether upstream already fixed it (a vendor
  re-import fixed #1221 before we sent ours).
- Prefer issues with a concrete cause in app or shipped-mod code, a test
  that fails before and passes after, and no design decision for Can.
- Commit messages: one lowercase conventional line, no AI co-author lines.
- PR body, as merged PRs here do: `Fixes #N.`, then the cause and the change
  in plain prose, then **Testing** (the new test failing on master and
  passing with the change, and exactly what you ran; say "not tried in a
  running window" if you didn't), then **Not covered** when needed.
  Write a repo other than this one in full, e.g. `longbridge/gpui-kit#3942`.
- Upstream has hundreds of open PRs and one reviewer. Send few, solid PRs.

## Our upstream PRs

Check the current state with `gh pr list -R herdrdev/herdr-app --author @me --state all`.
As of 2026-12-08:

- #1219 (terminals layout follows the theme) and #1215 (drop stale machine
  reconnects): open with no review yet. Both are rebased locally onto
  upstream and tested, waiting on the `workflow` scope to force-push.

## notes/

- `notes/upstream-issue-sweep-2026-11-18.md`: open upstream issues on 2026-11-18,
  cross-referenced with PRs to find unclaimed work. Now out of date.
- `notes/agents-sidebar-sorting.md`: what decides the order of the agents
  sidebar (`defaults/mods/agents/main.js`) and how it could be changed.
