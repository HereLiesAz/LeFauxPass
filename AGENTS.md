## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` has a table with one outcome badge per workflow (Execution: Central or Local). Each badge URL on `workflows.hereliesaz.workers.dev` returns the latest outcome. Append `&view=run` for the run itself.
- **Logs:** per-run `outcome.json` and `logs.zip` live on the `workflow-outcomes` branch under `runs/<run-id>/<attempt>/`. Fetch the branch and read them before guessing why a run failed. Central hand-off runs are trackers, not execution.
- **Hooking in:** do not poll or sleep. Subscribe to the PR (`subscribe_pr_activity`). CI results, reviews and comments arrive as events. When nothing is left to do, end your turn. An event wakes you.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# LeFauxPass Agent Guide

This file is the working guide for automated coding agents operating on **HereLiesAz/LeFauxPass**. Ignore older assumptions about unrelated projects; this repository is LeFauxPass.

## Source of truth

The canonical implementation is the Compose Multiplatform project at the repository root:

- module: `:shared` — all UI (common Compose), Android library + Kotlin/Wasm PWA targets
- module: `:app` — Android host (`MainActivity`, `ExpirationManager`, `GitHubUpdater`)
- package / application ID: `com.hereliesaz.lefauxpass`
- UI: Kotlin + Compose Multiplatform (`shared/src/commonMain`)
- default branch: `master`
- min SDK: 26
- compile / target SDK: 37
- dependency catalog: `gradle/libs.versions.toml`

`LeFauxPassRN/` and `rta-ticket-clone/` are alternate/historical implementations. Do not modify them as a substitute for changing the native Android app unless the task explicitly names them.

## Current native behavior

`App.kt` (shared) opens on `TicketDetailsScreen`; "Activate ticket" shows a confirmation bottom sheet, "Activate" switches to the ticket screen, and back (arrow or system) from the ticket screen opens `MyTicketsScreen` (`MyTicketsScreen.kt`), whose green active-ride card returns to the ticket screen. The ticket screen renders live clock, expiration information, and the looping animation.

Screens live in `shared/src/commonMain`. Platform specifics go through `PlatformHooks` (`Platform.kt`): Android implements it in `MainActivity.kt`; the PWA in `shared/src/wasmJsMain` (`WebPlatformHooks.kt`: localStorage, browser-history back). The PWA has no updater; new deploys reach it through its network-first service worker (`sw.js`).

The Le Pass card, the RTA logo square, and the My tickets tab icons are bitmaps sliced from reference screenshots (`shared/src/commonMain/composeResources/drawable`); the repo has no script font for the "Le Pass" watermark.

The production animation is `TicketAnimation.kt` in shared Compose. Android and the PWA draw editable circle layers from a radius and duration table measured from `LeFauxPassRN/assets/animation.webp`. Change the palette in `TicketAnimationColors`. The renderer uses a static logo crop from the same source.

`ExpirationManager.kt` persists the expiration timestamp locally in `SharedPreferences`.

`GitHubUpdater.kt` checks the GitHub Releases collection, including prereleases. Automatic checks are throttled to six hours; manual checks bypass the throttle. It selects the newest eligible APK, verifies GitHub's SHA-256 digest when available, validates package ID and signer, rejects non-upgrades, and then launches Android's package installer through `FileProvider`.

The updater may direct the user to Android's "Install unknown apps" settings when permission is not yet granted, then resumes the pending install when the activity returns.

## Build

Use the root Gradle wrapper:

```sh
./gradlew assembleDebug
```

PWA (output in `shared/build/dist/wasmJs/productionExecutable`):

```sh
./gradlew :shared:wasmJsBrowserDistribution
```

Useful verification:

```sh
./gradlew testDebugUnitTest assembleDebug
```

The Gradle daemon and CI use JDK 21. Android compile options and the Kotlin JVM target are also 21.

Do not regenerate a vendor-specific daemon toolchain file unless required. A previous JetBrains JDK 21 auto-provisioning configuration caused CI failures because the provisioned toolchain did not satisfy Gradle's required JDK executables.

## CI / release behavior

`.github/workflows/build-apk.yml` currently:

1. checks out the repository,
2. injects optional service configuration,
3. generates the signing keystore from repository secrets,
4. sets up Temurin JDK 21,
5. runs `assembleDebug` with the commit count supplied as `versionBuild`,
6. creates a GitHub issue on build failure.

`.github/workflows/deploy-pwa.yml` builds the PWA on every push/PR and deploys it to GitHub Pages from `master` only. Pages must be set to source "GitHub Actions" in repository settings.

Branch pushes and pull requests run debug CI. The central Android GitHub Release workflow in `HereLiesAz/workflows` builds signed APKs with `assembleRelease` and publishes them under the three-part version tag. The in-app updater discovers APKs through the Releases collection, including older prereleases.

## Versioning

`version.properties` is the root version input. It records the version components and the last published Android version code.

The Android Gradle configuration uses CI's `versionBuild` as `versionCode` and produces `versionName` as `major.minor.patch.build`. CI uses the same four-part version in APK asset names. The default pink in `3.0.1` is `#FF9EC4`. Preserve this release baseline when adjusting the default color unless the user requests a version change. The My tickets hamburger menu opens a color wheel with brightness and hex input. Applying a color saves its ARGB value and changes the ring and inset. “Share this app” opens a bundled QR code for the workflows gateway download URL, which resolves the latest regular release APK at scan time. “Need more?” opens an email draft. The screen shows a tip on the first visit. Android uses SharedPreferences and the PWA uses localStorage for both preferences.

## Change discipline

- Prefer one coherent commit for one requested change set.
- Preserve existing behavior unless the user asks to alter it.
- Verify the actual referenced asset or code path before replacing media.
- Do not infer that a published APK matches `master`; inspect the release target commit when that distinction matters.
- Keep documentation synchronized with implementation changes.
- Never put credentials, signing material, API keys, or generated keystores into source control.
- Avoid editing generated or unrelated legacy files simply because they have similar names.

## Documentation

Repository-facing documentation consists of:

- `README.md` — project overview and current architecture
- `AGENTS.md` — automation/development guidance
- `LeFauxPassRN/README.md` — status and setup of the alternate RN prototype
- `app/src/main/assets/privacy_policy.txt` — privacy disclosure bundled with the Android app

When behavior affecting networking, storage, permissions, releases, or the animation changes, update the relevant documentation in the same change set.

_Last updated: September 20, 2026._
