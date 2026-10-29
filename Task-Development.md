## Start an assigned helper

Follow [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) for branches and PRs. Start after the issue's baseline is accepted and its handoff is supplied. First update your personal branch from main, then fetch and merge the prepared branch named in the issue into it. In Android Studio use Git > Fetch, then Git > Merge. Keep the supplied wiring/tests and your implementation together in the PR; never merge a handoff whose tests are still failing. The issue owns the exact contract, permitted files, test cases, example, production caller, and commands.

1. Open the specified test class in Android Studio and run it using the gutter button. Confirm the documented starting failures.
2. Implement only the permitted function body and its agreed KDoc. Keep tests, factory wiring, and coverage configuration intact.
3. Run the same test class again, then the supplied full-unit and coverage command.
4. Select `debug`, run `app`, and open **Demo tools → Task examples → your task**. Expand **Instructions and binding status** for the exact sample inputs and expected result.
5. Rebuild and reopen the example after changing a Kotlin helper. **Reset example** restores its sample data and controllers. Android activity recreation retains the current task and its in-memory input; finishing the host or restarting the process does not retain a test session.
6. Submit the PR with the test results and a short description of the local behavior. Request the issue author's review.

No Firebase account, cloud records, ADB commands, or completion of another teammate's task is needed for a prepared helper example. Local simulations are labelled and do not verify Firestore transactions or cloud delivery.

## Available examples and placeholders

The accepted B1–B4 baselines supply H01 display-name and H02 contact editors, H03 availability, H04 owner inventory, H05/H06 discovery, H07 lottery schedule validation and H08 participant filtering. They use real feature controllers with independent local records. H01/H04/H07 are integrated into main. H01/H04 handoff branches have been removed; H07 was accepted through PR #84. H02/H03 and H05/H06/H08 retain their existing handoffs. B5/B6 are withdrawn and reopened for smaller team-owned implementation tasks. Their H09/H10/H11 handoffs are Blocked and retained as references only; do not merge those branches or start the old assignments. Their contracts and bindings must be reconciled with the revised implementation before new Ready handoffs are supplied. H12/H13 await B7; later catalogue entries remain pending their baselines and handoffs.

| State | Meaning |
| --- | --- |
| Feature scaffold available | The example uses the implemented feature controller. The assigned function may still be pending. |
| Helper not connected | The baseline has no function reference for this task. Its affected action stays pending; no substitute answer runs. |
| Assigned function connected | The prepared handoff calls the same function used by its production factory. The binding alone does not establish completion; acceptance also requires implemented behavior, passing tests and review. |
| Example pending baseline | Wait for the feature baseline and prepared handoff named in the issue. |

H14 is retired because campsite filtering is already part of its reservation list owner. H15–H24 await B9; their types, contract tests, callers and examples remain pending its handoffs.

The profile examples save only local sample state. Other helper ports may remain disconnected; completing one task never requires implementing a peer task. The shared green baseline contains the example owners; each separate handoff supplies its own initially failing tests, unfinished function, measured-source coverage and production/debug bindings. Follow the issue's branch link rather than assuming those files are already on main.

## Acceptance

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

## Preparing a handoff

The lead completes these steps before moving an assigned function to Ready:

- Confirm the proposed behavior is genuinely unfinished and has a real production caller. Preserve already working behavior.
- Refresh the isolated handoff against its accepted baseline. Include only that task's compiling stub, tests, coverage additions, and bindings; preserve previously integrated helpers.
- In `demo/tasks/TaskExampleBindings.kt`, connect the task's actual function reference in `taskExampleBindings()`. Connect only the relevant port(s), for example `parseName = ::parseDisplayName`. Its production factory must reference that same function. Do not fill peer ports to satisfy the example.
- Preserve completed peer bindings in production when refreshing a handoff. Examples need only their own nullable helper ports; do not connect unrelated helpers or add fallback implementations.
- Supply the task's exact Android Studio/Gradle test entry point and visible example steps. Teammates do not edit factories, Gradle, or demo bindings.
- Verify compilation and the documented expected test failures without merging the unfinished handoff into the shared green branch.

On the shared baseline, unfinished helper ports remain null and completed helpers stay connected. Each prepared handoff connects only its assigned unfinished port. H02/H03 retain their accepted B2 handoffs; H05/H06/H08 retain their accepted B3/B4 handoffs. H09/H10/H11 contain the withdrawn B5/B6 code and are reference-only branches; they must not be merged into current main. Their earlier test results are historical evidence for those branches, not current readiness. Prepare replacement handoffs after the relevant baseline is accepted again. If work has already started, merge the issue's updated handoff into the personal branch and preserve the completed helper body; do not replace it with the supplied placeholder. Preparing an example scaffold does not automatically refresh an isolated task branch or make its handoff ready to assign. Update the issue with the accepted baseline and handoff references before changing it to actionable work.
