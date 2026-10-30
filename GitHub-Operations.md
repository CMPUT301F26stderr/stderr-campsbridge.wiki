Use this reference for repository administration, baseline publication, and issue maintenance. [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) owns the contributor workflow; [Task development](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Task-Development) owns helper handoffs. Read live GitHub state before making changes; local exports and temporary files are not authoritative.

## Locations

| Resource | Location / identifier |
| --- | --- |
| Repository | `CMPUT301F26stderr/stderr-campsbridge`; SSH `git@github.com:CMPUT301F26stderr/stderr-campsbridge.git` |
| Wiki Git repository | `git@github.com:CMPUT301F26stderr/stderr-campsbridge.wiki.git`; branch `master` |
| Current tracker | [Project Part 3](https://github.com/orgs/CMPUT301F26stderr/projects/3); organization Project number `3`; node ID `PVT_kwDOE9SFmc4BouBr` |
| Earlier deliverables | [Project Part 2](https://github.com/orgs/CMPUT301F26stderr/projects/2) |
| Verification and publication | [CI workflow](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/workflows/ci.yml) |
| Installable build | [Beta APK](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/download/beta/app-debug.apk); [release details](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/tag/beta) |
| Review/check rules | [collab ruleset](https://github.com/CMPUT301F26stderr/stderr-campsbridge/rules/24857136), ID `24857136` |
| Main update restriction | [Branch protection](https://github.com/CMPUT301F26stderr/stderr-campsbridge/settings/branches): `main` push allowlist contains only `by-justin`, including administrators |

## Inspect before editing

These commands read current state without changing the checkout:

```bash
gh auth status
gh repo view CMPUT301F26stderr/stderr-campsbridge
gh project view 3 --owner CMPUT301F26stderr --format json
gh project field-list 3 --owner CMPUT301F26stderr --format json
gh project item-list 3 --owner CMPUT301F26stderr --limit 100 --format json
gh run list --repo CMPUT301F26stderr/stderr-campsbridge --workflow ci.yml --limit 5
```

Projects uses the current Projects API: use `gh project` or GraphQL `projectV2`, not the classic-project REST endpoints. Obtain field, option, and item IDs from the current Project rather than relying on a temporary manifest. Paginate when a result exceeds the requested limit.

Inspect the target issue or PR before editing it. Change only requested fields, preserve unrelated content and metadata, then read the result back. For multiline issue/PR bodies, write Markdown to a file and use `--body-file`; avoid shell interpolation of prose. Edit existing issues instead of recreating them and breaking links.

## Issue map and dependencies

| Plan identifiers | Issues |
| --- | --- |
| B0 through B9: feature baselines | [#25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25) through [#34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) |
| H01 through H13: helper implementations | [#35](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/35) through [#47](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/47) |
| H15 through H24: administration helpers | [#48](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/48) through [#57](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/57); H14 is retired |
| U1 through U6: UML packages | [#58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) through [#63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) |
| Q1/Q2: verification | [#64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [#65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) |
| D1 through D5: documentation | [#66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) through [#70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70) |
| S1/S2: sprint records | [#71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), [#72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72) |
| R1/R2: release preparation | [#73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73), [#74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74) |

Current assignees, dates, status, and dependencies belong to the issues and Project. The Project has All work, Code, UML, and Deliverables views. **Todo** is unstarted work, **Blocked** has an unmet prerequisite, **Ready** has its prerequisites and handoff available, **In Progress** is active work, **In Review** awaits acceptance, and **Done** is accepted work.

Native blocked-by relationships and Project status are separate. Read or update dependencies explicitly; a body link alone does not create a dependency, and GitHub does not enforce issue dependencies as PR merge rules. Accepting a baseline does not automatically make every helper Ready: its permitted file, runnable contract tests, production binding, and local example must also be available. Keep peer helpers independent.

Helper issues give a beginner-readable function contract, examples, direct file/test links, and Android Studio test steps. Assigned function work runs through Android Studio without factory or coverage-configuration changes. UML issues describe associations, multiplicity, navigability, lifecycle ownership, inheritance, and interface implementation using the lecture notation; avoid generic dashed uses-dependency arrows. Each issue owns its exact assignment.

## Main and merge policy

Only `by-justin` integrates PRs into `main`. Classic branch protection restricts updates to that account, including administrators, and forbids force pushes and deletion. The separate collab ruleset owns PR and check requirements. The `code_review` team, ID `20034844`, contains only `by-justin` and supplies the lead exception to collab. Organization ownership remains unchanged. Recheck branch protection, the collab ruleset, and team membership if permissions behave differently.

The former blanket update ruleset `25846677` is disabled. Its update prohibition required a ruleset bypass even for a reviewed, passing teammate PR; the allowlist permits the lead to merge those PRs normally without bypassing collab.

Normal contributor PRs require review, resolved conversations, an up-to-date branch, and **CI ready**. Repository settings and the collab ruleset allow **Create a merge commit** only; squash and rebase merging are disabled. Keep the long-lived `part3/<name>` branches after merging so later PRs preserve ancestry.

Configure each local clone to stop when a pull would require integrating diverged history:

```bash
git config --local pull.rebase false
git config --local pull.ff only
```

For a shared feature branch that has diverged from `main`, fetch and explicitly merge `origin/main`, resolve any conflicts, test, and push. These local pull settings preserve existing commits; GitHub creates the PR merge commit.

For a self-authored lead PR, GitHub cannot supply self-approval. After confirming every mandatory check succeeded on the exact head, the lead can use the configured exception:

```bash
gh pr merge PR_NUMBER --repo CMPUT301F26stderr/stderr-campsbridge --merge --admin --match-head-commit HEAD_SHA
```

Replace both placeholders with the reviewed PR number and full head SHA. `--admin` may bypass checks as well as review; it is not a substitute for verifying successful CI. Do not remove the team's review requirement to merge a lead PR, and do not force-push `main`.

Mandatory verification comprises Repository checks, Pre-commit checks, Android checks, Firebase contracts, Android UI checks, and the aggregate CI ready gate. Check the post-merge workflow separately: successful PR verification does not establish that APK/site publication succeeded.

When preparing later baselines, confirm the accepted main ancestry and review the complete PR diff. Include the intended baseline and necessary CI changes without unintentionally including later features. Coordinate checkout changes with anyone using the shared working directory.

## Shared implementation foundation

[PR #93](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/93) supplies shared repository/platform dependencies, common readers and controls, fixtures, and separate feature graph/factory contracts. It merged into `main` as `363586b216f2ff1a7ee3094edc3cc27c151cadd8`; the reviewed `part3/shared-foundation` branch is retained. All mandatory PR checks passed.

Start new implementation branches from accepted `main`. Booking, reservation readers/lists/actions, Inbox, notification settings and admin inspection still have explicit pending routes. Accepted helper implementations and the existing emulator isolation remain in place. The [Halfway plan](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Halfway-Plan) describes the feature assignments; their replacement Issues/Project breakdown remains to be published.

## B0 publication reference

[B0 PR #75](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/75) merged as `f00f9500c09fe4c150b516953a1095d2f0f2fa62`. Its application cutoff is `23a2fad615e3087a4e9d50c2284cc988e6466e8d`; PR head `5c8331ba17441e62bb8cfa602844a0f258ee84e2` adds the isolated emulator-runner script update. This identifies the accepted baseline when selecting later work. Consult the PR and live history for its contents and verification.

## B1 publication reference

[B1 PR #76](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/76) merged as `b9655fcb5679b9171bee050ca187d256e342e096`. Its application cutoff is `ee8845d`; reviewed PR head `09f163262fd3871b773625432d21f5e5956b1c80` adds the local H01/H02 example owners. [PR verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40322829991) passed every mandatory check. The separate handoffs retain unfinished parser bodies and initially failing tests; they must not merge until completed. Current publication and helper readiness belong to the live run/issues/Project.

## B2 publication reference

[B2 PR #77](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/77) merged as `5bcb027fb8d1f50bcaf9265dcd8726593b3e6694` from reviewed head `36d322c11ccb779be8d44cf4868e77124c4df34e`. It publishes campsite setup from application cutoff `53eb750` and the persistence cleanup. [PR verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40334607244) passed every mandatory check; the separate [configured Maps verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40334623755/job/121613418806) passed real SDK interactions. Lottery configuration, membership, draws and cancellation have explicit operation owners; initial removal authorization is separate from recorded cleanup processing. Rules preserve the permission contract and coordinated writes, dispatch operations explicitly and reuse relevant snapshots. The existing schema and public repository interfaces are unchanged.

Rules output, Kotlin integration output, the Firestore emulator log and evaluator reports are uploaded by the Firebase CI job. Expression-budget exhaustion fails verification even if an expected-denial assertion passed. H01/H04/H07 are integrated; H07 was accepted through PR #84. The completed H01/H04 handoff branches are removed. H02/H03 retain their published handoffs; H05/H06/H08 have separate handoffs based on accepted main after B3/B4. Each unfinished issue supplies its branch and current starting-test evidence. The ongoing lead development branch receives this accepted refactor separately; do not assume unrelated later baselines already contain it.

## B5 and B6 withdrawal and references

[PR #90](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/90) withdraws B6 merge `dfdc4ee3f4eebe9bb92335d9356bf53a1d917d91`, then B5 merge `7089dccd61eeaaa38a69ab5d736a24d854306439`. The restored tree matches accepted pre-B5 main `a130ba5192b415b9fef553fe695b2b140a6578dd`. B1–B4, completed H01/H04/H07, persistence rules, repository tooling and frozen prototypes remain accepted. The earlier B5/B6 verification records describe the withdrawn reference implementations and do not establish current delivery.

The earlier PRs #85/#86 are marked Withdrawn and link the rollback. GitHub rejects archiving an already merged pull request; those records remain historical.

Superseded verification of the retained reference implementations:

| Reference | Earlier PR verification | Earlier publication |
| --- | --- | --- |
| [B5 PR #85](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/85) | [Checks](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40596611302) | [APK/site](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40597911467) |
| [B6 PR #86](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/86) | [Checks](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40599108638) | [APK/site](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40600639323) |

Keep [`part3/b5`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/part3/b5) at `e93f6a08a11c80cdb588414379f8cd19f58b4538` and [`part3/b6`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/part3/b6) at `4618d6979d18b58ec8d72afe2cd37153da3e9850` as reference implementations. B5 is reopened and Ready for decomposition; B6 and dependent B7/B8/B9 are Blocked. H09/H10/H11 are Blocked, and their retained handoffs are reference material rather than branches to merge. Existing unrelated handoffs and teammate PRs remain active.

The revised B5/B6 implementation tasks and ownership are pending agreement. Start those branches from restored main and introduce selected work through new commits. Reverting keeps the original feature commits in ancestry; merging the unchanged reference branches cannot reintroduce them. Do not undo the withdrawal wholesale when integrating a smaller task.

## Updating the Wiki

Clone the separate Wiki Git repository, or pull an existing clean clone with `git pull --ff-only`. Edit only the relevant Markdown pages, inspect the diff, commit, and push `master`. If another editor pushes first, integrate their changes before retrying; do not overwrite their work.

The filename supplies the page title, so omit a duplicate top-level heading. Keep the custom `_Sidebar.md` and the [Team resources](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-and-Workflow) links current. Put schedules, team instructions, and design guidance in the Wiki; executable configuration stays in the application repository.
