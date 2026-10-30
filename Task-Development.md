## Start an assigned helper

Follow [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) for branches and PRs. Start after the issue's baseline is accepted and its handoff is supplied. First update your personal branch from main, then fetch and merge the prepared branch named in the issue into it. In Android Studio use Git > Fetch, then Git > Merge. Keep the supplied wiring/tests and your implementation together in the PR; never merge a handoff whose tests are still failing. The issue owns the exact contract, permitted files, test cases, example, production caller, and commands.

1. Open the specified test class in Android Studio and run it using the gutter button. Confirm the documented starting failures.
2. Implement only the permitted function body and its agreed KDoc. Keep tests, factory wiring, and coverage configuration intact.
3. Run the same test class again, then the supplied full-unit and coverage command.
4. Select `debug`, run `app`, and open **Demo tools → Task examples → your task**. Expand **Instructions and binding status** for the exact sample inputs and expected result.
5. Rebuild and reopen the example after changing a Kotlin helper. **Reset example** restores its sample data and controllers. Android activity recreation retains the current task and its in-memory input; finishing the host or restarting the process does not retain a test session.
6. Submit the PR with the test results and a short description of the local behavior. Request the issue author's review.

No Firebase account, cloud records, ADB commands, or completion of another teammate's task is needed for a prepared helper example. Local simulations are labelled and do not verify Firestore transactions or cloud delivery.

## Feature assignments

For [#94 through #98](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Halfway-Plan#implementation-and-documentation), start from current `main` and add the milestone's prepared tests to your branch. Add the declarations they need, confirm failures come from missing behavior, then implement. Ask Justin about an unclear contract. You don't need a separate test-handoff branch.

Feature owners handle their own screens, controllers, factories/graphs, rules and tests. Justin reviews shared boundaries and integration. Tests and implementation travel in the same PR; the required checks must pass before merge. Run cross-feature journeys once their real destinations are integrated.

Debug provides local scenarios and previews. Use these while building the screens; Justin helps run the Firebase-connected journeys before release.

The earlier H09 through H13/H15 through H24 assignments are closed Not planned. H03 [#37](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/37) and H08 [#42](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/42) still use the small-helper instructions on this page and their named branches.

## Helper acceptance

| Check | Required result |
| --- | --- |
| Contract | The agreed valid, invalid, empty, boundary, and immutability cases pass. |
| Tests | The supplied cases pass without weakening assertions or completing another task. |
| Coverage | The helper's executable source meets its prepared 100% line/branch gate. |
| Scope | Only the permitted implementation and documentation change. |
| Local example | The issue's sample steps produce its stated visible result. |
| Integration | The actual production and debug binding references point to the same implementation; the lead verifies the containing controller. |
| PR | Relevant mandatory checks pass and review is resolved. |

The issue freezes its test scope before implementation. A review finding is fixed against that agreed suite; changing the test contract requires explicit agreement. A screenshot supplements the runnable tests.

Documentation and release preparation can start alongside prerequisite work. Resolve the linked blockers before accepting the final result.

## Local commands

Each issue supplies the precise class name. For example, H05 uses:

```bash
bash ./gradlew :app:testDebugUnitTest --tests '*CampsiteTextMatchTest'
```

Then run the full local suite and prepared coverage gate:

```bash
bash ./gradlew :app:testDebugUnitTest :app:pureLogicCoverage
```

The Gradle commands require your configured Android Studio JDK/SDK. On Windows, use `gradlew.bat` with the same task arguments. Android Studio can run the named test class without a terminal. The checked-in **Task examples** run configuration opens the debug activity directly; select `debug` before using it. A focused test run alone does not establish coverage for all classes measured by the full gate.

## Preparing a small-helper handoff

The lead completes these steps before moving an assigned function to Ready:

- Confirm the proposed behavior is genuinely unfinished and has a real production caller. Preserve already working behavior.
- Refresh the isolated handoff against its accepted baseline. Include only that task's compiling stub, tests, coverage additions, and bindings; preserve previously integrated helpers.
- In `demo/tasks/TaskExampleBindings.kt`, connect the task's actual function reference in `taskExampleBindings()`. Connect only the relevant port(s), for example `parseName = ::parseDisplayName`. Its production factory must reference that same function. Do not fill peer ports to satisfy the example.
- Preserve completed peer bindings in production when refreshing a handoff. Examples need only their own nullable helper ports; do not connect unrelated helpers or add fallback implementations.
- Supply the task's exact Android Studio/Gradle test entry point and visible example steps. Teammates do not edit factories, Gradle, or demo bindings.
- Verify compilation and the documented expected test failures without merging the unfinished handoff into the shared green branch.

On the shared baseline, unfinished helper ports remain null and completed helpers stay connected. H03/H08 retain their named handoffs; before starting, merge accepted main and check the documented initial failures. If work has already started, preserve the completed helper body rather than replacing it with a scaffold. Preparing a shared example doesn't establish that an isolated handoff is current: update the issue with actual compilation and failure results before calling a refreshed handoff Ready.
