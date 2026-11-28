## Verification workflow

Each implementation issue points to its bounded test contract. Use the commands below for the relevant test layer, and run the selected checks before implementation and again after the behavior is in place. For new features, agree on controller tests with fake repository interfaces and device/UI acceptance tests before implementing them. Keep that scope fixed; changes to the agreed test contract require explicit agreement with the lead.

Acceptance requires the relevant local checks, passing mandatory CI, and human review. Report unavailable checks in the PR. Do not treat a successful preview or debug build as proof of repository or UI correctness.

## Android checks

From the repository root, run Android Lint, local unit tests, and the debug APK build:

```bash
bash scripts/check.sh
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
| `app/src/androidTest/` | Intent tests: real screens and Android platform wiring driven on a device or emulator, covering every finished user story area. |
| `scripts/tests/` | Repository command behavior. |

Keep domain constraints in domain tests and persistence invariants in the owning repository suites. Use realistic fixtures and controllable time/randomness. Fakes support isolated UI and controller tests; they do not establish actual Firestore transaction correctness.

## Firebase integration checks

The ordinary unit-test task excludes Firebase integration tests. For backend work, install Node.js 24.12 or newer and the Firebase CLI (`npm install -g firebase-tools`), and make the project JDK, Android SDK, Bash and Python 3 available to terminal commands. These additional tools are not needed for the assigned pure-function unit tests. Run Firebase tests separately:

```bash
bash scripts/check-firebase.sh
```

The script starts disposable Auth, Firestore, and Storage emulators, runs rules and Kotlin repository tests through `:app:firebaseIntegrationTest`, and stops the services. These tests do not require an Android virtual device.

## Coverage

Run line/branch reporting and the scoped pure-logic gate:

```bash
bash ./gradlew :app:unitCoverageReport :app:pureLogicCoverage
```

Reports are under `app/build/reports/jacoco/unitCoverageReport/`. The 100% line/branch gate covers `requireOperation`, `permittedWorkspace`, and image action availability; add new small pure-rule classes deliberately. This is not a module-wide coverage claim.

## Intent tests

The intent tests under `app/src/androidTest` tap through the real Compose screens the way a user would, for example joining a lottery, booking a won campsite, messaging an owner or removing a profile as an administrator. Start an Android Studio emulator, then run the relevant test class using its green Run triangle. Keep these device tests separate from local unit tests.

On macOS/Linux, the full suite can also run against an already running dedicated test device:

```bash
adb devices
ANDROID_SERIAL=emulator-5554 bash scripts/check-android-ui.sh
```

Replace `emulator-5554` with the selected device's serial. On Windows, run `./gradlew.bat --no-daemon --no-configuration-cache :app:connectedDebugAndroidTest -PmapsApiKey=` with a single test device connected, or run tests from Android Studio. The script fails if no tests execute or any test is skipped. Content tests do not require Firebase or production bootstrap. CI provisions its own disposable API 35 device.

## Repository checks

For workflow or repository configuration changes, run the relevant local checks and inspect the **Repository checks** result in the PR. CI supplies the runner-specific configuration tools; ask the lead about infrastructure failures.

For repository command behavior:

```bash
python3 -m unittest discover -s scripts/tests -v
```

## Manual demo

The [README](https://github.com/CMPUT301F26stderr/stderr-campsbridge#getting-started) describes supported debug scenarios and pending integrations. Use the [latest verified APK](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/download/beta/app-debug.apk) to check the shared `main` build. Use previews and human testing to assess visual consistency, long text, system text scaling, and exploratory behavior alongside automated tests.

On Windows, use `gradlew.bat` in place of `bash ./gradlew` for Gradle commands and `py -m unittest discover -s scripts/tests -v` for repository command tests. Local unit tests and coverage tasks can also run from Android Studio's Gradle tool window.
