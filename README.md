# Sonix — Releases

Downloadable macOS (Apple Silicon) builds of **Sonix**, a desktop audio toolkit
for stem separation, BPM/key analysis, tagging, format conversion, and Serato
cue export.

This repository hosts the compiled `.app` builds only — the source code lives
in a separate private repository.

## Download

Grab the latest build from the [**Releases**](https://github.com/elDoof/sonix-releases/releases/latest)
page. Each release attaches `Sonix.app.zip`.

Requires an Apple Silicon Mac (M1 or newer).

## Install

1. Unzip `Sonix.app.zip`.
2. Drag `Sonix.app` to your Applications folder.
3. Double-click it.

That's it. Builds from v1.26.0 on are signed with an Apple Developer ID and
notarized by Apple, with the notarization ticket stapled to the app — so
Gatekeeper approves it on first launch, even offline. No "damaged" dialog, no
right-click → Open, no Terminal command.

## Updating

Sonix checks for updates automatically (once a day, on launch) and via
**Help → Check for Updates…** inside the app. When a newer build is published
here, the app offers to download it for you.
