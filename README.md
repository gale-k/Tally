# Tally

**A native iPhone application for food, drink, and nutrition tracking with a reusable personal library.**

Tally helps users save everyday foods and recipes, log flexible serving quantities, and explore nutritional trends. Its architecture deliberately separates editable library templates from historical consumption recorded in Apple Health.

![Tally: daily nutrition dashboard, serving preview, and historical trends](assets/showcase.png)

*Simulator captures using synthetic nutrition data, not personal health records. Live HealthKit writes and CloudKit transfers were outside the screenshot capture.*

## What it does

- Save, search, archive, and reuse food and drink templates and homemade recipes.
- Log whole or fractional servings, with a preview of the resulting nutrient amounts.
- Review daily totals, configurable intake comparisons, and seven- or 30-day trends.
- Preserve the distinction between missing values, recorded zeroes, and estimates.
- Optionally synchronise library templates through private iCloud storage, and export independent JSON snapshots.

## Engineering highlights

| Area | Implementation |
| --- | --- |
| Data ownership | SwiftData stores reusable templates; HealthKit stores consumption history, so editing a template does not rewrite previous logs. |
| Selective sync | A dedicated `CKSyncEngine` pipeline synchronises templates with transactional outbox updates and deterministic reconciliation. Health history is excluded from this transfer. |
| Import and recovery | Versioned JSON documents are validated before import. Recovery as new copies assigns fresh identities without overwriting existing templates. |
| Data integrity | Optional nutrient values and estimate markers are preserved; serving calculations scale known values rather than treating unknowns as zero. |
| UI and accessibility | SwiftUI, reusable components, and accessible Swift Charts with explicit gaps for unavailable data. |
| Quality | Unit and UI tests use isolated libraries and synthetic Health data; verification documentation distinguishes local checks from live-service evidence. |

## Technology

Swift 6 · SwiftUI · SwiftData · HealthKit · CloudKit (`CKSyncEngine`) · Swift Charts · XCTest

The app uses Apple frameworks without third-party package dependencies or a custom backend.

## Project structure

| Location | Purpose |
| --- | --- |
| [`Tally/`](Tally/) | Application, models, services, and reusable UI components |
| [`TallyTests/`](TallyTests/) | Model, persistence, Health, export, and sync tests |
| [`TallyUITests/`](TallyUITests/) | User workflow and accessibility tests |
| [`Design/`](Design/) | App icon design source |
| [`docs/`](docs/) | Architecture, data contracts, setup, and verification |

## Getting started

1. Open `Tally.xcodeproj` in Xcode with the iOS 27 SDK or later (check the project settings for current requirements).
2. Select a compatible iPhone simulator or device. Review Signing & Capabilities and the iCloud setup documentation before using live services.
3. Build and run. HealthKit access is permission-dependent; use the existing synthetic test adapters for development demonstrations.

## Privacy and recovery

Library synchronisation is optional and is not an independent backup. Manual snapshots are separate from live synchronisation. Neither the app's template sync nor its JSON transfer includes Apple Health consumption history. Apple Health's own system-managed sync and backup settings are separate.

See the detailed reference for nutrition semantics, permissions, account changes, platform requirements, and recovery behaviour. Intake comparisons are configurable tracking references, not medical advice.

## Documentation and testing

- [Full feature and engineering reference](FEATURE_REFERENCE.md) — existing detailed README, including setup and nutrition guidance.
- [Architecture and verification documentation](docs/).
- [Unit tests](TallyTests/) and [UI tests](TallyUITests/).

## Development status

Tally is an ongoing independent project. Existing verification notes record the scope and limitations of simulator, device, and cloud checks. Public App Store distribution is not asserted here.
