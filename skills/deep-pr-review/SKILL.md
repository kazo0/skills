---
name: deep-pr-review
description: Deep, evidence-backed review of one PR or a stack of PRs. Runs one independent strong-model reviewer per PR, builds and tests each head, re-verifies or reproduces every blocking finding against a base-branch control, then posts one review per PR with inline comments, PENDING by default. Use when asked for a "deep review", a review "with validation/repro", a review of a PR stack, or /deep-pr-review <PR | stack URL | PR list>.
---

# Deep PR review

The point: every finding that reaches the PR is labelled by the evidence behind it, and the blocking ones are proven.

Arguments: a PR number or URL, a list of PRs, or a stack URL (`…/stack/<id>`). Add `skip <PR>` to leave a PR out. Add `submit` to submit the reviews instead of leaving them pending. Add `model <name>` to change the reviewer model (default `fable`, or the strongest model available).

## 1. Pin the scope

Do these before any reviewing:
- **Find the PRs.** A stack id is not a PR number, so resolve it from the base chain: `gh pr list --json number,headRefName,baseRefName` gives head → base links. Tell the user the stack was inferred, and list the PRs and head SHAs being reviewed.
- **Fetch, and pin the review to each PR's own diff.** `git fetch origin`. Each PR's own diff is `git diff origin/<base>...origin/<head>`, not GitHub's file count.
- **Check that the stack is consistent.** For each layer, run `git merge-base --is-ancestor origin/<base> origin/<head>`.
  - A layer that doesn't contain its base is built on a stale copy of the stack.
  - Find its own commits with `git log`, or `git range-diff` against the old base.
  - Try `git rebase --onto` in a throwaway worktree to see whether it conflicts.
- **Find out what CI actually ran.** Run `gh pr checks <n>`, and say which pipelines were *skipped*. Read the log of a failing check before blaming the PR, and compare with an unrelated PR's checks.
- **Read the existing threads,** so the review doesn't repeat what's resolved: `gh pr view <n> --comments` and `gh api repos/<o>/<r>/pulls/<n>/comments`.
- **Make worktrees.** One detached worktree per PR head. On Windows, keep them on the repo's own drive: paths with a different drive or 8.3 short names (`C:\Users\ABCDEF~1`) break some tests, and those failures aren't the PR's fault.

## 2. Fan out: reviewers and ground truth in parallel

In one message, start one background `Agent` per PR (`model: fable`, or the strongest model available, unless told otherwise; `subagent_type: general-purpose`). Each brief must say:
- the PR URL and title, and that the base PR is out of scope;
- the worktree path, and the exact own-diff command;
- that the review is read-only (no pushes, no comments);
- to read the PR body and existing threads first;
- to apply the repo rules (AGENTS.md / CLAUDE.md) and any living spec for the area;
- the flow to trace end to end, and the risk areas for that kind of change (process lifecycle, trust boundaries, MSBuild conditions, public API, cancellation, races);
- that every finding must be verified in code, and that no speculation may be presented as fact;
- the output format:
  - ranked findings, each with severity (blocker / important / nit), `file:line` at the PR head, what is wrong, a concrete failure scenario and a fix;
  - a list of what was checked and found fine;
  - a one-line verdict.

While they run, build and test each head yourself as a background script (the relevant test projects, Release). When the same failure shows up on every layer, run it again on the base, or in a worktree on another drive, before calling it the PR's.

## 3. Verify before relaying

Reviewer output is a lead, not a fact. For every blocker and important finding:
- **Read the cited code** at the cited line. If it doesn't say what the reviewer claims, drop the finding or downgrade it.
- **Reproduce it when that's cheap:**
  - a restore or build command on the PR head, **and the same command on the base as a control**;
  - a scratch single-file program (`dotnet run file.cs`) in its own scratchpad folder, for runtime behaviour such as header serialization, `Dispose`/`HasExited`, or a timeout;
  - a grep of CI YAML to say whether a failure reaches CI or is local only.
- **Label each finding by its evidence:**
  - "reproduced" (with the command and the output);
  - "confirmed in code";
  - "read from <dependency> source, not reproduced".
  Never write "verified" for a finding that was only read.
- **Join cross-PR duplicates.** One root cause raised on two layers gets fixed on the lower one, and the higher one points to it.
- **Correct earlier claims out loud.** If a reviewer corrects a premise you gave it, tell the user.

If an `advisor` tool is available, call it once the findings are consolidated, before posting.

## 4. Act

- **Restacks** go only to branches the user owns or explicitly asked to restack. For each:
  - rebase in a fresh worktree, and resolve conflicts semantically: keep the intent of both sides, not the textual merge;
  - fix the compile breaks the rebase causes, such as renames from the base, and fold them into the commit that needs them;
  - build and run the tests;
  - `git push --force-with-lease=<branch>:<old-sha>`.
  Other people's branches: report what's needed, but don't push.
- **Re-fetch before posting.** Branches move during a long review. Re-anchor every comment on the *current* head, and drop findings that were fixed in the meantime (say so in the summary).
- **Write a findings file.** Its schema is in `post_review.py`. In it:
  - one summary per PR: a verdict, the blockers with their evidence, any cross-PR notes, and what was checked and found fine;
  - one comment per finding, at the line where the fix goes.
- **Post** with `post_review.py`, which sits in this skill's base directory: run `python <skill dir>/post_review.py <findings.json>` from inside the repo (`python3` on macOS).
  - The reviews are created **PENDING**, so only the user sees them until they submit them on GitHub.
  - Pass `--submit` only when the user asked to post or submit.
  - Lines outside the diff move to the review body automatically.
- **Clean up:** `git worktree remove --force` each worktree you made, then `git worktree prune`. Leave other sessions' worktrees alone.

## 5. Report to the user

- One table, with a row per PR: link to the review, number of inline comments, headline.
- Blockers first, with their evidence labels.
- Anything that needs a human or other hardware, such as a macOS or device run. Put a self-contained checklist for it in that PR's review body, so an agent on the other machine can work from `gh pr view <n> --comments` with no handoff.
- Make every PR number a hyperlink.
