# JetBrains One Dark Theme (No-Italic Fork)

[![Build](https://github.com/galiren/jetbrains-one-dark-theme/actions/workflows/build.yml/badge.svg)](https://github.com/galiren/jetbrains-one-dark-theme/actions/workflows/build.yml)

This repository is a `no-italic` fork of [one-dark/jetbrains-one-dark-theme](https://github.com/one-dark/jetbrains-one-dark-theme). It retains the One Dark colors and UI while removing all italic and bold-italic font styles from every editor color scheme. Bold weights and colors remain unchanged.

## Versioning

Each fork release uses its own version while recording the upstream release it is based on. This build is fork version `v0.1.0`, based on upstream One Dark Theme `v6.2.5`. Both versions are recorded inside the plugin package at `META-INF/NO-ITALIC-FORK.txt`.

Release packages are named `one-dark-theme-no-italic-<fork version>.zip`. For `v0.1.0`, the package is `one-dark-theme-no-italic-0.1.0.zip`.

## Install

GitHub Actions builds and releases this fork only when a version tag matching `v*` is pushed:

1. Download the plugin ZIP from the matching [GitHub Release](https://github.com/galiren/jetbrains-one-dark-theme/releases).
2. In a JetBrains IDE, open `Settings | Plugins`, click the gear icon, and choose **Install Plugin from Disk...**.
3. Select the downloaded ZIP and restart the IDE if prompted.
4. Go to `Preferences | Appearance & Behavior | Appearance` and select `One Dark No Italic`, `One Dark Islands No Italic`, `One Dark Vivid No Italic`, or `One Dark Vivid Islands No Italic`.

All four theme variants in this fork disable italics.

## License

This fork is distributed under the original project's [ISC License](LICENSE), with the original copyright and attribution retained:

> Copyright (c) 2025-2026, Mark Skelton

The full license text and permission notice remain in the repository root and are included in packaged plugin builds at `META-INF/LICENSE`. The fork/upstream version notice is included at `META-INF/NO-ITALIC-FORK.txt`.
