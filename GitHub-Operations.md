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
| BK: booking | [BK #94](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/94) |
| NL: notification inspection | [NL #95](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/95) |
| RS: saved reservations, lists and actions | [RS #96](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/96) |
| IN: Inbox and settings | [IN #97](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/97) |
| AD: admin browse/inspection | [AD #98](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/98) |
| DOC: CRC/UML revision | [DOC #99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99) |
| B0 through B9: feature baselines | [#25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25) through [#34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) |
| H01 through H13: helper implementations | [#35](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/35) through [#47](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/47) |
| H15 through H24: administration helpers | [#48](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/48) through [#57](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/57); H14 is retired |
| U1 through U6: UML packages | [#58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) through [#63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) |
| Q1/Q2: verification | [#64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [#65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) |
| D1 through D5: documentation | [#66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) through [#70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70) |
| S1/S2: sprint records | [#71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), [#72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72) |
| R1/R2: release preparation | [#73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73), [#74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74) |

Use the live issues and Project for owners, dates and progress. All work shows active entries; Code filters `implementation`, UML filters `design`, and Deliverables excludes those two labels. Superseded tasks are archived.

Todo is unstarted work. Ready means the owner can begin; adding the prepared tests is the first step of a feature assignment. Blocked has an open prerequisite, In Progress means work has started, In Review means a PR/artifact awaits review, and Done means accepted work.

Native dependencies and Project status are separate. Update both when a blocker changes. Dependency links don't enforce PR merge rules.

H03 #37 and H08 #42 are the remaining small helper assignments. Feature owners handle their screens, controllers, graphs/factories and tests; Justin handles shared contracts/platform and central navigation. B5 through B9 and the later helper tasks are closed Not planned. Jixin's [#99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99) replaces the separate U2 through U5 revision tasks.

The two small helper tasks still use their named handoff branches. Feature assignments start from `main` and include their own test setup. Each issue gives its files, contract, examples, tests and acceptance criteria.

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

Start new feature branches from `main`. Booking, reservations, Inbox/settings and admin screens are still pending. Their assignments are [#94](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/94), [#95](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/95), [#96](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/96), [#97](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/97), [#98](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/98) and [#99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99). Each owner adds the prepared milestone tests first, then implements. See the [Halfway plan](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Halfway-Plan) for the schedule.

## B0 publication reference

[B0 PR #75](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/75) merged as `f00f9500c09fe4c150b516953a1095d2f0f2fa62`. Its application cutoff is `23a2fad615e3087a4e9d50c2284cc988e6466e8d`; PR head `5c8331ba17441e62bb8cfa602844a0f258ee84e2` adds the isolated emulator-runner script update. This identifies the accepted baseline when selecting later work. Consult the PR and live history for its contents and verification.

## B1 publication reference

[B1 PR #76](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/76) merged as `b9655fcb5679b9171bee050ca187d256e342e096`. Its application cutoff is `ee8845d`; reviewed PR head `09f163262fd3871b773625432d21f5e5956b1c80` adds the local H01/H02 example owners. [PR verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40322829991) passed every mandatory check. The separate handoffs retain unfinished parser bodies and initially failing tests; they must not merge until completed. Current publication and helper readiness belong to the live run/issues/Project.

## B2 publication reference

[B2 PR #77](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/77) merged as `5bcb027fb8d1f50bcaf9265dcd8726593b3e6694` from reviewed head `36d322c11ccb779be8d44cf4868e77124c4df34e`. It publishes campsite setup from application cutoff `53eb750` and the persistence cleanup. [PR verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40334607244) passed every mandatory check; the separate [configured Maps verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40334623755/job/121613418806) passed real SDK interactions. Lottery configuration, membership, draws and cancellation have explicit operation owners; initial removal authorization is separate from recorded cleanup processing. Rules preserve the permission contract and coordinated writes, dispatch operations explicitly and reuse relevant snapshots. The existing schema and public repository interfaces are unchanged.

Rules output, Kotlin integration output, the Firestore emulator log and evaluator reports are uploaded by the Firebase CI job. Expression-budget exhaustion fails verification even if an expected-denial assertion passed. H01/H04/H07 are integrated; H07 was accepted through PR #84. The completed H01/H04 handoff branches are removed. H02/H05/H06 are accepted through PRs #87–#89; H03/H08 retain their published handoffs. Each unfinished issue supplies its branch and current starting-test evidence. The ongoing lead development branch receives this accepted refactor separately; do not assume unrelated later baselines already contain it.

## B5 and B6 withdrawal and references

[PR #90](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/90) withdraws B6 merge `dfdc4ee3f4eebe9bb92335d9356bf53a1d917d91`, then B5 merge `7089dccd61eeaaa38a69ab5d736a24d854306439`. The restored tree matches accepted pre-B5 main `a130ba5192b415b9fef553fe695b2b140a6578dd`. B1–B4, completed H01/H04/H07, persistence rules, repository tooling and frozen prototypes remain accepted. The earlier B5/B6 verification records describe the withdrawn reference implementations and do not establish current delivery.

The earlier PRs #85/#86 are marked Withdrawn and link the rollback. GitHub rejects archiving an already merged pull request; those records remain historical.

Superseded verification of the retained reference implementations:

| Reference | Earlier PR verification | Earlier publication |
| --- | --- | --- |
| [B5 PR #85](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/85) | [Checks](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40596611302) | [APK/site](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40597911467) |
| [B6 PR #86](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/86) | [Checks](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40599108638) | [APK/site](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40600639323) |

Start the new feature assignments from current `main`. The earlier B5/B6 branches are retained for reference; don't merge them to complete a new task. B5 through B9 and H09 through H13/H15 through H24 are closed Not planned. H03/H08 remain active.

## Updating the Wiki

Clone the separate Wiki Git repository, or pull an existing clean clone with `git pull --ff-only`. Edit only the relevant Markdown pages, inspect the diff, commit, and push `master`. If another editor pushes first, integrate their changes before retrying; do not overwrite their work.

The filename supplies the page title, so omit a duplicate top-level heading. Keep the custom `_Sidebar.md` and the [Team resources](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-and-Workflow) links current. Put schedules, team instructions, and design guidance in the Wiki; executable configuration stays in the application repository.
