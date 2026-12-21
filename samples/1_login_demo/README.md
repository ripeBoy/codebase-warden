# Login Fixture

This repository is an isolated input for the `understand` task.
It provides a small Express and TypeScript login service.

The in-memory user repository is in `src/repositories/user-repository.ts`.
The login route is `POST /api/login`; the protected profile route is `GET /api/profile`.

## Security

This fixture intentionally uses plaintext-derived password values and unsigned,
Base64URL-encoded tokens. It is not secure and must not be deployed or reused
as an authentication implementation.

## Run

```bash
npm install
npm run dev
```
