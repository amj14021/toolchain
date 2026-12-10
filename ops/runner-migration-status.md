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
- Day-of commands ready: yes (2026-12-10, Arabic, Mokaab project files
  `workflow-review/2026-12-10-أوامر-يوم-نقل-المشغلات-مكعب.md`): ci-runner gets its own Flutter 3.50.0 in
  `/Users/ci-runner/flutter`; `mokaab-mac-android` stays on the owner account and is
  relabelled `mokaab-deploy` via API (no re-registration); `mokaab-mac-ci-3` and
  `mokaab-mac-ios` are re-registered under `ci-runner` as system LaunchDaemons (`UserName=ci-runner`,
  `runsvc.sh`); FAST can reuse the same service method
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
- Ready: yes
- Last updated: 2026-12-10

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
