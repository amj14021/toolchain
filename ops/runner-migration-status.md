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

- Workflow changes merged: yes, [PR 143](https://github.com/amj14021/FastFlutter/pull/143)
  (860cf04) + test fix [PR 144](https://github.com/amj14021/FastFlutter/pull/144) (e628f69)
- Day-of commands ready: yes (draft, Arabic, in the FAST project files:
  `plans/2026-12-10-runner-isolation-dayof.ar.md`)
- Runners today: 2, `fast-mac-android` (label `fast-android`) and
  `fast-mac-ios` (label `fast-ios`), both on the owner's account
- Runners after: 2 check runners under `ci-runner` (`fast-ci-1`, `fast-ci-2`,
  label `fast-ci`), copied from the fast-ios runner files; `fast-mac-android`
  re-registered as `fast-deploy` (label `fast-deploy`, main only, job-started
  hook `~/.fast-deploy/runner-hooks/fast_deploy_job_guard.sh`)
- Switch: repository variable `FAST_RUNNER_LAYOUT=isolated` (unset = today's layout)
- Needs on the day: `chmod 700` on the owner's home; no Flutter for
  `ci-runner` (FAST checks use only `/opt/homebrew`, git and python). Share the
  ci-runner background-service method with Mokaab.
- Third "FAST" runner on the Mac: `fast-tokens-mac` serves the separate
  FAST_Tokens repository (not FastFlutter) and also runs as the owner's user,
  so its jobs can still read the owner's keys. Not covered by FAST's PRs.
  Decide on the day: stop it until FAST_Tokens gets its own isolation change,
  or move it under `ci-runner` if it only runs checks. Owner decision needed.
- Ready: yes (e628f69: checks, web, QA passed; backend deploy passed the guard via the QA exception)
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
