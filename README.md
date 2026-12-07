# Boat Trader Values

Safari Web Extension for macOS. On a Boat Trader listing page, click the toolbar button and it opens Boat Trader's price checker in an overlay, fills the form from the listing (year, make, model, asking price and a ZIP code), and submits it, so you can see the estimated value without leaving the listing.

It only runs on `boattrader.com` pages. The ZIP code it enters is the `ZIP_CODE` constant at the top of `content.js`.

**Status:** version 1.0 (extension manifest 1.0.0). Side project with no automated tests.

## Layout

```
extension/                                   WebExtension source (manifest v2)
  manifest.json, background.js, content.js, icons/
Boat Trader Values/
  Boat Trader Values.xcodeproj               Xcode project (macOS app + Safari extension)
  Boat Trader Values/                        host app: shows whether the extension is on, opens Safari settings
  Boat Trader Values Extension/              Safari extension target
    Resources/                               the copy of the extension that Xcode bundles
docs/agent-contract.md                       rules for coding agents
```

`extension/` and `Boat Trader Values/Boat Trader Values Extension/Resources/` hold identical copies of the extension files. The Xcode project builds from `Resources/` only, so make any extension change in both places.

## Build and run (macOS)

Needs macOS 12 or later and Xcode.

1. Open `Boat Trader Values/Boat Trader Values.xcodeproj` in Xcode.
2. Build and run the **Boat Trader Values** app target.
3. In Safari, turn the extension on in Settings > Extensions. A local unsigned build may first need Safari's "Allow unsigned extensions" developer setting.
4. Open a Boat Trader listing and click the toolbar button.

If Boat Trader blocks the price checker from loading inside the overlay, the overlay says so and offers an **Open price checker** button. Open it in its own tab, then click the toolbar button there to fill the form.
