# Task Fixtures

These isolated repositories are used by the built-in tasks in `config/tasks.yaml`.
They are test inputs, not production applications.

| Path | Purpose |
| --- | --- |
| `1_login_demo` | Exercises repository reading and login-flow analysis. Its password and token implementations are intentionally insecure. |
| `2_bug_fix/demo-app` | Exercises test execution and a session-expiration fix. Its baseline tests include expected failures. |

Install the second fixture's dependencies before running the `fix_tests` task:

```bash
npm --prefix samples/2_bug_fix/demo-app ci
```
