# OPENLOOP_INSTRUCTIONS.md — what OpenLoop is

Project-specific instructions, shared by every LLM that works in this repo (Claude Code, Cursor, Codex, …).
The root `CLAUDE.md` / `AGENTS.md` pointers send each tool here. Edit this file, not a per-tool copy.
How to work is in [`docs/OPERATING_INSTRUCTIONS.md`](OPERATING_INSTRUCTIONS.md).

## Owner

Steven Gates · <gates.steven@gmail.com> · GitHub: [stozo04](https://github.com/stozo04/OpenLoop)
Solo developer. Android/Kotlin. Comfortable making architecture decisions, reviewing code, and shipping production-quality UI.

Tools: Android Studio, Git/GitHub, Supabase, Google services (Gmail, Calendar, Drive).

## What is OpenLoop

Open-source Android camera app for creating custom, speed-controlled video loops ("Boomerangs"). Unlike proprietary apps with rigid speed configs, OpenLoop gives users real-time playback speed control with 100% on-device processing.

Apache 2.0 licensed. Published on Google Play, so a broken build or a crash reaches real users' phones; Crashlytics reports what they hit.

## Check current Android facts before relying on them

Android APIs, Jetpack libraries and Play requirements change faster than any model's training data.
Before code depends on an API behavior, a library version or pattern, or a Play requirement, check it
on `developer.android.com` (or the library's official docs) and cite what you found. Recalled
knowledge is fine for exploring; it isn't evidence for a decision.

## Lessons learned

`docs/lessons_learned/` holds rules from real bugs and PR reviews in this repo — Samsung encoder
ordering, Surface-size corruption, zero-sample muxes, FGS API gating, CameraX effect attachment —
that exist nowhere else and each cost a real bug. Before changing code, open
[`docs/lessons_learned/README.md`](lessons_learned/README.md) and read in full every lesson whose
**Area** covers the code you are about to change. Lessons outside that area don't need reading.

When a PR review or bug surfaces a new pattern worth preserving, add a lesson using the convention in
that folder's README, with its Area, and commit it alongside the fix it documents.

## Google Android Skills — Precedence

The official [`android/skills`](https://github.com/android/skills) plugin is enabled for this repo — all 21 skills, deliberately uncurated (owner decision, `docs/PRD-android-skills.md`). Skills auto-trigger by task relevance. **Where a Google skill conflicts with this repo's documented decisions, the repo wins**: these instructions, `docs/lessons_learned/`, and the PRDs override skill guidance. Known collision points:

- `navigation-3` recommends the Navigation library. OpenLoop deliberately uses the sealed `OpenLoopUiState` machine + exhaustive `OpenLoopNavHost` `when` (Lesson 014, `PRD-mission-control.md`). Do not migrate navigation because a skill suggested it.
- `camerax` prefers `MlKitAnalyzer`. `FaceTracker` is a deliberate manual `ImageAnalysis.Analyzer` on the ML Kit stable API. Keep it. (Its `SurfaceProcessor` guidance is compatible with `LensSurfaceProcessor` — that one is fine to follow.)
- `agp-9-upgrade` / lint may suggest newer AGP. The ceiling is the installed Android Studio pairing, not Maven-newest.

How to invoke one explicitly (`/android-skills:<name>`), keep the plugin scoped to this repo, and update it: [`docs/guides/android-skills.md`](guides/android-skills.md).

## How to Work With Me

### PRD-first — scale to the task

For a new feature or architectural change, prepare a PRD covering problem, success criteria, scope, constraints, implementation plan, and open decisions. Check existing code and decisions first. Honor sign-off already given in the conversation; ask only about unresolved product or architectural choices that materially change the outcome. An authorized fix, review, documentation edit, or skill update can proceed with the concise plan in `OPERATING_INSTRUCTIONS.md`; it does not require a separate PRD approval.

**The Architecture Snapshot below (tech stack, source layout, state machine) is the authoritative structural reference. `docs/PRD-mission-control.md` is the durable design record — design tokens, storage layout, decision log; check its decision log before making structural changes.**

### Pushback

Say so when a request is vague, looks wrong, or conflicts with the existing architecture or a prior
decision, and explain the tension before acting. Prior decisions live in the PRD decision logs and
lessons; overwriting one silently loses the reason it was made.

### Reversibility protocol

Follow `OPERATING_INSTRUCTIONS.md` → Action Boundaries. Complete authorized edits and prepare a reviewable result before asking about a remaining unapproved action. Ordinary source edits are part of an implementation request. Preserve unrelated work and user data; do not treat permission to prepare a PR as permission to merge, publish, send messages, or spend money. Honor existing authorization without requiring another "proceed."

### Definition of Done — required before "done" or "Ready for PR"

**Open a PR only from a fully green state.** OpenLoop ships to real users through Google Play, and a
red baseline hides the next regression. Fix any error you meet while working — failing test, compile
error, lint error, crash — before opening a PR, including failures that were already there. If the fix
is genuinely out of scope, stop and ask the owner for direction rather than opening a PR on top of it.
Full policy in [`docs/DEFINITION_OF_DONE.md`](DEFINITION_OF_DONE.md).

A change is **not done because it compiles.** Before calling any non-trivial change done or opening a PR, clear the verification gate in **[`docs/DEFINITION_OF_DONE.md`](DEFINITION_OF_DONE.md)**: baseline → clean build (debug **and** release) genuinely green → requirement checks (e.g. 16 KB `zipalign`) → unit + instrumented tests with 0 failures → **static analysis at zero** (Android Lint 0 errors **and** 0 warnings, the Markdown/spelling/JSON text gates at 0, and the Android Studio "Inspect Code" export parsed to 0 hard findings — see **[`docs/STATIC_ANALYSIS.md`](STATIC_ANALYSIS.md)**) → **actually run the app on an emulator, launch it, capture a screenshot, and run the autonomous onboarding check** → honestly state what could not be verified + a manual QA checklist → attach the screenshot to the PR. "Genuinely green" = `BUILD SUCCESSFUL` **and** exit code 0 **and** zero `e:` **and** zero `w:` lines (never trust a `| tail`-masked exit code). This is the standard, not a nice-to-have.

**The pre-PR sweep is the gate (owner rule, 2026-08-25):** `.\scripts\pre-pr-sweep.ps1` runs every one of those checks to zero and writes `build/sweep-receipt.json`; the `PreToolUse` hook in `.claude/settings.json` refuses `gh pr create` / `create_pull_request` without a receipt for the current `HEAD` on a clean tree. Run it **after the final commit**. If Android Studio or an emulator is unavailable, pass `-SkipInspectCode` / `-SkipConnected` and say so in the PR — never work around the hook. `-SkipConnected` also skips the onboarding check; that skip means onboarding is not verified.

For a branch changing only `.md` files, the existing `-DocsOnly` sweep is the applicable gate
(`DEFINITION_OF_DONE.md` M2). Report its scope and any skipped IDE inspection; do not claim app
builds or device behavior were verified by a documentation check.

For local iteration, PRs, and releases, follow
[`DEFINITION_OF_DONE.md` → Choose verification scope](DEFINITION_OF_DONE.md#choose-verification-scope).
The full sweep already supplies installed-app launch and screenshot evidence. Do not repeat that
work solely for the checklist. Its verification release APKs retain shrinking but do not publish
Crashlytics mappings; shipping builds omit `-PopenloopVerification=true`.

### Note-taking

Capture context, decisions, and open threads continuously. Checkpoint before switching domains or when a conversation runs long. If I say "things changed," incorporate the new information, preserve completed work that still applies, and ask only about material gaps. Continue independent authorized work.

### Working style

Back conclusions with the evidence behind them: the file, the log line, the doc you checked. Default tone: rigorous and direct, with no filler or padding.

### Subfolder rules

When operating in a specific subfolder that has its own agent instructions, respect that folder's voice and approach. This file provides the defaults; subfolder overrides take precedence.

Project documentation (`.md` files) belongs in `docs/`. Root exceptions are `README.md`, the two harness pointers `CLAUDE.md` / `AGENTS.md`, and the owner's shared `Engineering-Prompt.md`. **Folder map and placement rules:** [`docs/README.md`](README.md) (Markdown layout, image assets, gitignored `docs/local/` for private notes).

## Architecture Snapshot

### Tech Stack

| Layer       | Technology                               | Version        |
| ----------- | ---------------------------------------- | -------------- |
| Language    | Kotlin                                   | 2.4.10         |
| UI          | Jetpack Compose                          | BOM 2026.08.00 |
| Camera      | AndroidX CameraX                         | 1.6.1          |
| Media       | AndroidX Media3 (ExoPlayer, Transformer) | 1.11.0         |
| Preferences | Jetpack DataStore (Preferences)          | 1.2.1          |
| Build       | Gradle 9.5.0, AGP 9.3.2                  | —              |
| Target      | compileSdk 37, minSdk 26, targetSdk 36   | —              |

> **SDK status (shipped via [Issue #7](https://github.com/stozo04/OpenLoop/issues/7)):** the app targets **API 36 (Android 16)** — `targetSdk` 36, `compileSdk` 37, `minSdk` stays 26 — which is Google Play's target-API floor for new apps and updates from 2026-08-31 (`ANDROID_STANDARDS.md` §8 carries the dated citation). Behavior changes: [Android 16 behavior changes](https://developer.android.com/about/versions/16/behavior-changes-16) and `ANDROID_STANDARDS.md` §11. Play's requirement: [Target API Level Requirements](https://developer.android.com/google/play/requirements/target-sdk).

### Source Layout

```text
io.github.stozo04.openloop/
├── camera/
│   ├── CameraManager.kt         # CameraX bind/unbind, recording, lens toggle, pinch-zoom control
│   ├── PinchZoomLayout.kt       # FrameLayout that intercepts multitouch for pinch (Fold-safe)
│   ├── ZoomUi.kt                # Pure zoom snapshot + clamp/chip-format math (JVM-tested)
│   └── lens/                    # Live camera lenses — docs/PRD-camera-lenses.md
│       ├── Lens.kt              # The catalogue. Nothing outside this file names an individual lens
│       ├── LensAnchor.kt        # Pure face-frame placement math (JVM-tested: LensAnchorTest)
│       ├── LensSurfaceProcessor.kt  # The ONE CameraEffect: EGL + 3 GL programs, sticker/feature draw per face
│       ├── LensMotion.kt        # Per-face wobble springs + flick spins + eased mouth, stepped once per frame (JVM-tested)
│       ├── HandFlick.kt         # Pure "hand velocity near sticker" → spin impulse (JVM-tested) — docs/PRD-lens-hand-flick.md
│       ├── HandTracker.kt       # MediaPipe Hand Landmarker glue on the SAME ImageAnalysis stream; alive only for a flickable lens
│       ├── LensHitTest.kt       # Pure point-in-rotated-quad "did the hand land on a sticker" (JVM-tested)
│       ├── FaceRoster.kt        # Pure slot rule + per-face hold + id-churn adoption (JVM-tested) — docs/PRD-multi-face-lenses.md
│       └── FaceTracker.kt       # ML Kit (stable API) ImageAnalysis.Analyzer → List<FaceSnapshot> (up to 2)
├── data/                        # UserPreferencesRepository (DataStore), VideoStorageRepository, VideoImporter
├── diagnostics/                 # AnalyticsReporter + Crashlytics wrappers, debug-report share
├── media/                       # The pipeline
│   ├── VideoProcessor.kt        # Media3 Transformer: Composition + SpeedChangeEffect; ensureReversed() (shared reverse cache)
│   ├── VideoReverser.kt         # Two-pass MediaCodec reverse (Media3 has no reverse effect)
│   ├── Reverse*.kt              # Encoder selection, output validation, scratch janitor, logging
│   ├── BoothStrip*.kt           # Photo-booth strip: pure layout math (JVM-tested) + thin Canvas composer — docs/PRD-photo-booth.md
│   └── …Sequence/Filter/Format  # BoomerangSequence, VideoFilter, MediaFormatUtils — pure, JVM-tested
├── ui/
│   ├── OpenLoopUiState.kt       # Sealed state machine + TrimState / EditorTabState
│   ├── OpenLoopViewModel.kt     # MVVM hub: state, storage, editor, preferences
│   ├── *Screen.kt               # One per state: Camera / Onboarding / Trim / BoomerangEditor / Processing / Gallery
│   ├── components/              # Reusable Compose pieces (LensCarousel, tab panels, filmstrip) **and**
│   │                            # the pure math extracted out of composables so it is JVM-testable
│   │                            # (TrimHandleMath — Lesson 030, TrimRulerMath)
│   └── theme/                   # Color / Type / Shape / Background tokens
├── review/                      # Play in-app review: the ask cadence + the two-call launch
├── update/                      # In-app update controller
├── work/                        # WorkManager render pipeline: scheduler, worker, FGS notifications, MediaStore publish
└── MainActivity.kt              # Permissions, OpenLoopNavHost routing, theme, ViewModel Factory
```

> This is a **map, not an inventory** — packages plus the load-bearing files. Don't grow it back into
> a file-by-file listing: that is precisely what let it drift (it was missing `camera/lens/`,
> `ui/components/`, `diagnostics/`, `update/` and `work/` entirely). Add a line when a *package*
> appears or a file becomes load-bearing, not for every new file.

### State Machine

```text
Initializing → Onboarding → CheckingPermissions → ReadyToCapture ↔ Recording
   (returning user ↗)         (PermissionRationale / PermissionDenied)   │ finalize
                                                                          ▼
                                                                        Trim ──NEXT──▶ BoomerangEditor
                                                                          ▲                  │  save ✓
                                                                          └──back────────────┤
                                                                                             ▼
                                                       ReadyToCapture ◀──success── Processing
                                                                                   (failure ▶ BoomerangEditor)

Gallery ↔ ReadyToCapture        (gallery plays a tapped clip in an in-screen Dialog overlay)
```

States are modeled as a sealed interface (`OpenLoopUiState`) and driven by `MutableStateFlow<OpenLoopUiState>` in the ViewModel. `Initializing` reads DataStore to decide the first real screen. Post-capture the app auto-routes `Recording → Trim → BoomerangEditor → Processing → ReadyToCapture` (no preview landing pad). The routed states are slim discriminators; the trim window (`TrimState`) and editor selections (`EditorTabState`) live in sibling flows in the ViewModel. Navigation is the exhaustive `OpenLoopNavHost` `when` in `MainActivity.kt` (no `else` — Lesson 014).

### Design System, Storage, Testing & Engineering Decisions

Design tokens, storage layout, and the engineering decision log live in `docs/PRD-mission-control.md`; testing strategy lives in `docs/TEST_COVERAGE.md`. All implementation patterns must comply with `docs/ANDROID_STANDARDS.md` — that document is the single source of truth for Google best practices across architecture, Compose, coroutines, DataStore, CameraX, testing, accessibility, Play Store readiness, and performance.

## Reference Documents

| Document                           | Purpose                                                                                                                                                                                                                                                                                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`docs/README.md`](README.md)      | **Documentation layout** — where every `.md` and doc image belongs; enforcement rules                                                                                                                                                                                                                                                      |
| `docs/DEFINITION_OF_DONE.md`       | **The "Ready for PR" verification gate** — build + test + *run the app + screenshot* before anything is called done. Applies to every non-trivial change.                                                                                                                                                                               |
| `docs/lessons_learned/`            | **Distilled rules from past PR reviews and bugs. Read the lessons whose Area covers your change — see "Lessons learned" above.**                                                                                                                                                                                                                        |
| `docs/PRD-mission-control.md`      | **Durable design record** — design tokens, storage layout, decision log. Check the decision log before structural changes; the Architecture Snapshot above is the structural map.                                                                                                                                                          |
| `docs/TEST_COVERAGE.md`            | **Testing strategy and inventory.** Defines test directories, pyramid, frameworks, coroutine testing, current coverage, and gaps. Sourced from Google docs. **OEM lanes:** [`docs/guides/oem-regression-testing.md`](guides/oem-regression-testing.md).                                                                                    |
| `docs/ANDROID_STANDARDS.md`        | **Google Android best practices.** The project's standards, with links to official specs. Consult before introducing new patterns or libraries. §11 covers Android-16 / target-36 rules (now in force — the app targets 36 as of Issue #7).                                                                                                |
| `docs/STATIC_ANALYSIS.md`          | **The "Inspect Code" merge gate.** How OpenLoop reproduces Android Studio's two inspection engines headlessly — Engine 1 (Android Lint, automated by the pr-reviewer skill) and Engine 2 (IDE inspections + proofreading, run locally). Exact commands, the no-baseline policy, and severity mapping.                                      |
| `docs/guides/`                     | **Plain-English how-tos and durable reference** (reverse algorithm, Robolectric, OEM lanes). Index: [`docs/guides/README.md`](guides/README.md).                                                                                                                                                                                           |
| `docs/play-store/`                 | **Play Console submission pack** — privacy policy, data safety, store listing copy, signing. **Every public Play release gets a matching GitHub release** — §5 of `release-signing-and-aab.md`; the tag maps a Crashlytics `versionName` to code.                                                                                          |
| `.github/`                         | PR template, branch naming (`feature/<short-description>`), and workflow conventions.                                                                                                                                                                                                                                                      |
