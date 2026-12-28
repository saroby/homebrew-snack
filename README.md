# Snack

<div align="center">
  <p><strong>Run coding agents in isolated, session-scoped Git workspaces on macOS.</strong></p>
  <p>Open any GitHub repo, work in parallel, and let Snack manage the clones.</p>
</div>

<p align="center">
  <a href="https://github.com/saroby/homebrew-snack/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/saroby/homebrew-snack?display_name=tag&amp;sort=semver"></a>
  <a href="https://github.com/saroby/homebrew-snack/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/saroby/homebrew-snack/total?label=downloads"></a>
  <img alt="macOS 14 or later" src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&amp;logoColor=white">
  <img alt="Developer ID signed and Apple notarized" src="https://img.shields.io/badge/Apple-notarized-2ea44f">
</p>

Snack is a native Mac workspace for developers who move between many repositories or run
multiple coding agents at once. Opening a session creates an on-demand clone and an isolated
Git worktree. When a repository has no active session or scheduled job, Snack safely removes
the local clone, so disk usage tracks the work you are doing now instead of every repository
you once opened.

## Install

```sh
brew install --cask saroby/snack/snack
```

That fully qualified command adds this tap, installs Snack, and trusts only the Snack cask—not
every current or future item in the tap.

[Latest release](https://github.com/saroby/homebrew-snack/releases/latest) ·
[All releases](https://github.com/saroby/homebrew-snack/releases) ·
[Report an issue](https://github.com/saroby/homebrew-snack/issues)

## Why Snack

- **Parallel work without checkout collisions.** Every session gets its own Git worktree,
  even when several sessions use the same repository.
- **Only active work stays on disk.** Repositories clone when needed and clean up when their
  last session and scheduled job are gone.
- **Coding agents fit the workspace.** Run Claude, Codex, or your own commands in embedded
  terminals and see which sessions are active or waiting for input.
- **Context stays beside the work.** Keep terminal, Git changes, files, browser tabs, and
  notes together instead of rebuilding the same window layout for every task.
- **Cleanup is guarded.** Snack warns about uncommitted or unpushed work and preserves useful
  ignored files before removing a clone.

## How it works

1. Connect the GitHub CLI account you already use.
2. Open a repository. Snack creates a blobless clone and an isolated worktree for the session.
3. Work directly or launch a coding agent in the embedded terminal.
4. Close the session when done. Snack guards unfinished work and reclaims an idle clone safely.

The remote repository stays the source of truth. Local clones are disposable caches; sessions
and scheduled jobs are the things that keep them alive.

## Requirements

- macOS 14 Sonoma or later
- Apple Silicon
- [GitHub CLI](https://cli.github.com) installed and signed in with `gh auth login`
- Claude or Codex CLI only if you want to use that provider; Snack does not bundle either one

## Update or uninstall

Starting with version 0.0.13, Snack uses Sparkle for in-app updates. Choose
**업데이트 확인… (Check for Updates…)** from the Snack menu to check for and install
updates.

Alternatively, update through Homebrew:

```sh
brew upgrade --cask saroby/snack/snack
```

To uninstall the app:

```sh
brew uninstall --cask saroby/snack/snack
```

To uninstall the app and remove its local data, including its application support directory,
use the following command instead:

```sh
brew uninstall --zap --cask saroby/snack/snack
```

## Security and distribution

Every release is signed with an Apple Developer ID, notarized by Apple, and published as a
stapled DMG. Homebrew verifies the download against the SHA-256 value in
[`Casks/snack.rb`](Casks/snack.rb) before installation.

Snack stores its local state under `~/Library/Application Support/Snack/` by default. It does
not require you to move or reorganize existing project folders.

## About this repository

This public repository is Snack's distribution channel: it contains the Homebrew cask and the
notarized DMG attached to each release. The release pipeline updates the cask version and
checksum together. The application source is maintained in a private repository.

Found Snack useful? [Star this repository](https://github.com/saroby/homebrew-snack) so other
developers juggling multiple repositories can find it.

## License

The cask manifest in this repository is available under the [MIT License](LICENSE). Snack
itself is distributed under its own terms.
