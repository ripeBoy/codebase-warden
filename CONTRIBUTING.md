# Contributing

Thanks for helping improve Codebase Warden. Contributions should preserve the
runtime's policy, sandbox, approval, and audit boundaries.

## Development Setup

- Node.js 22.19 or newer, npm, Git, and a POSIX environment (Linux, macOS, or WSL)
- Python 3.11 or newer only when changing or testing the HITL service

```bash
npm ci
npm --prefix samples/2_bug_fix/demo-app ci
npm run check
npm test
npm run build
```

For HITL changes:

```bash
python -m pip install -r hitl/requirements.txt
python -m pytest hitl
```

## Changes

- Keep changes focused and include tests for behavior changes.
- Do not weaken policy, sandbox, approval, or audit checks to make a test pass.
- Keep credentials, local databases, evaluation output, and generated build files out of commits.
- Update README or configuration documentation when behavior or supported options change.
- Use clear, descriptive commit messages. Run the checks above before opening a pull request.

## Pull Requests

Describe the motivation, user-visible behavior, and security implications.
Include the commands used to test the change and call out any known limitations.
