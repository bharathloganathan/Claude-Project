---
description: Build the project and run the DocSync engine's sync command, then summarize the sync report. Requires explicit confirmation because sync writes documentation.
argument-hint: [--root <project-dir>] (defaults to the repository root)
---

Synchronize the generated documentation. Arguments: $ARGUMENTS

Use the `docsync-engine` skill for engine behavior, exit codes and safety rules.

1. Confirm with me first: `sync` WRITES the four generated documents and
   `docs/reports/sync-report.md`. Do not run it until I say yes.
2. Build: `mvn -q -DskipTests compile` (add `-o` if offline). Stop and report on build failure.
3. Run: `java -cp target/classes org.example.docsync.DocSyncCli sync --root <root>` using the
   root from the arguments, or the repository root if none was given.
4. Interpret the exit code: 0 = sync completed; 2 = usage error, invalid root, marker fault,
   unsupported construct, or write failure — report the message and which files were replaced,
   failed or not attempted.
5. Read `docs/reports/sync-report.md` and summarize per file: created, updated or unchanged.
6. Then run `verify` the same way and confirm it exits 0. Report any STALE result as a problem.
7. Show me `git status` and `git diff --stat` for the changed docs. Do NOT commit — committing
   needs my explicit authorization.
