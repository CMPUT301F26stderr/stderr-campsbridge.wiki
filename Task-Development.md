## Start an assigned helper

Follow [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) for branches and PRs. Start after the issue's baseline is accepted and its handoff is supplied. The issue owns the exact contract, permitted files, test cases, example, production caller, and commands.

1. Open the specified test class in Android Studio and run it using the gutter button. Confirm the documented starting failures.
2. Implement only the permitted function body and its agreed KDoc. Keep tests, factory wiring, and coverage configuration intact.
3. Run the same test class again, then the supplied full-unit and coverage command.
4. Select `debug`, run `app`, and open **Demo tools → Task examples → your task**. Expand **Instructions and binding status** for the exact sample inputs and expected result.
5. Rebuild and reopen the example after changing a Kotlin helper. **Reset example** restores its sample data and controllers. Android activity recreation retains the current task and its in-memory input; finishing the host or restarting the process does not retain a test session.
6. Submit the PR with the test results and a short description of the local behavior. Request the issue author's review.

No Firebase account, cloud records, ADB commands, or completion of another teammate's task is needed for a prepared helper example. Local simulations are labelled and do not verify Firestore transactions or cloud delivery.

## Available examples and placeholders

The debug catalogue has examples for H01–H13, covering the profile editors, owner availability, campsite ordering/search/capacity, lottery windows/participants, Inbox order/count, booking dates, and reservation category/order. Feature scaffolds and helper implementations have separate states:

| State | Meaning |
| --- | --- |
| Feature scaffold available | The example uses implemented feature code or the schedule validator's direct input/result panel. The assigned function may still be pending. |
| Helper not connected | The lead has not supplied this task's function reference in the handoff. The affected action remains pending; no substitute answer runs. |
| Assigned function connected | The handoff calls the real assigned function. Passing tests and review are still required. |
| Example pending baseline B9 | Administration/audience example and contract are placeholders. Wait for its baseline and handoff. |

H14 is retired because reservation campsite filtering is already part of the list owner. It is not an unimplemented exercise. H15–H24 are assigned against B9. Their issues define the supplied-value behavior; types, compiling tests, production callers and examples remain pending the B9 handoffs.

Discovery examples give unrelated predicates fixed match outcomes and retain supplied ordering. The reservation-ordering example uses literal per-record category facts. The Inbox examples supply a fixed peer ordering/count. These substitutions live only in the task host; the assigned helper itself is never replaced. Supply example data and inspect it with the task's instructions rather than assuming every fixture decision represents a completed feature.

The lottery-window example calls the real validator on four explicit sets of instants. It does not save or publish a lottery. The booking-night example opens only the real dates step and exposes no reservation submission. Profile and availability saves change local sample state only. Inbox opens its supplied saved draw and updates its local receipt.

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

## Local commands

Each issue supplies the precise class name. For example, the text-matching handoff uses:

```bash
nix develop --command bash ./gradlew :app:testDebugUnitTest --tests '*CampsiteTextMatchTest'
```

Then run the full local suite and prepared coverage gate:

```bash
nix develop --command bash ./gradlew :app:testDebugUnitTest :app:pureLogicCoverage
```

On Windows, use `gradlew.bat` with the same task arguments. Android Studio can run the named test class without a terminal. The checked-in **Task examples** run configuration opens the debug activity directly; select `debug` before using it. A focused test run alone does not establish coverage for all classes measured by the full gate.

## Preparing a handoff

The lead completes these steps before moving an assigned function to Ready:

- Confirm the proposed behavior is genuinely unfinished and has a real production caller. Preserve already working behavior.
- Refresh the isolated handoff against its accepted baseline. Include only that task's compiling stub, tests, coverage additions, and bindings; preserve previously integrated helpers.
- In `demo/tasks/TaskExampleBindings.kt`, connect the task's actual function reference in `taskExampleBindings()`. Connect only the relevant port(s), for example `matchesText = ::matchesCampsiteText`. Its production factory must reference that same function. Do not fill peer ports to satisfy the example.
- Keep completed peers real in production. Debug examples supply only their own documented fixed peer outcomes, so unrelated incomplete tasks do not block this handoff.
- Supply the task's exact Android Studio/Gradle test entry point and visible example steps. Teammates do not edit factories, Gradle, or demo bindings.
- Verify compilation and the documented expected test failures without merging the unfinished handoff into the shared green branch.

Current shared bindings intentionally remain null. Preparing an example scaffold does not automatically refresh an isolated task branch or make its handoff ready to assign. Update the issue with the accepted baseline and handoff references before changing it to actionable work.
