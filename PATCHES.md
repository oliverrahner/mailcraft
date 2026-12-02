# Fork patches

This is a fork of [ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft). This file lists
every change the fork carries on top of upstream, why it carries it, and where the change stands
upstream. The aim is to carry nothing for long: each change is offered upstream, and once
upstream has it, the fork drops its own copy.

This file exists only on the `local` branch and is never part of a pull request to upstream.

## Branches

| Branch | What it is | Rules |
|---|---|---|
| `main` | A mirror of `upstream/main`. | Never commit to it. Update it with `git pull` (it tracks `upstream`) and `git push origin main`. |
| `feat/<slug>`, `fix/<slug>` | One change, cut from `upstream/main`. | One concern per branch, following `AGENTS.md` (narrow, tested, `cargo xtask ci` green, a `CHANGELOG.md` line for anything a user notices). This is the branch the upstream PR comes from. |
| `local` | `upstream/main` plus this file plus every change still carried. | What gets built and run here. Rebased, never merged, onto `upstream/main`. |

## Workflow

1. **Before starting,** search upstream's issues and PRs for the topic. If an issue exists,
   comment on it (`AGENTS.md`: "Check, then claim"); if not, consider opening one first.
2. **Build the change** on `feat/<slug>` from a fresh `upstream/main`. Add a row to the table below
   (on `local`) right away, with status `local`.
3. **Carry it:** `git switch local && git cherry-pick <commits>`. A carried change is a single
   commit on `local` where possible, so it can be dropped cleanly.
4. **Offer it upstream:** push the branch to `origin` and open the PR against
   `ZIDAN44/mailcraft:main`. Set the status to `pr` and link the PR.
5. **Follow upstream:** `git fetch upstream && git switch local && git rebase upstream/main`. When
   upstream has merged a change, the rebase drops it (or skip it with `git rebase --skip`). Set
   the status to `merged` with the upstream version, then move the row to *Done* on the next
   tidy-up. `rerere` is on in this clone, so a conflict resolved once stays resolved.
6. **Rejected or abandoned upstream?** Set `kept`, with the reason, or `dropped`.

Upstream's rule *No agent attribution* applies to the commits and PRs in this fork as well.

### Statuses

- `local`: carried here, not yet offered upstream.
- `pr`: offered upstream, PR open.
- `merged`: in upstream; the carried copy is dropped at the next rebase.
- `kept`: upstream declined it, or it only makes sense here; carried for good, reason given.
- `dropped`: no longer carried, reason given.

## Carried changes

| ID | Change | Why | Status | Branch | Upstream |
|---|---|---|---|---|---|
| | *(none yet)* | | | | |

## Done

Changes that upstream now has, or that were dropped. Kept for the history.

| ID | Change | Outcome | Date |
|---|---|---|---|
| | *(none yet)* | | |

## Log

What happened, newest first. One line per event: date, ID, what changed.

- 2026-12-02: fork created from upstream `06c97998`; `local` branch and this file added.
