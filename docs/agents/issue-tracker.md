# Issue tracker: Gitea

Issues and PRDs for this repo live in Gitea at `gitea.shcizo.se:2223/shcizo/slusk`.
Use the `gt` CLI (gitea/cli) for all operations. **Never `gh`** — there is no GitHub remote.
`gt` replaced `tea` on 2026-11-30; it follows `gh`'s conventions, not `tea`'s.

`gt` infers the repo from the `origin` remote when run inside the clone. Agents run
non-interactively: `gt` opens prompts or an editor when flags are omitted on a terminal,
so pass `--no-input` (a global flag) and give every value explicitly.

## Conventions

- **Create an issue**: `gt issue create --title "..." -F body.md -l bug -l Public`.
  Write multi-line bodies to a temp file and pass `-F`/`--body-file`; shell quoting of
  long markdown through `-b` is a reliable way to lose it. `-l` is repeatable and takes
  label *names*. `--dry-run` prints the exact API request without sending it.
- **Read an issue**: `gt issue view <n> --comments` (text). With `--json` the `comments`
  field is only a count and `--comments` cannot be combined with it — for structured
  comments use `gt issue comment list <n> --json body,author`.
- **List issues**: `gt issue list --state open --limit 200 --json number,title,labels,body,updated_at`,
  with `--label` (repeatable, all must match), `--assignee`, `--author`, `--milestone`
  as filters. **`--json` requires an explicit comma-separated field list**; a bare
  `--json` errors and prints the available ones. `number` is an integer; `labels` are
  objects (read `.name`). **Always pass `--limit`** — see the pagination trap below.
- **Comment**: `gt issue comment <n> -F file` or `-b "..."`.
- **Apply / remove labels**: `gt issue edit <n> --add-label X --remove-label Y`.
  Singular, repeatable, label names.
- **Close**: `gt issue close <n> -c "comment"` comments, then closes, in one call.

## Traps that have each cost a round

- **`gt issue list` stops at 30 rows by default (max 1000).** When it truncates it prints
  `more results available; use --page 2` to **stderr** and exits 0, so an agent that
  reads only stdout or the JSON sees a list that looks complete. (Under `tea` there was
  no notice at all: a triage session reported "30 open issues" and only found the other
  16 when an issue it had just labelled failed to appear.) Pass `--limit 200` (or
  higher than the backlog can plausibly be) on every `list`, and treat a result of
  exactly 30 as a truncation until proven otherwise. Label filters page independently,
  so a filtered list can surface issues the unfiltered one omits.
- **`gt pr create` uses the currently checked-out branch as the PR head** unless told
  otherwise. Always pass `-H <branch> -B main` explicitly, then verify with
  `gt pr view <n> --json number,head,base`.
- **`gt pr view --json` flattens `head` and `base` to plain branch-name strings**, as
  `gt pr list --json` does, where the REST API nests them as objects. The
  `d["head"]["ref"]` that every `gh`-shaped snippet uses raises `TypeError` here. Run
  `gt pr view <n> --json` (no fields) to list what is available.
- **`Closes #N` inside backticks does not auto-close the issue.** Gitea only parses the
  keyword in plain text. This is server behaviour and applies to any client.
- **A failed `gt pr merge` most likely means `main` moved.** Under `tea` this surfaced as
  a body-less 405 (`"failed to merge PR, is it still open?"`); the message `gt` prints in
  that case has not been observed. Check `mergeable` in
  `gt pr view <n> --json mergeable,state` first. Merge style is `--merge`, `--squash` or
  `--rebase`; a different style never helps when the cause is a moved `main`.

## Merging a PR deploys to the canary

`main` auto-tags and auto-deploys on `feat:` / `fix:` / breaking-change commits. There is
no staging step, so closing a ticket by merging puts the change on the maintainer's live
instance — see the deploy table in `CLAUDE.md` and verify in `testenv/` first. It does
*not* reach anyone else: `:latest` moves only when `promote.yml` is dispatched by hand.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as
feature requests; `/triage` reads this flag.)_

Gitea shares one number space across issues and PRs, so a bare `#42` may be either —
resolve with `gt pr view 42` and fall back to `gt issue view 42`.

## When a skill says "publish to the issue tracker"

Create a Gitea issue with `gt issue create`.

## When a skill says "fetch the relevant ticket"

Run `gt issue view <n> --comments`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

Gitea has no native sub-issue API equivalent to GitHub's, so both relationships are
represented in the issue bodies. Gitea does have issue dependencies, and `gt issue create`
/ `gt issue edit` set them with `--blocked-by` / `--blocking`, but `/wayfinder` reads only
the body line below — a dependency set natively is invisible to it.

- **Map**: an issue labelled `wayfinder:map` holding the Notes / Decisions-so-far / Fog
  body, plus a task list of its children.
- **Child ticket**: an issue whose body opens with `Part of #<map>`, added to the map's
  task list. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`).
  Once claimed, assigned to the driving dev.
- **Blocking**: a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is
  unblocked when every listed blocker is closed — check with
  `gt issue view <n> --json state` and read `state`.
- **Frontier query**: `gt issue list --state open --label wayfinder:task --limit 200 --json number,body,assignees ...`, scoped
  to the map's task list; drop any with an open blocker or an assignee; first in map
  order wins.
- **Claim**: `gt issue edit <n> --add-assignee shcizo` — the session's first write.
- **Resolve**: `gt issue close <n> -c "<answer>"`, then append a
  context pointer to the map's Decisions-so-far.

Anything `gt` cannot express is reachable through `gt api <path>` (authenticated raw request
against the Gitea API).
