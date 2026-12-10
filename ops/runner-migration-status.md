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

## Mokaab

- Workflow changes merged:
- Day-of commands ready:
- Runners today:
- Runners after:
- Ready: no
- Last updated:
