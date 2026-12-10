# Agent contract

## Purpose and layout

This repository contains a Safari Web Extension and its macOS app wrapper. The extension source is under `extension/`; the Xcode project is `Boat Trader Values/Boat Trader Values.xcodeproj`, which bundles its own identical copy of the extension from `Boat Trader Values/Boat Trader Values Extension/Resources/`. Keep the two copies in sync.

## Supported platform and commands

- The app wrapper and Safari integration require macOS and Xcode, as described in `README.md`.
- The extension source can be edited on other platforms, but this repository has no checked-in dependency lockfile, build script, or automated test suite.
- Use Xcode to build and run the macOS app. Do not report a successful Xcode build unless it was run on macOS.

## Safety boundaries

- Keep the extension's host checks and permission scope aligned with its Boat Trader-only purpose.
- Do not submit the extension, release a build, or publish it without an explicit request.

## Completion evidence

Review changed JavaScript and JSON. A successful syntax or JSON parse check does not prove Safari behavior; report that as unverified unless tested in Safari on macOS.
