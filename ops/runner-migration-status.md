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
- MIGRATED 2026-12-11 01:38Z (owner session, after Mokaab): ONE check runner
  `fast-mac-ci` (id 23, label `fast-ci`) under `ci-runner`, copied from the
  fast-ios runner (bin/externals symlinks made relative), system LaunchDaemon
  `/Library/LaunchDaemons/actions.runner.fast.fast-mac-ci.plist` (`UserName=ci-runner`,
  `runsvc.sh`). `fast-mac-android` (id 21) relabelled `fast-deploy` via API (name
  unchanged), job-started hook `~/.fast-deploy/runner-hooks/fast_deploy_job_guard.sh`.
  `fast-mac-ios` (id 22) removed. `FAST_RUNNER_LAYOUT=isolated` set.
- Verified 01:40Z: Security Secret Scans dispatch on `fast-mac-ci`, isolation probe
  passed in enforce mode (0 findings); QA diagnose on `fast-mac-android` with the
  hook run, success.
- Ready: done. Pending owner approval: delete `~/actions-runners/fast-ios` (~6 GB)
  and `~/actions-runners/fast-android/_work` (~14 GB, regenerates).
- Last updated: 2026-12-10

## Mokaab (amj14021/MokaabFlutter)

- Workflow changes merged: yes (MokaabFlutter PR 165, merge 38590153, 2026-12-10 18:23Z)
- Day-of commands ready: yes (2026-12-10, Arabic, Mokaab project files
  `workflow-review/2026-12-10-أوامر-يوم-نقل-المشغلات-مكعب.md`): ci-runner gets its own Flutter 3.50.0 in
  `/Users/ci-runner/flutter`; `mokaab-mac-android` stays on the owner account and is
  relabelled `mokaab-deploy` via API (no re-registration); `mokaab-mac-ci-3` and
  `mokaab-mac-ios` are re-registered under `ci-runner` as system LaunchDaemons (`UserName=ci-runner`,
  `runsvc.sh`); FAST can reuse the same service method
- Runners today: 3, all under the owner's macOS user (verified 2026-12-10):
  `mokaab-mac-android` and `mokaab-mac-ci-3` (label `mokaab-android`),
  `mokaab-mac-ios` (label `mokaab-ios`); folders `~/actions-runners/{mokaab-android,mokaab-ios,mokaab-ci-3}`
- MIGRATED 2026-12-11 01:30Z (session with owner, Mac restarted first):
  - `ci-runner` (UID 503, standard user) created; owner home `chmod 700`
    (verified: `ci-runner` gets Permission denied on the owner home).
  - `ci-runner` has its own Flutter 3.50.0 (ab2912035e) in `/Users/ci-runner/flutter`.
  - Owner request: FEWER runners. `mokaab-mac-ci-3` and `mokaab-mac-ios` removed;
    ONE check runner `mokaab-mac-ci` under `ci-runner` with both labels
    `mokaab-android,mokaab-ios` (system LaunchDaemon
    `/Library/LaunchDaemons/actions.runner.mokaab.mokaab-mac-ci.plist`,
    `UserName=ci-runner`, runs `runsvc.sh`; `.path` = ci-runner Flutter + /opt/homebrew + system).
  - `mokaab-mac-android` relabelled `mokaab-deploy` (owner account), job-started
    hook `~/.mokaab-deploy/runner-hooks/mokaab_deploy_job_guard.sh` (main + this repo only).
  - `MOKAAB_RUNNER_LAYOUT=isolated` set. First Main Quality Checks running on `mokaab-mac-ci`.
- Recommendation for FAST (owner wants less Mac load): 1 check runner under
  `ci-runner` instead of 2, plus `fast-deploy`. Reuse the LaunchDaemon method above.
  `ci-runner` already exists and the owner home is already 700: skip those steps.
- Ready: done (verification of check + deploy in progress)
- Last updated: 2026-12-11

## FAST Tokens (amj14021/FAST_Tokens)

- Verdict: deploy-only runner. It does not move to `ci-runner`.
  `fast-tokens-mac` (labels `fast-tokens-android`, `fast-tokens-ios`) runs only
  the two store publishers (Google Play internal, TestFlight internal), called
  from `deploy-mobile-internal.yml` on push to main or a manual start. There is
  no `pull_request` trigger, and Flutter analysis and tests run on GitHub-hosted
  Ubuntu. No server SSH keys are used; the jobs use store signing secrets, and
  the iOS job edits the owner's keychain list, so it needs the owner's account.
  This answers the open `fast-tokens-mac` question in the FAST section.
- Workflow changes merged: yes, [PR 9](https://github.com/amj14021/FAST_Tokens/pull/9)
  (78a8a1b): every self-hosted job and the release `validate` job run only for
  `refs/heads/main`, so a manual start on another branch never reaches the
  Mac; `scripts/ci/check_workflows.rb` enforces it
- Runners today: 1, `fast-tokens-mac`, owner's LaunchAgent, folder
  `~/actions-runners/fast-tokens`
- Runners after: same, unchanged (no re-registration, no relabel)
- Switch: none needed (no layout change)
- Needs on the day: nothing to move. `chmod 700` on the owner's home does not
  affect it (same user). Optional: the same job-started main-only hook as the
  other deploy runners. After the move, verify one main release run still
  publishes, and record it here.
- Ready: yes
- Last updated: 2026-12-10
