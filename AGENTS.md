# AGENTS.md

- If using XcodeBuildMCP, use the installed XcodeBuildMCP skill before calling XcodeBuildMCP tools.

## Cursor Cloud specific instructions

Cloud Agent VMs are Linux. Swiftfin is a native iOS 18+ / tvOS 26+ Xcode app, so this environment cannot run Xcode, Simulator, Carthage, or VLCKit. Full app build and run still requires macOS with the Xcode version pinned in `.github/workflows/ci.yml` and the Homebrew/Carthage steps in `Documentation/contributing.md`.

Linux-capable checks (same commands as `.github/workflows/validate-pr.yaml`):

- `swiftformat . --lint --config ".swiftformat"`
- `swiftlint lint --strict --config ".swiftlint.yml"`
- `swift Scripts/Translations/FindUnusedStrings.swift` (needs a Swift toolchain; install via [Swiftly](https://www.swift.org/install/linux/) if `swift` is missing)

The dynamic Linux `swiftlint` binary needs `libsourcekitdInProc.so` and crashes without a Swift toolchain. Install `swiftlint-static` as `swiftlint` (the `.cursor/Dockerfile` already does this). The repo SwiftLint config is custom-regex only, so the static binary is enough.

There is no in-repo XCTest or Swift Testing target. `bundle exec fastlane buildLane` / `testFlightLane` exist but need Xcode. `Gemfile.lock` is gitignored; if Bundler cannot write system gems, use `BUNDLE_PATH=$HOME/.bundle`. Do not start the iOS/tvOS app, Carthage, or Fastlane builds from install.

A Jellyfin server is required for connect, sign-in, browse, and playback. The public demo at `https://demo.jellyfin.org/stable` (username `demo`, empty password) is useful for API checks but resets hourly.

If Docker is available, a local server is more stable for playback or library mutations:

```bash
mkdir -p "$HOME/jellyfin/config" "$HOME/jellyfin/cache" "$HOME/jellyfin/media/movies"
docker run -d --name jellyfin-dev -p 8096:8096 \
  -v "$HOME/jellyfin/config:/config" \
  -v "$HOME/jellyfin/cache:/cache" \
  -v "$HOME/jellyfin/media:/media" \
  jellyfin/jellyfin:latest
```

Then complete the startup wizard and exercise the same APIs Swiftfin uses: `GET /System/Info/Public`, `POST /Users/AuthenticateByName`, `GET /Items` with `Fields=ParentId` (listing `MinimumFields` omit `mediaSources`), and `POST /Items/{id}/PlaybackInfo` for play. `XcodeConfig/DevelopmentTeam.xcconfig` is gitignored and only needed for device signing on a Mac.
