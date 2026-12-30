# Epic Context for Mac

Downloads and updates of the Epic Context desktop app. The app's code is not here: this repository only holds its releases.

## Install

1. Download the latest `Epic-Context-<version>.dmg` from [Releases](https://github.com/epicstories/epiccontext-desktop/releases/latest).
2. Open it and drag **Epic Context** to **Applications**.
3. Open Epic Context and sign in with your Epic Context account. Your browser opens to sign in.

Needs macOS 11 or later, on Apple Silicon or Intel. The app is signed with a Developer ID and notarized by Apple.

## Updates

The app checks for a newer version when it starts and every six hours. When one is ready it says so, and it updates only when you click **Update and restart**. Every update is signed, and the app refuses one whose signature does not match.

## Check a download

Each release has a `SHA256SUMS` file:

```sh
shasum -a 256 -c SHA256SUMS
```
