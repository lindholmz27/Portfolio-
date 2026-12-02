# pipeline

## Summary
A Claude Code skill that runs change requests through a plan → build → test agent loop.

## What it does
- Takes a single change request (e.g. `/pipeline fix the login redirect loop`) and carries it through three independent subagents: a planner, a builder, and a tester.
- Loops test failures back through the planner — which decides what to change — until the change passes or a retry limit is reached.
- Leaves a readable trail of every run's plan, code notes, and test reports on disk.

## How it's built
Three roles, each run as a separate Claude Code subagent with its own scoped context:

- **Planner** reads the request, a cached project profile, and the codebase; writes `plan.md`.
- **Builder** reads only the plan; writes the code changes and `build-notes.md`.
- **Tester** reads the request, plan, and `git diff` (never the builder's reasoning); writes `test-report.md`.

Hand-offs go through files, not pasted conversation, which keeps each subagent's prompt small and the context other roles see minimal. The orchestrator itself never commits, pushes, or merges; a human stays in control of the code.

## What I learned
- Splitting "explore, write, verify" across independent roles avoids an agent grading its own homework.
- Routing test failures back to the planner (rather than straight to the builder) catches cases where the plan itself — not just the code — was wrong.

## Status
Shipped and in use as a personal Claude Code skill.

## Links
- Repo: https://github.com/lindholmz27/claude-pipeline-skill
