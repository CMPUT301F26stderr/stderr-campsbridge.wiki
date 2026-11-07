Start here when taking an assigned issue. Use the [Development guide](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Development-Guide) for local setup and [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo) for test commands and boundaries.

**Final task setup**

Story wording, acceptance criteria, estimates and risks live in the parent backlog. Read that parent before starting; each child gives the files, starting example, steps and integration point.

Final work waits for [Part 3 submission #74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74). For new screens, @by-justin will prepare the route, empty factory and resource file before you start. Coordinate changes to `AppDestination`, `AppNavigation`, `AppRepositories`, `ViewModelFactories` and `TaskExampleBindings` with @by-justin; work in the feature files listed in your task.

## Branch convention

`main` is the team's shared integration branch. Each member keeps a personal Part 3 branch named `part3/<name>`, such as `part3/justin` or `part3/yuduo`. Create it from the latest `main` and open pull requests into `main`. Everyone uses the same repository; a separate GitHub fork is unnecessary.

Only @by-justin updates `main` and merges pull requests into it. Members push their personal branches, resolve checks/review, and request integration from the lead. The `main` branch-protection allowlist permits only @by-justin, including administrators; the separate collab ruleset enforces review and checks.

Keep one focused pull request open per personal branch. Every push to that branch becomes part of its open PR. Finish that PR before starting unrelated work there. Coordinate a temporary task branch with the lead when work needs a separate PR.

Commit with your own Git identity. Push to your own branch and keep it after merging. Coordinate changes to shared files or interfaces with their owners before editing them.

## 1. Read the issue

- Confirm that you are the assignee and check native dependencies and the readiness checklist. Helper work starts after its baseline and handoff are accepted. Move ready work to **In Progress** in the [Project](https://github.com/orgs/CMPUT301F26stderr/projects/3).
- Read the parent story criteria and your task’s permitted files, starting example and steps. The [testing guide](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo) has the test commands. Ask in the issue if a contract is unclear.
- Check that the task's scaffold and tests are available on `main`. If the issue specifies additional setup or a prepared task branch, follow those instructions. Do not start from the lead's unfinished development branch by default.

Use the parent backlog for acceptance criteria and the assigned task for implementation notes. For a small implementation exercise, implement the assigned function and keep the supplied tests and production integration intact. Do not complete other members' reserved functions as incidental cleanup.

## 2. Create your branch once

For a new local checkout:

```bash
git clone git@github.com:CMPUT301F26stderr/stderr-campsbridge.git
cd stderr-campsbridge
git switch main
git pull --ff-only origin main
git switch -c part3/your-name
```

Replace `part3/your-name` throughout this guide with your agreed personal branch name. If the branch already exists locally, switch to it instead of creating it again. If it exists only on GitHub, use `git fetch origin` followed by `git switch --track origin/part3/your-name`.

Complete the [local setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Development-Guide) and install the pre-commit hooks before making your first commit.

## 3. Start each task from the latest main

First run `git status`. Commit your current work on its own branch before switching or merging; do not discard changes to make the commands work. With a clean working tree:

```bash
git fetch origin
git switch part3/your-name
git merge origin/main
```

This incorporates the latest shared work into your personal branch. It preserves your existing commits. Repeat it when another PR merges and before your own PR is merged.

For a helper with a prepared handoff, fetch and merge the issue's named `origin/part3/...` branch into your personal branch next. Android Studio Git > Merge provides the same operation. This supplies the unfinished function, tests, coverage and bindings; do not merge a teammate's unrelated handoff. Keep these supplied changes in your implementation PR, and do not merge it to main while its tests are red.

If Git reports conflicts, read the affected files and preserve both intended changes. Consult the other author when behavior or ownership is unclear. Resolve each conflict, stage the resolved files, and run `git commit` to finish the merge. Test the combined result before pushing. Do not accept every change from one side just to remove conflict markers.

## 4. Implement, test, and commit

1. Run the issue's contract tests first and confirm the documented starting result. A reserved implementation may initially fail those tests.
2. Implement the specified behavior in the permitted files. Use the completed example and shared components instead of creating parallel conventions.
3. Run the same tests again, then the relevant broader checks below. Expected exercise failures must be resolved before merging. Report unrelated failures to the lead rather than weakening tests or completing another member's task.
4. Review the diff and commit only your intended files. The example path below must be replaced with the files you changed.

```bash
git status
git diff
git add path/to/changed-file.kt
git diff --cached
git commit -m "feat: implement assigned validation rule"
git push -u origin part3/your-name
```

Hooks may fix formatting or whitespace and stop the commit. Review their changes, stage the affected files again, and retry. Do not bypass a failing hook. Subsequent updates use `git push`.

At the end of a work session, commit and push your progress to your personal branch. Keep an unfinished PR as a draft and record remaining work in the issue. Merge when the task meets its acceptance and review requirements.

Use these checks according to the change:

| Change | Verification |
| --- | --- |
| Assigned function | Focused contract tests; commands are in [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo). |
| Android application code | `bash scripts/check.sh` for Android Lint, local unit tests, and the debug build. |
| Firestore, Storage, or repository behavior | Also run `bash scripts/check-firebase.sh` after the [Firebase test setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo#firebase-integration-checks). |
| Compose interactions or Android platform wiring | Also run the relevant instrumented tests; the full UI command is in [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo). |
| Repository tooling or workflow configuration | Run relevant local tooling tests and check the PR's **Repository checks** result; ask the lead about runner setup failures. |

Use the checked-in Gradle wrapper. Windows commands and the coverage checks are in [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo). Record checks you could not run and the reason in the PR. A build alone does not establish that the feature works.

## 5. Open a pull request

On GitHub, choose **Pull requests → New pull request**, with **base: main** and **compare: your personal branch**. Open a draft if the work is still in progress.

Complete the PR template:

- Use a Conventional Commit title, such as `feat(profile): validate display names`.
- Explain the resulting behavior and reference the issue and relevant user-story IDs.
- Record test commands and results. Include screenshots for visible UI changes.
- Update affected Wiki guidance or diagrams when the behavior changes.
- Request review from the issue author and the relevant code owner when applicable.

For an issue assigned by another person, replace the template's `Closes #...` line with **`Refs #123`**, using the actual issue number. The repository automatically reopens issues closed by someone other than their original author. The author reviews the accepted result and closes the issue. Use a closing keyword only when you are the original issue author and intend the merge to close it.

Move the issue to **In Review** and add the PR link. The Project uses **Todo**, **Ready**, **Blocked**, **In Progress**, **In Review**, and **Done**. Dependency links record prerequisites; they do not enforce PR merge rules. Check readiness before starting a helper and keep blocked handoffs explicit.

## 6. Resolve blockers and request merging

The active `main` ruleset requires:

- A pull request and at least one approving review.
- Code-owner approval when an owned path changes. Workflow files and `CODEOWNERS` are owned by `@by-justin`.
- Resolved review conversations.
- An up-to-date branch and a successful **CI ready** check.

These are the normal contributor requirements. For a self-authored lead PR, @by-justin uses the existing review bypass only after every mandatory check succeeds on the final head. This exception does not provide an approving review and can also bypass checks, so successful verification must be confirmed first. Teammate PRs continue to require the normal review.

| GitHub reports | What to do |
| --- | --- |
| Branch is behind `main` | Fetch and merge `origin/main` using step 3, test the combined changes, then push. |
| Merge conflicts | Resolve them with the affected author, commit the resolution, test, and push. |
| A check failed | Open its logs, fix the reported problem, rerun the relevant local check, and push. Report runner or environment failures to the lead. |
| Checks are queued or running | Wait for completion. Self-hosted checks need an available runner. |
| Changes requested or a conversation is unresolved | Address the feedback, reply in the review thread, and request review again. |
| Approval was dismissed after a push | Request approval of the updated revision. |

`CI ready` requires all mandatory verification jobs to succeed: **Repository checks**, **Pre-commit checks**, **Android checks**, **Firebase contracts**, and **Android UI checks**. Use the checks listed on the PR to inspect its results. Post-merge APK and site publication have their own job results and must be checked separately.

New pushes update the same PR and trigger CI again. Repeat fixes and review until the updated revision passes. Do not disable checks, skip required tests, or remove assertions to make the PR mergeable.

When the work is approved and required checks pass, request merging from @by-justin. The lead uses **Create a merge commit** and keeps the personal branch. Merge commits preserve shared ancestry for later PRs from that branch. The repository allows merge commits only; squash and rebase merging are disabled.

After the merge, post the PR link and verification results in the issue and ask its original author to accept and close it. Move the Project item to **Done** after acceptance. Completion includes the behavior, verification, review, merged code, and affected documentation.

## 7. Synchronize after a merge

The PR author and other teammates update before continuing work:

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch part3/your-name
git merge origin/main
git push
```

Start with a clean working tree. If the merge reports conflicts, resolve them as in step 3. If updating local `main` with `--ff-only` fails, ask the lead to inspect it rather than resetting or force-pushing it.

Updating local `main` does not update your personal branch; the merge into your branch is necessary. Do not push directly to `main` or rewrite shared branch history. Start the next focused task after the previous PR is merged and your branch includes the latest `main`.
