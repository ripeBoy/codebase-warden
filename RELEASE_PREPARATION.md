# Open-Source Release Preparation Report

Date: 2026-12-21

## Summary

Repository documentation and contribution metadata were standardized, generated
evaluation/build output was removed, and a Windows path-formatting issue in
repository-read tools was corrected. The existing MIT license was retained.

The `samples/` repositories and `config/scripts/` remain because the built-in
tasks, offline runs, and automated tests depend on them. They are now described
as isolated fixtures rather than production code. The login fixture contains
intentionally insecure password and token handling and must not be deployed.

## Removed Files

- `.eval-runs/`: 77 generated files (523,667 bytes) across:
  - `2026-12-21T04-01-35-631Z-understand/`
  - `2026-12-21T04-01-35-631Z-fix_tests/`
  - `2026-12-21T04-01-35-631Z-debt_audit/`
- `dist/`: 45 compiled build files (296,741 bytes).
- `artifacts/eval_report.md`: generated evaluation report.
- `artifacts/eval_report.json`: generated evaluation report data.
- `data/platform.db`: local SQLite runtime ledger (49,152 bytes).
- `demos/reference/1_login_demo.login-flow.expected.md`: generated reference
  analysis containing sample-only credentials and implementation details.
- `samples/2_bug_fix/task_fix.json`: redundant standalone task input.
- `samples/2_bug_fix/task_understand.json`: redundant standalone task input.

In total, 128 generated or redundant files were removed. No production source
file or source-code snippet was deleted.

## Added Files

- `.github/workflows/ci.yml`: Node.js checks/build/tests on Ubuntu and Python
  HITL tests.
- `CHANGELOG.md`: initial version history entry for 2.0.0.
- `CONTRIBUTING.md`: setup, checks, and contribution expectations.
- `SECURITY.md`: private vulnerability reporting and deployment precautions.
- `RELEASE_PREPARATION.md`: this cleanup and verification report.

## Updated Files

- `README.md`: clarified setup and validation commands, runtime requirements,
  fixture security limitations, and contributor/security references.
- `.gitignore`: covers nested dependencies/build output, evaluation data,
  SQLite state, Python caches, credentials, logs, and editor files.
- `package.json`: replaced the internal-language description with a concise
  public-facing English package description.
- `config/tasks.yaml`: removed learner-directed wording from the built-in
  analysis task.
- `samples/README.md` and both fixture READMEs: removed tutorial-style
  explanations and documented their fixture-only scope and security limits.
- `src/tools/fs-read.ts`: normalized displayed repository-relative paths to
  `/` on every platform.

The npm dependency inventory showed all declared direct dependencies in use;
no package was removed. Credential and local-path scans found no actual
credentials or machine-specific absolute paths. The existing `LICENSE` is MIT,
matching `package.json`.

## Verification

- `npm run check`: passed.
- `npm run build`: passed.
- `npm run cli -- tools`: passed and listed all ten registered tools.
- `npm test` on Windows with Git on `PATH`: 117 of 121 tests passed. The four
  remaining failures require `/bin/sh` or Windows symlink privileges; the
  project documents POSIX as a runtime requirement and CI is configured for
  Ubuntu.
- `npm --prefix samples/2_bug_fix/demo-app test`: produced its intended
  baseline of 4 passing and 3 failing tests. The fixture is designed to contain
  a session-expiration defect for the `fix_tests` task.
- Python HITL tests could not be run because Python and a configured WSL
  distribution are unavailable in this environment.

## Release Follow-Up

This workspace does not contain a `.git` repository, so source-control status,
history, and remote publication settings could not be verified. Initialize or
attach the intended repository before publishing, run the added CI workflow in
Linux and Python environments, and configure a private vulnerability-reporting
channel for the repository.
