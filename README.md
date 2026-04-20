# homebrew-claude-tracker

Homebrew tap for [Claude Tracker](https://github.com/sgrl/claude-tracker).

## Install

```
brew tap sgrl/claude-tracker
brew install --cask claude-tracker
```

The `postflight` step strips the macOS Gatekeeper quarantine attribute since the app is ad-hoc signed (no Apple Developer account).
