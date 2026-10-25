## Verification workflow

An implementation issue specifies its bounded test contract and exact command. Run those tests before implementation and again after implementing the behavior. For new features, agree on controller tests with fake repository interfaces and device/UI acceptance tests before implementing them. Keep that scope fixed; changes to the agreed test contract require explicit agreement with the lead.

Acceptance requires the relevant local checks, passing mandatory CI, and human review. Report unavailable checks in the PR. Do not treat a successful preview or debug build as proof of repository or UI correctness.

## Android checks

From the repository root, run Android Lint, local unit tests, and the debug APK build:

```bash
bash scripts/check.sh
```

With the pinned Nix environment:

```bash
nix develop --command bash scripts/check.sh
```

On Windows PowerShell:

```powershell
.\gradlew.bat --no-daemon :app:lintDebug :app:testDebugUnitTest :app:assembleDebug
```

## Test boundaries

| Location | Responsibility |
| --- | --- |
| `app/src/test/.../domain/` | Pure model validation and derived values. |
| `app/src/test/.../data/firestore/` | Exact document contracts and shared listener behavior. |
| `app/src/test/.../integration/firebase/` | Repository queries, coordinated writes, concurrency, and interrupted-operation recovery against local emulators. |
| `app/src/test/.../ui/` | ViewModel/controller contracts with fake dependencies and controlled coroutine scheduling. |
| `app/src/test/.../testsupport/` | JUnit rules, fixtures, and emulator setup, without business assertions. |
| `app/src/debug/.../testsupport/` | Shared debug fakes and controllable time, without JUnit dependencies. |
| `app/src/androidTest/` | Compose interactions and Android platform wiring on a device or emulator. |
| `scripts/tests/` | Repository command behavior. |

Keep domain constraints in domain tests and persistence invariants in the owning repository suites. Use realistic fixtures and controllable time/randomness. Fakes support isolated UI and controller tests; they do not establish actual Firestore transaction correctness.

## Firebase integration checks

The ordinary unit-test task excludes Firebase integration tests. Run them separately:

```bash
nix develop --command bash scripts/check-firebase.sh
```

The script starts disposable Auth, Firestore, and Storage emulators, runs rules and Kotlin repository tests through `:app:firebaseIntegrationTest`, and stops the services. These tests do not require an Android virtual device.

## Coverage

Run line/branch reporting and the scoped pure-logic gate:

```bash
nix develop --command bash ./gradlew :app:unitCoverageReport :app:pureLogicCoverage
```

Reports are under `app/build/reports/jacoco/unitCoverageReport/`. The 100% line/branch gate covers `requireOperation`, `permittedWorkspace`, and image action availability; add new small pure-rule classes deliberately. This is not a module-wide coverage claim.

## Device and UI checks

Run instrumented tests on a disposable API 35 device:

```bash
nix develop .#ui --command bash scripts/check-android-ui.sh
```

The host must provide usable KVM. To use an already running dedicated test device, set `ANDROID_SERIAL` instead. The script fails if no tests execute or any test is skipped. Content tests do not require Firebase or production bootstrap. Instrumented tests are separate from local unit tests.

## Repository checks

For workflow or repository configuration changes:

```bash
nix develop .#repository --command bash scripts/check-repository.sh
```

For repository command behavior:

```bash
nix develop .#hooks --command python3 -m unittest discover -s scripts/tests -v
```

Local file and secret audits are in the [Development guide](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Development-Guide#file-and-secret-checks).

## Manual demo

The [README](https://github.com/CMPUT301F26stderr/stderr-campsbridge#getting-started) describes supported debug scenarios and pending integrations. Use the [latest verified APK](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/download/beta/app-debug.apk) to check the shared `main` build. Use previews and human testing to assess visual consistency, long text, system text scaling, and exploratory behavior alongside automated tests.
