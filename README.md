# Snack

**A session-scoped repo cockpit for macOS.**
Remote is the source of truth. Local is a cache.

Open a session and the repo clones itself. Close the last session and the local copy goes
away. Your disk converges on what you are actually working on — not on every repo you
cloned once and forgot.

```bash
brew install --cask saroby/snack/snack
```

One command. It adds the tap and installs the app.

> Homebrew does not load casks from third-party taps until you approve them, so it asks once
> during install. Approve it up front instead with `brew trust --cask saroby/snack/snack`.

## Why

- **No stale checkouts.** A repo lives on disk while a session is open and not a minute
  longer. Nothing to prune, nothing to remember.
- **Sessions are isolated.** Each one gets its own working tree, so parallel work on the same
  repo never fights over a single checkout.
- **Disk that stays honest.** Storage tracks your active work instead of accumulating years
  of it.

## Requirements

- macOS 14 Sonoma or later
- Apple silicon or Intel

## Managing the install

```bash
brew upgrade --cask snack            # update
brew uninstall --cask snack          # remove
brew uninstall --zap --cask snack    # remove, including app data
```

Snack does not replace itself. It checks GitHub Releases and shows a banner when a newer
version exists; the upgrade itself is `brew upgrade --cask snack`. That keeps Homebrew's view
of the installed version and the app on disk from drifting apart.

## What lives here

This is the distribution repo: the cask manifest in `Casks/snack.rb` plus the notarized
`.dmg` attached to each release. `version` and `sha256` are rewritten by the release
pipeline. The application source lives in a private repository.

## License

The cask manifest in this repository is available under the [MIT License](LICENSE).
Snack itself is distributed under its own terms.
