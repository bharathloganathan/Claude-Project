---
description: Build the project and run the DocSync engine's verify command (read-only for docs), then interpret STALE and DRIFT findings.
argument-hint: [--root <project-dir>] (defaults to the repository root)
---

Verify that the generated documentation is up to date. Arguments: $ARGUMENTS

Use the `docsync-engine` skill for engine behavior, exit codes and safety rules. `verify` never
writes a document; it writes only `docs/reports/verify-report.md`. Never run `sync` from this
command.

1. Build: `mvn -q -DskipTests compile` (add `-o` if offline). Stop and report on build failure.
2. Run: `java -cp target/classes org.example.docsync.DocSyncCli verify --root <root>` using the
   root from the arguments, or the repository root if none was given.
3. Interpret the exit code:
   - `0` — every document up to date.
   - `1` — at least one STALE document. List each stale file and block id from
     `docs/reports/verify-report.md`, and recommend running `/sync-docs` (with my approval).
   - `2` — tool, usage or integrity failure (invalid root, missing file or block, marker fault,
     unsupported construct). Report the exact message; this is not STALE and sync will not fix it.
4. Report DRIFT findings separately: fields whose frontend rule (required, minLength, pattern)
   differs from the backend rule. DRIFT never changes the exit code and is informational.
5. Summarize: exit code and meaning, stale blocks, drift findings, and the recommended next action.
