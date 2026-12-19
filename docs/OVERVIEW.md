# BankMapper - Overview

Repo owner: ajMobileConsulting (Lou, Digital Done 4 You). Last updated 2026-12-05 by Claude.

## Status

Paused. Main code from January 2025; PR #1 ("add danger, add authentication process") merged 2026-12-05. Keep the `danger-added` branch (Lou, 2026-11-20: "don't delete").

Lou (2026-12-04) asked to keep old and practice repos, not archive them: "some projects we can finish and polish together for iOS review when needed". If this one is picked up, the same iOS standards as the active apps apply (tests, zero warnings, HIG, App Review rules).

## What it is

A SwiftUI iOS app that lists US bank locations from a bank data API, shows them on a map, saves favorites (Core Data) and keeps login details in the Keychain.

| Question | Answer |
|---|---|
| Who it's for | Lou's own project (Apple team VFG48XB875 = Lou's own free team; bundle `com.digitaldone4u.*`). Not a contracting-company project. |
| Why it exists | Portfolio and a possible App Store candidate later (see Status). Also where Lou tried Jenkins + Danger CI. |
| Tech | Swift, SwiftUI, MapKit, Core Data, Keychain (Security), XCTest; Jenkins + Danger for PR checks. |
| Services / data | apilayer bank_data API. WARNING: its API key is hard-coded in `BankMapper/Network/NetworkManager.swift` and this repo is public, so the key must be treated as leaked (see ROADMAP). Jenkins with a GitHub token credential (Jenkins server state unknown). |
| Where it runs live | Nowhere. Not on the App Store. |

## File map

| Path | What |
|---|---|
| `BankMapper/View/` | Map, list, saved locations, login, account |
| `BankMapper/ViewModel/` | One view model per screen |
| `BankMapper/Network/` | Endpoints, network manager, errors |
| `BankMapper/Authentication/` | Keychain credential service |
| `BankMapper/Persistence.swift` | Core Data stack |
| `BankMapperTests/` | Unit tests incl. authentication |
| `Jenkinsfile, Dangerfile` | CI on a Jenkins server (not set up now) |
| `test.sh, androidTesst.sh` | Dependency + test audit scripts |

## More

- [ROADMAP.md](ROADMAP.md) - what is next (no active work)
