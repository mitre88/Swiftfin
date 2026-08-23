# AGENTS.md

- If using XcodeBuildMCP, use the installed XcodeBuildMCP skill before calling XcodeBuildMCP tools.

## Cursor Cloud specific instructions

Cloud Agent VMs are Linux. Swiftfin is a native iOS 18+ / tvOS 26+ Xcode app, so this environment cannot run Xcode, Simulator, Carthage, or VLCKit. Full app build and run still requires macOS with the Xcode version pinned in `.github/workflows/ci.yml` and the Homebrew/Carthage steps in `Documentation/contributing.md`.

Linux-capable checks (same commands as `.github/workflows/validate-pr.yaml`):

- `swiftformat . --lint --config ".swiftformat"`
- `swiftlint lint --strict --config ".swiftlint.yml"`
- `swift Scripts/Translations/FindUnusedStrings.swift` (needs a Swift toolchain; install via [Swiftly](https://www.swift.org/install/linux/) if `swift` is missing)

There is no in-repo XCTest or Swift Testing target. `bundle exec fastlane buildLane` / `testFlightLane` exist but need Xcode. `Gemfile.lock` is gitignored; if Bundler cannot write system gems, use `BUNDLE_PATH=$HOME/.bundle`. Do not start the iOS/tvOS app, Carthage, or Fastlane builds from install.

A Jellyfin server is an external dependency for connect, sign-in, and library browse. The public demo at `https://demo.jellyfin.org/stable` (username `demo`, empty password) is useful for API checks but resets hourly, so do not treat it as a stable fixture. `XcodeConfig/DevelopmentTeam.xcconfig` is gitignored and only needed for device signing on a Mac.
