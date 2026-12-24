---
name: orchestrate
description: Implement an approved multi-stage plan with dependencies, resuming completed work and coordinating independent stages.
argument-hint: <path-to-plan>
disable-model-invocation: true
---

# Execute a staged plan

Read the supplied plan and applicable repository instructions. Extract stages, owned files, dependencies, acceptance criteria, and any decisions the user has reserved. An implementation request authorizes routine reversible choices within that plan; do not require another design approval for the same scope.

Inspect current state before dispatch. Classify each stage as complete, partial, or not started using code and verification evidence, not an old status label. Continue partial work and skip completed work.

Use available task tracking and subagents when independent work can run alongside useful local work. Assign non-overlapping file ownership and explicit acceptance criteria. Serialize stages that share files or depend on unfinished interfaces. Use the configured model and available agent types; when delegation is absent, execute locally in dependency order.

Choose the package manager and checks from the owning workspace's manifest, lockfile, and instructions. Select the configured checker before running it. A failure from `mypy`, for example, must remain a failure; do not run `mypy . || pyright` or switch linters after errors to obtain a successful exit.

For each stage, implement the required behavior, run relevant checks, and investigate failures. Run required repository gates on the integrated result. Repeat checks when a change or unresolved failure justifies it.

Update the plan's status when it is an authorized working document. Record actual verification evidence and remaining blockers; do not claim a completed stage on the basis of task status alone. Continue independent stages while resolving blockers. Ask only when an essential decision or authority is missing.
