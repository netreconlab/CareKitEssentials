# CLAUDE.md

## Project overview

CareKitEssentials is a Swift package of cards, views, models, protocols, and extensions for building [CareKit](https://github.com/carekit-apple/CareKit) apps.
It is for developers of CareKit-based apps, especially those using CareKit models in SwiftUI views.

- **Platforms / deployment targets:** iOS 18, macOS 15, watchOS 11 (`Package.swift`); the Xcode project also sets visionOS 2.0
- **Xcode version:** CI uses 26.1, plus 16.4 as the oldest. The README badge says 16.3+.
  TODO: Which is the oldest supported Xcode?
- **Swift language mode:** Swift 6 for the library (`swift-tools-version: 6.1`); the test and `TestHost` targets use Swift 5 in the Xcode project
- **UI framework:** SwiftUI
- **Persistence:** none of its own; reads and writes through CareKit stores
- **Dependencies:** Swift Package Manager
  - [`cbaker6/CareKit`](https://github.com/cbaker6/CareKit) (a fork), from 4.0.10 up to the next major: `CareKit`, `CareKitStore`, `CareKitUI`
  - `ResearchKitSwiftUI` is imported but is not a direct dependency in `Package.swift`.
    TODO: Where is it meant to come from on each platform?

## System context

- **Part of:** a library that other apps import.
  TODO: Which apps or repositories depend on it and must be considered when the public API changes?
- **Languages here:** Swift; Bash documentation scripts in `Scripts/`
- **Works offline:** no networking code was found in `Sources/`.
  TODO: Are there offline requirements?
- **Sync and conflicts:** no sync code was found in `Sources/`; TODO: Is this left entirely to the host app's CareKit store?
- **Contracts shared with other components:**
  - Public API of the `CareKitEssentials` product
  - Survey steps stored as JSON in `OCKTask.userInfo["surveySteps"]` (`Extensions/OCKTask+ResearchKitSwiftUI.swift`, `Models/SurveyStep.swift`, `Models/SurveyQuestion.swift`)
- **Oldest app and server versions still supported:** TODO: What API and stored-data compatibility is promised to apps on earlier releases?
- **Data about people:** the library writes CareKit outcomes, including slider and survey responses, to the store it is given.
  TODO: What data about people is stored or sent, and what rules apply to it, including in logs and error messages?

## Layout

- `Sources/CareKitEssentials/`
  - `Cards/Shared/`: cards and views (chart, slider log, survey, event views), and extensions of CareKit task views
  - `Cards/watchOS/`: Digital Crown views
  - `Extensions/`: extensions on CareKit, Foundation, and SwiftUI types
  - `Models/`, `Protocols/`, `Environment/`, `Resources/`
- `Tests/CareKitEssentialsTests/`: unit tests; mocks in `Mocking/`
- `TestHost/`: app that hosts the tests in the Xcode project
- `Scripts/`: documentation generation and publishing

## Architecture

- One library target and product, `CareKitEssentials`.
- Extensions on CareKit models let SwiftUI views update properly.
- Views that save or delete outcomes conform to `CareKitEssentialView`, which takes its store as `any OCKAnyStoreProtocol`.
- Card view models subclass `CardViewModel` (`ObservableObject`). It and `SliderLogTaskViewModel` are `open` so apps can subclass them.
- `EventQueryView` and `EventQueryContentView` show SwiftUI cards inside CareKit UIKit views.
- SwiftUI and platform-specific code is guarded with `#if canImport(...)` or `#if os(...)`.

## Build and test

Commands are from `.github/workflows/ci.yml`, without the `xcbeautify` pipe.

```bash
# Test on macOS
xcodebuild -scheme CareKitEssentials -derivedDataPath DerivedData -destination platform=macOS CODE_SIGN_IDENTITY="" test

# Test on iOS
xcodebuild -scheme CareKitEssentials -derivedDataPath DerivedData -destination platform=iOS\ Simulator,name=iPhone\ 17\ Pro\ Max test

# Build for watchOS
xcodebuild -scheme CareKitEssentials -derivedDataPath DerivedData -destination platform=watchOS\ Simulator,name=Apple\ Watch\ Series\ 11\ \(46mm\) build

# Build for visionOS
xcodebuild -scheme CareKitEssentials -derivedDataPath DerivedData -destination platform=visionOS\ Simulator,name=Apple\ Vision\ Pro CODE_SIGN_IDENTITY="" build
```

- **Test framework:** XCTest
- **Test plan:** `CareKitEssentials.xctestplan` (random order, retry on failure)
- **Lint:** SwiftLint (`.swiftlint.yml`). An Xcode build phase runs `swiftlint --fix && swiftlint --strict` when it is installed.
- **Coverage:** uploaded to Codecov (`.codecov.yml`)
- **Documentation:** publishing a GitHub release runs `Scripts/update-gh-pages-documentation-site`, which pushes to the `gh-pages` branch.
- Run the relevant test command before claiming a task is done.

## Swift conventions

- Follow modern SwiftUI patterns.
- Prefer Swift Concurrency (async/await) over completion handlers.
- Do not silence concurrency diagnostics with `@unchecked Sendable`,
  `nonisolated(unsafe)`, or `@preconcurrency` without a comment explaining
  why it is safe.
- Prefer structures over classes (value types over reference types) for
  concrete data structures, unless reference semantics or subclassing is
  necessary.
- Prefer protocol-oriented design over class inheritance; use classes only
  where a reference type is required.
- Mark classes `final` unless inheritance is intended.
- Use dependency injection for testability.
- Keep view models on `@MainActor` and use `@Observable` or `ObservableObject`.
  `CardViewModel` marks only `updateOutcome` as `@MainActor`.
- No force unwraps, `try!`, or `as!` outside tests and previews.
  Some force unwraps already exist (for example in `Extensions/Logger.swift`).
- Use `Logger` (os), not `print`, for diagnostics. Categories are declared in `Extensions/Logger.swift`.
- Public API has documentation comments.
- New logic comes with tests. New screens come with a preview.
  Existing previews use `PreviewProvider`.
  TODO: Should new previews use `#Preview`?

## Accessibility and localization

- Every interactive control has an accessibility label; layouts support
  Dynamic Type.
- Charts provide an accessibility descriptor (`CKEDataSeries+AXChartDescriptorRepresentable.swift`).
- User-facing strings are localized through `Resources/en.lproj/Localizable.strings`, not a String Catalog.
- TODO: Existing `String(localized:)` calls do not pass `bundle: .module`. Should they, so strings resolve from the package's resources?
- TODO: `CHOOSE_DATE_TIME` is used in `Models/SurveyQuestion.swift` but is not in `Localizable.strings`. Should it be added?
- **Supported languages:** English (`en`)

## Data and dependencies

- Changes to persisted models include a migration path. Here this includes
  the survey step JSON: previously stored values must still decode.
- New Swift packages need a reason in the PR description and a pinned
  version or range. `Package.resolved` is committed.
- There are two `Package.resolved` files: one at the root and one in `CareKitEssentials.xcodeproj`. Keep them in step.
- The CareKit requirement is declared in both `Package.swift` and the Xcode project. Change both.
- Secrets never go in source, plists, or committed xcconfig files.
  CI reads them from GitHub Actions secrets.

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`feat(chart): add a data strategy option`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `cards`, `chart`, `slider`, `survey`, `event-views`, `digital-crown`, `extensions`, `models`, `protocols`, `testhost`, `scripts`.
  TODO: Are these the scopes you want?
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.

## Quirks and gotchas

- The Xcode project lists source files explicitly. Add, rename, or remove files there too, since CI builds with `xcodebuild`.
- The SwiftLint build phase uses `--fix`, so a build can modify source files.
- Retry on failure in the test plan can hide flaky tests.
- `Scripts/generate-documentation` moves `CareKitEssentials.xcodeproj` aside while it builds. If interrupted, look for it in `.build/swift-docc/temporary-workspace-holding-directory/`.
- `.gitignore` ignores `docs/`, so new design docs in `docs/design/` will not be committed by a normal `git add`.
  TODO: Should `docs/design/` be exempted?
- The Codecov badge URL in `README.md` contains a token parameter. A maintainer should check whether it is meant to be public.
- The README link to `CareKitEssentialView` omits the `Protocols/` folder where the file now is.

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
