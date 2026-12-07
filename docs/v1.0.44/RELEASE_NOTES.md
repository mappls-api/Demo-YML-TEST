# Mappls iOS SDK 1.0.44

Documentation: [`docs/v1.0.44/README.md`](docs/v1.0.44/README.md)

## Updated SDKs since v1.0.43

- **MapplsAPICore** 1.0.18 → 1.1.1
- **MapplsAPIKit** 2.0.39 → 2.0.40

## Changelog

### MapplsAPICore

#### 1.1.1 (02 Dec, 2026)

##### Changed
- Improvements.

#### 1.1.0 (25 Nov, 2026)

##### Fixed
- **Crash and lost callbacks when several API requests run at the same time.** The shared managers for SDK URL configuration, license, OAuth, OAuth refresh and public key now protect their pending-callback list and in-progress flag with a lock. Each queued caller is completed exactly once, and a request started from inside a completion handler is no longer dropped.
- **Duplicate completion when the cached SDK URL configuration has expired.** The request now waits for the refreshed configuration and completes once. Previously the caller received an "SDK configuration" error first and a second completion after the refresh finished.

##### Changed
- The shared managers' stored request task (for example `sessionDataTask`) is now `nil` once its request has finished, instead of holding the finished task.
- The `MapplsAPICoreTests` target now uses an iOS deployment target of 15.0 so it builds with current Xcode. The framework's deployment target is unchanged.

#### 1.0.19 (16 Oct, 2026)

##### Added
- Swift Package Manager distribution for the `MapplsAPICoreOnPremise` variant, published to its own distribution repository.

##### Changed
- Improvements and bug fixes.

### MapplsAPIKit

#### 2.0.40 (2 Dec, 2026)

##### Fixed
- **Crash when parsing directions responses with missing or malformed lane data.** `Intersection` and `Lane` no longer force-cast or force-unwrap the lane `valid` and `indications` fields. A lane with a missing `valid` flag is treated as not usable, and a lane with missing, empty or unrecognized `indications` now has an empty `LaneIndication` instead of crashing.
- `Intersection.usableApproachLanes` is now built from the parsed lanes in a single step instead of by incremental mutation. Its value is unchanged for valid responses.
