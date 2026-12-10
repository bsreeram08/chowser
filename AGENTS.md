# AGENTS.md

Chowser is a macOS menu-bar-only app (`LSUIElement`) that intercepts HTTP/HTTPS links and routes them to configured browsers.

## Commands

```bash
# Direct-download build (unsandboxed, includes Sparkle)
xcodebuild -project Chowser.xcodeproj -scheme Chowser-osp -configuration Release build

# Unit tests
xcodebuild test -project Chowser.xcodeproj -scheme Chowser-osp -destination 'platform=macOS' -only-testing:ChowserTests

# UI tests
xcodebuild test -project Chowser.xcodeproj -scheme ChowserUITests -destination 'platform=macOS'

# App Store build (sandboxed, excludes Sparkle)
xcodebuild archive -project Chowser.xcodeproj -scheme Chowser-appstore -configuration Release \
  -archivePath release/Chowser-appstore.xcarchive
```

## Routing rules

- Destination precedence: Shift-forced picker → explicit/focus browser route → approved native app → configured browser fallback → picker. Private-mode requests skip native apps.
- Native-app routing needs the verified signed directory, exact per-app behavior approval, and a handler bundle-ID check immediately before launch.

## Gotchas

- The Apple Event handler must be registered in `applicationWillFinishLaunching`, before Cocoa's default handler.
- `applicationShouldHandleReopen` may only schedule the cancellable deferred reopen in `AppDelegate`; URL-open handling must cancel it before routing.
- The picker is an `NSPanel` subclass (`ChowserPanel`) so it shows over full-screen apps without a Space switch.
- Settings is an `NSWindowController` hosting `SettingsView`, not a SwiftUI `Settings` scene, which would auto-present on app activation.
- Profile launches use `Process` + `/usr/bin/open -n -a`, not `NSWorkspace.openApplication`: Chromium hands off to an existing process and drops `--profile-directory`.
- Onboarding switches the activation policy to `.regular` (a Dock icon) so its window gets focus, then back to `.accessory`.
- Row views commit on blur, from local `@State`, so typing doesn't re-render the whole list.
- All UI-test isolation flags live in `AppEnvironment.swift`; UI tests use the `in.sreerams.Chowser.UITests` defaults suite.
- The local API (`MCPServer.swift`) is localhost-only on port 24245.

## Distribution and updates

- Two targets differ on purpose: `Chowser` (direct download, unsandboxed, `DIRECT_DISTRIBUTION`, Sparkle) and `ChowserAppStore` (sandboxed, `APP_STORE`, no Sparkle at all; updates only through the App Store/TestFlight). `#if APP_STORE` guards sandbox-incompatible browser launching; `#if DIRECT_DISTRIBUTION` guards Sparkle code and updater UI. `AppStoreUpdateProvider.swift` is App Store only and has no Sparkle code. The two entitlements files differ on purpose.
- Only an explicit `v<version>` or `v<version>-beta.<n>` tag starts the release workflow (it needs all signing, notarization and Sparkle secrets). A normal `main` push never publishes a release.
- Bump `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `project.pbxproj` before archiving.
- Promo codes: App Store Connect → Marketing → Promo Codes (up to 100 per version).

- Every picker outcome (browser, native app, dismissed) is recorded in `LinkHistory` unless private mode or the Activity level forbids it. The picker ignores focus loss for 400 ms after appearing.
