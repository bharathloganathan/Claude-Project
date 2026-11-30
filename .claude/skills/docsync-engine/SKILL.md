---
name: docsync-engine
description: How to build and run the Documentation Sync engine (org.example.docsync) — the sync and verify CLI commands, exit codes, marker format, generated files, DRIFT semantics and safety rules. Use when running, testing or reasoning about documentation synchronization in this project.
---

# DocSync engine

The engine reads the project sources and generates four Markdown documents inside marked blocks,
and verifies that those blocks are still up to date. Java 17, JDK-only runtime, JUnit 5 tests.

## Build and run

```bash
mvn -q -DskipTests compile          # add -o to work offline
java -cp target/classes org.example.docsync.DocSyncCli sync   --root <project-dir>
java -cp target/classes org.example.docsync.DocSyncCli verify --root <project-dir>
```

`--root` is the base directory of every input and output. A relative `--root` is resolved against
the directory the command is started from; the engine reads and writes no other path relative to
the working directory. Prefer an absolute root.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | `sync` completed, or `verify` found every document up to date |
| 1 | `verify` found at least one STALE document |
| 2 | usage error, invalid root, marker fault, unsupported construct, missing expected file or block, or a write failure |

## Generated files

| File | Blocks | Source |
|---|---|---|
| `docs/api/endpoints.md` | `api-routes`, `api-errors` | `routes()` of `StudentApiServer` and `ErrorCode` |
| `docs/api/student-contract.md` | `contract-student-fields`, `contract-create-params` | the `Student` record and the create endpoint's form parameters |
| `docs/backend/student-service.md` | `service-methods`, `service-digest` | public methods of `StudentService` and a SHA-256 digest of its source |
| `docs/ui/student-ui.md` | `ui-controls`, `ui-rules`, `ui-field-mapping`, `ui-drift` | `form#student-form` in `index.html`, `validationRules` and the payload in `app.js`, rules of `validateStudentInput` |

`sync` writes `docs/reports/sync-report.md`; `verify` writes `docs/reports/verify-report.md`. Both
are deterministic: no timestamps, no absolute paths. A run that fails after the root is resolved
replaces its report with a FAILED report holding the message.

## Marker format

```
<!-- docsync:begin api-routes -->
...generated text...
<!-- docsync:end api-routes -->
```

- Each marker sits alone on its line. Block ids use lowercase letters, digits and hyphens and are
  unique across the four files.
- `sync` changes only text inside a block; manual text outside markers is kept byte for byte. It
  creates a missing file and appends a missing block after existing text. A second `sync` with no
  changes writes nothing (idempotent).
- A missing end marker, an unknown, duplicate or nested id, or a malformed marker line is an error
  (exit 2) and nothing is written. Manual text must not contain literal `docsync:begin` or
  `docsync:end`.
- `verify` never writes a document: missing file or block is exit 2; a block differing from the
  source is STALE (exit 1). Line endings are normalized before comparing; text outside blocks never
  matters.

## DRIFT

DRIFT = a field whose frontend rule (`required`, `minLength`, a pattern) differs from the backend
rule. Listed in `docs/ui/student-ui.md` and the verify report, printed as `verify: DRIFT ...`. It is
informational: not STALE, never changes the exit code. Message text, select options, `maxlength` and
input type are NOT drift.

## Unsupported constructs

The engine fails (exit 2) instead of guessing when a source is outside the supported shapes — for
example a route argument that is not a string literal, a validation rule written as a template
literal, or a backend rule that is not a supported idiom. Do not "fix" this by weakening the engine;
report it.

## Safety rules

- The CLI never starts a process and never uses Git: no commit, merge or push.
- Documents are replaced one at a time with an atomic move; replacement is not transactional across
  files. A failure lists which files were replaced, failed or not attempted.
- `verify` has no document writer. Never run `sync` as a substitute for `verify`, and never run
  `sync` without explicit human approval — it writes documentation.
- Path containment is by file name only: do not place links or junctions inside `docs/`.
