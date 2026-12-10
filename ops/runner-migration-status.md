# Mac runner migration status (FAST + Mokaab)

Shared coordination file for moving the Mac check runners to the standard
macOS user `ci-runner` and keeping one deploy-only runner per project on the
owner's account. Owner approved this coordination method on 2026-12-10.
Each project conversation edits only its own section, through a small PR.

## Agreed steps for the joint Mac session

1. Both sections below say **Ready: yes**.
2. Quiet-time check right before starting: no running or queued workflow
   runs in `amj14021/FastFlutter` and in the Mokaab repository.
3. The Mokaab conversation leads the single Mac session with the owner:
   create `ci-runner` once, then move both projects' runners.
4. After the move, each project verifies one test check and one test deploy
   and records the result in its section.
5. Rollback: re-register the runners on the owner's account as before and
   unset each project's runner-layout switch.

## FAST (amj14021/FastFlutter)

- Workflow changes merged: no (plan awaiting owner approval; Codex task not sent yet)
- Day-of commands ready: no (prepared after the workflow PR merges)
- Runners today: 2 seen in use, `fast-mac-android` (label `fast-android`) and
  `fast-mac-ios` (label `fast-ios`); owner mentioned 3, confirm on the day
- Runners after: 2 check runners under `ci-runner` (label `fast-ci`),
  1 deploy runner on the owner's account (label `fast-deploy`, main only)
- Switch: repository variable `FAST_RUNNER_LAYOUT=isolated` (unset = today's layout)
- Needs on the day: `chmod 700` on the owner's home (macOS default 750 lets
  `staff` members list it); no extra tools for `ci-runner` (FAST checks use
  only `/opt/homebrew`, git and python)
- Ready: no
- Last updated: 2026-12-10

## Mokaab (amj14021/MokaabFlutter)

- Workflow changes merged: yes (MokaabFlutter PR 165, merge 38590153, 2026-12-10 18:23Z)
- Day-of commands ready: draft (2026-12-10): ci-runner gets its own Flutter 3.50.0 in
  `/Users/ci-runner/flutter`; `mokaab-mac-android` stays on the owner account and is
  relabelled `mokaab-deploy` via API (no re-registration); `mokaab-mac-ci-3` and
  `mokaab-mac-ios` are re-registered under `ci-runner` as LaunchDaemons
- Runners today: 3, all under the owner's macOS user (verified 2026-12-10):
  `mokaab-mac-android` and `mokaab-mac-ci-3` (label `mokaab-android`),
  `mokaab-mac-ios` (label `mokaab-ios`); folders `~/actions-runners/{mokaab-android,mokaab-ios,mokaab-ci-3}`
- Runners after: 2 check runners under `ci-runner` (labels `mokaab-android`,
  `mokaab-ios`: PR checks and Main Quality Checks), 1 deploy runner on the
  owner's account (label `mokaab-deploy`, main only: production CD, web publish,
  owner-checkout sync, mobile store builds that need the keychain signing material)
- Switch: repository variable `MOKAAB_RUNNER_LAYOUT=isolated` (unset = today's layout)
- Check jobs fail on purpose if they can read the owner's deploy state
  (`scripts/ci/runner_isolation_check.sh`, active only when isolated)
- Needs on the day: `chmod 700` on the owner's home (shared step with FAST);
  inventory done (read-only): Flutter and the Android SDK live in the owner's home;
  Node, PostgreSQL 16, Python, Ruby and gh come from `/opt/homebrew` (usable as is).
  Mokaab checks build no apps, so `ci-runner` needs only its own Flutter. Mac has 6
  runners (3 Mokaab, 3 FAST incl. `fast-tokens-mac` for FAST_Tokens), all LaunchAgents
  of the owner; 44G free disk
- Day-of extra: job-started hook on the deploy runner that refuses jobs whose
  ref is not `refs/heads/main` (personal repos have no runner groups)
- Ready: no
- Last updated: 2026-12-10
