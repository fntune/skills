---
name: ts-strict
description: Migrate an existing TypeScript project to strict checking by correcting shared types and boundary validation.
disable-model-invocation: true
---

# Migrate TypeScript to strict checking

Inspect the owning workspace's TypeScript version, effective configuration, package scripts, project references, build graph, and installed linter. Preserve the existing package manager, linter, module resolution, and runtime choices unless their replacement is requested. Biome configuration is relevant only when Biome is used or requested.

## Baseline and shared corrections

Run the configured compiler with complete diagnostics and retain its exit status. Use `--pretty false` and the compiler's supported diagnostic output for counting when counts matter; the last output line is not an error count. Record the exact command/configuration and distinguish inherited overrides from effective flags.

Group failures by source: untyped external responses, weak query results, optional state, callback contracts, index access, or incorrect initialization. Correct the shared producer or boundary before patching callers. Validate external data with the project's existing schema tools. Use narrowing, generics, discriminated unions, and precise return types; do not mechanically replace every `any` with another loose shape.

Consult [audit categories](references/audit-categories.md) or [fix patterns](references/fix-patterns.md) for the matching failure only. Typed SQL is valid; do not require an ORM migration to obtain type safety. Drizzle/Zod-specific guidance applies only when those installed packages and versions match the project.

## Enable and verify

Enable strict flags in dependency order and fix their errors. Use `strict: true` as the maintained common policy; retain separately requested flags such as `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` because they are outside the strict family. Keep one shared configuration owner while preserving package-specific runtime requirements.

Do not loosen test types, exclude maintained source, disable a rule, or add `as any`, double casts, or non-null assertions to produce a passing check. A justified third-party declaration defect may need a narrow documented `@ts-expect-error`; verify the defect and its scope rather than suppressing an unexplained error.

Run the relevant package checks, dependency builds required for type resolution, and repository gates. Preserve compiler and linter failures. Add enforcement to the existing CI workflow when part of the requested migration. Do not require a commit or full build after every individual flag unless the repository's actual process requires it.

Report the enabled policy, corrected shared boundaries, exact verification, and remaining blockers. An already approved strict migration needs no repeat approval for routine enablement order.
