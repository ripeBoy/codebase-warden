# Security Policy

## Reporting a Vulnerability

Please do not report vulnerabilities in public issues. Contact the repository
maintainers privately through GitHub's security advisory feature, or use the
private contact channel published by the repository owner.

Include the affected version or commit, reproduction steps, impact, and any
suggested mitigation. Please allow maintainers reasonable time to investigate
and coordinate a fix before public disclosure.

## Deployment Notes

- Treat repositories opened by the agent as untrusted input.
- Review sandbox and policy settings before enabling writes or command execution.
- Set a strong `HITL_API_KEY`; do not expose the approval service to untrusted networks.
- Never commit API keys, approval tokens, local databases, or audit data.
- The repositories under `samples/` are test fixtures. In particular, the login
  fixture has intentionally insecure password and token handling and is not
  suitable for deployment.
