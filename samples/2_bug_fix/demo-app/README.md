# Session Policy Fixture

This isolated TypeScript repository is the input for the `fix_tests` task.
The task exercises test execution and session-expiration handling.

The baseline test suite includes expected failures in `tests/session-boundary.test.ts`.
Do not treat this fixture as a production authentication service.

## Run

```bash
npm ci
npm test
```
