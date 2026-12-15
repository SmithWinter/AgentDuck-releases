# Agent Duck releases

Downloads and the update feed for **Agent Duck**, a macOS app that turns a Chrome
extension into a Safari Web Extension. Conversion runs on your Mac with the app's own
native Swift engine, so you do not need Xcode to convert anything.

## Download

Get the latest build from the [releases page](https://github.com/SmithWinter/AgentDuck-releases/releases/latest):

1. Download the disk image, named `Agent-Duck-<version>.dmg` — for example `Agent-Duck-3.0.20.dmg`.
2. Open the DMG and drag **Agent Duck** into **Applications**.
3. Open Agent Duck and drop your first extension into it.

## Updates

An installed copy checks `appcast.xml` in this repository through Sparkle 2, and
installs a new version itself when one is published. The app's Beta Channel toggle
reads `appcast-beta.xml` instead, which carries beta builds only.

## First launch

The build has the hardened runtime enabled, but it has not been notarized by Apple,
so macOS cannot verify it the first time you open it. Allow it once:

1. Double-click Agent Duck. macOS blocks the launch and says it cannot verify the app.
2. Open **System Settings > Privacy & Security**, scroll to the security section, and
   click **Open Anyway**. Confirm with your password or Touch ID. The button appears
   only after a launch has been blocked.
3. Open Agent Duck again from **Applications**.

This is a one-time step per install.

## Requirements

- macOS 15 or later
- Apple Silicon or Intel Mac

## What this repository holds

Only the signed builds and the Sparkle update feed. The source code lives in a private
repository.
