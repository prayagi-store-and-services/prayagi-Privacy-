# Netra Privacy Protector — UI Implementation Baseline Audit

Date: 2026-12-10
Base branch: `main`
Base commit: `3a731ba72b63bc16756b9d6abfa198328a9b1faa`
Implementation branch: `feature/netra-privacy-protector-ui-20261210`

## Scope

This document records the source-backed baseline before the seven approved UI screens are implemented. It is not a claim that the product's protection capabilities have all passed device testing.

## Repository baseline

- Android app uses Kotlin and Jetpack Compose.
- `applicationId`: `com.aistudio.sensorguard.prvsec` (keep unchanged for this branding/UI work).
- `minSdk`: 24; `targetSdk`: 36.
- Baseline version: 1.4.32 (versionCode 62).
- Existing tracked tree returned 259 entries.
- Existing app destinations are selected by integer indices in `MainActivity.kt`: Guard, Audit, Ledger, Policy, Report, Travel Checking (index 5) and Site Blocking (index 6). Only five items are shown in the bottom NavigationBar; Travel Checking and Site Blocking are reached from Dashboard tools.
- Existing screens and components should be upgraded/reused rather than duplicated.

## Existing screen-to-feature mapping

| Approved screen | Existing source | Reuse / gap |
|---|---|---|
| 1. Home Dashboard + Master Secure Mode | `DashboardScreen.kt`, `PulsingShieldWidget`, `SensorGuardViewModel` | Existing service toggle, shield toggle, emergency lockdown and telemetry exist. No unified multi-module master orchestration/status model yet. |
| 2. Guard Center | `SensorGuardService.kt`, `PolicySettingsScreen.kt`, `AudioLockManager.kt`, `SensorGuardAdminReceiver.kt` | Existing mic lock and camera Device Admin policy; current service applies screen-off policy and call exceptions. Per-app universal foreground-only enforcement is not established. |
| 3. App Security | `AppAuditScreen.kt`, `AppUsesReportScreen.kt`, `AppRiskScanner.kt`, `AccessibilityServiceScanner.kt` | Existing installed-app audit, permission/risk view and report tabs. Must avoid presenting advisory risk scores as proof of malicious behaviour. |
| 4. Network Shield | `SiteBlockingScreen.kt`, `SiteBlockVpnService.kt`, `BankGuard.kt`, `BlocklistUpdater.kt`, `DnsObservationLog.kt` | Existing local DNS-only VPN filter, allowlist, blocklist updates and bank-lookalike warning. VPN requires Android user consent; only one VPN can run at a time. |
| 5. Travel Check | `CameraCheckScreen.kt`, `CameraCheckLogic.kt`, `LanScanner.kt` | Existing five-step magnetic/torch/IR/Wi-Fi/checklist flow. Results are hints, not proof that a room is safe or unsafe. |
| 6. Privacy Ledger | `EventLogScreen.kt`, `PrivacyEvent.kt`, `PrivacyRepository.kt` | Existing event ledger, filters and CSV/forensic text export. Reports must distinguish observed, requested and enforced events. |
| 7. System & Policy | `PolicySettingsScreen.kt`, `SensorGuardViewModel.kt`, `AppUpdater.kt`, `CrashReporter.kt`, `UsagePing.kt` | Existing settings, update handoff, crash reporting, usage counter and OS security checks. Consent/data disclosure needs source-callsite verification. |

## Master Secure Mode — required design contract

The master control must orchestrate existing modules, not merely change a decorative boolean.

Required states:
- OFF
- ACTIVATING
- ON (only when all required, user-enabled modules report verified active state)
- PARTIAL (one or more modules unavailable, permission denied, unsupported or failed)
- ERROR

Candidate modules:
1. SensorGuard service / monitoring.
2. Microphone protection.
3. Camera policy (only when Device Admin is active and OS call succeeds).
4. Network DNS shield (only after Android VPN consent and successful VPN start).
5. App-risk/accessibility monitoring (advisory scan, not a system-wide blocker).
6. Ledger event recording.

OS constraints:
- Android VPN consent is a system-mediated user action. The app cannot silently grant it.
- Device Admin activation is a separate user-mediated system flow.
- Microphone lock is an AudioRecord/Audio Focus mechanism and is not a universal hardware kill switch.
- Camera disable is DevicePolicyManager-wide camera restriction for the user/device, not a per-app foreground/background permission switch.
- Android does not expose a general third-party API that universally revokes every other app's microphone/camera permission on background transition.
- DNS-only VPN filtering does not inspect all traffic and may conflict with Private DNS or another VPN.

Therefore, a single tap may begin a guided activation sequence, but it cannot promise silent, unconditional, whole-phone protection. Each module must report its own result and the master state must be derived from those results.

## Battery / lifecycle findings

- `MainActivity.onCreate` starts `SensorGuardService` by default.
- `MainActivity` currently runs a 30-second `LaunchedEffect` loop to refresh the header date/time.
- `SensorGuardService` registers screen, headset, network, telephony, AppOps/audio recording and camera availability callbacks.
- Dashboard includes an animated pulsing shield.
- A separate draft PR #96 proposes a shared adaptive lifecycle-owned decorative clock. It is unmerged and explicitly states physical power and real Android callback measurements are not proven. Do not assume it is in main.
- Ultra-low-power acceptance requires measured wakeups, CPU time, memory and battery/energy tests on representative devices; source inspection alone cannot prove battery performance.

## Current in-flight upstream work (do not silently absorb)

- Draft PR #131: VPN network-change DNS refresh, IPv6 DNS fallback and fail-open on strict Private DNS. PR description says it is not compiled or device/emulator tested; requires its stated acceptance checks. Not merged into main at audit time.
- Draft PR #96: adaptive decorative clock power stage. It explicitly says local SDK/compiler unavailable and real power measurements remain open.
- These PRs are independent upstream changes. UI branch is based on main commit above; review/merge/rebase them separately after their required checks.

## CI / test baseline

- Android CI workflow `.github/workflows/android-ci.yml` is configured for pushes to `main`, pull requests targeting `main`, and manual dispatch. A feature-branch push alone does not run the full Android build/test workflow.
- Feature-branch pushes currently trigger the separate Analytics consent regression workflow.
- Existing unit/device tests cover several service, DNS, BankGuard, camera-check, usage-ping, crash-report and update contracts.
- No dedicated Compose UI regression test for the seven-screen approved redesign or master orchestration was identified in the tracked test paths.
- No local Gradle build or physical-device test was run as part of this baseline review.

## Branding changes started on implementation branch

The following files were changed on the feature branch only:
- `app/src/main/res/values/strings.xml`: launcher/application label -> Netra Privacy Protector.
- `app/src/main/java/com/example/Brand.kt`: post-redesign app name -> Netra Privacy Protector.
- `app/src/test/java/com/example/BrandTest.kt`: expected name updated.
- `app/src/main/java/com/example/MainActivity.kt`: in-app header branding updated.
- `app/src/main/java/com/example/SensorGuardApplication.kt`: notification channel display names/descriptions updated.

The package/application ID and existing data stores are intentionally unchanged.

## Additional privacy / data-flow verification

- `UsagePing.pingIfDue` is invoked from `MainActivity.onCreate` on a background thread. The preference defaults to enabled. When enabled, it sends at most one daily and one monthly aggregate counter increment to the configured Firestore REST endpoint; the inspected request body contains the aggregate document path and an increment-by-one transform, not an account or install identifier. The user can disable it in Settings. This must be clearly described as optional aggregate usage counting, not described as zero network telemetry.
- `CrashReporter.install` installs an uncaught-exception handler and saves a sanitized crash record locally when a crash occurs. The inspected implementation does not automatically upload the report. A user can preview and manually send it through the crash-report UI; the request goes to the configured FormSubmit email endpoint. The report includes app/version, device model, Android version, crash time and stack frames; exception messages are dropped. UI copy and policy must preserve the manual-send distinction and disclose the destination.
- The crash reporter source still has the legacy internal label `APP_NAME = "SensorGuard"`; it should be updated to the approved brand in a later branding cleanup and its tests updated.
- `MainActivity.onCreate` calls `UsagePing.pingIfDue` before the Compose UI is created and starts `SensorGuardService` by default. These behaviours need to be accounted for in onboarding, master-mode semantics and battery review.

## Next implementation gates

1. Finish source-level callsite and test review for crash reporting, usage ping, updater, permissions and service lifecycle.
2. Implement the shared dark-cinematic UI tokens/components and add screenshot/UI regression coverage.
3. Implement Dashboard screen and the Master Secure Mode state model with truthful module-by-module status.
4. Run Android CI via a PR to main or manual workflow dispatch before claiming build/test success.
5. Request screen-by-screen approval after each implementation increment; do not merge or release without explicit approval.
