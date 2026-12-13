---
name: session-organization
description: How to organize Claude Code cloud environments, orchestrator and sub-sessions, branches and shared files so parallel work stays clean. Use when planning or splitting work across sessions, spawning sub-sessions, naming branches or sessions, or reviewing an environment setup.
---

# Session Organization

Goal: parallel sessions that never collide, finish with one reviewable branch each, and cost little to start.

## Environments
- One environment per repository or purpose. Keep the general-purpose one for throwaway work.
- Name it after the repository. Never leave vague names.
- Setup script: only what the current stack needs. Dependency warm-ups for the live apps, nothing for retired stacks. Warm-up steps must never fail session start.
- Allow only the network hosts the work needs. Keys go in as saved credentials, never in variables or the script.
- Review the script whenever the stack changes. A stale script costs minutes and disk on every fresh container.
- Environments that run on the user's own computer are for work that needs that computer. Everything else runs in the cloud.

## Splitting work
- Split by file ownership, not by topic. Backend, web and docs rarely collide.
- Files that many sessions touch need one owner at a time: the spec, the changelog, database migrations, lock files, shared configuration.
- Database migrations: one session owns the next version numbers. Others ask for a number or wait. Two sessions picking the same number is the most common silent clash.
- Tasks that depend on each other run in order, not in parallel.
- Small or mechanical work stays inside the current session. Spawn a session only for work that produces its own branch.

## Orchestrator
- Thin. It plans, assigns, tracks and merges. It does not implement.
- For each child, hand over: goal, branch name, files it owns, files it must not touch, definition of done, how to report back.
- Children read the repository's project instructions and spec. Do not copy those rules into the prompt; point to them.
- Cheap mechanical work (builds, test runs, polling) goes to a cheap sub-agent that reports a short result: pass and fail counts and the first failure.
- Decisions, edits and git stay in the session that owns the branch.
- Merge in dependency order. Re-check shared files after each merge.

## Branches
- One session, one branch, one pull request.
- Descriptive names in real words: `feature/<what-it-does>`, `fix/<what-it-fixes>`, `docs/<topic>`.
- Never auto-generated names, even if a tool suggests one.
- Never push to the main line directly. Never rewrite history on a branch someone else owns.

## Commits and authorship
- Follow the repository's own rules for identity and attribution. If it says commits carry the owner's identity and no tool attribution, do exactly that.
- Check the configured identity before the first commit in a new clone.

## Housekeeping
- Title sessions by outcome, not by chat topic.
- Archive finished sessions. Idle ones waiting on a first task are noise.
- When a session ends, leave a one-line state: what is pushed, what is pending, what needs the user.
- Record durable decisions in the repository, not only in a session.

## Checklist before spawning a session
- [ ] It will produce its own branch
- [ ] File ownership is stated and does not overlap a running session
- [ ] Shared files and migration numbers are assigned
- [ ] Definition of done and report format are written down
- [ ] The environment matches the stack
