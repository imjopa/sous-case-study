# Sous: restaurant management system (case study)

Sous is a restaurant management system I'm building. The source code is private; this repository documents the architecture and the decisions behind it.

**Status:** in development. Authentication, roles, employees and business units are implemented in the API. The web app is in progress.

## Stack

| Layer | Technology |
|---|---|
| API | NestJS, TypeScript, Prisma, PostgreSQL |
| Web | Next.js, React, Tailwind CSS, shadcn/ui |
| Repository | Monorepo with pnpm |

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|httpOnly cookies| W[Next.js<br/>backend for frontend]
    W -->|JWT| A[NestJS API]
    A --> D[(PostgreSQL)]
```

The browser never handles tokens in JavaScript. The Next.js server keeps them in `httpOnly` cookies and talks to the API.

## Decisions and trade-offs

### Sessions
- Short-lived access tokens and rotating refresh tokens. Only a hash of the refresh token is stored.
- Reuse of an old refresh token revokes the session.
- **Trade-off:** concurrent requests can look like reuse, so the web server runs a single renewal at a time, with a short grace period.

### Authorization
- Routes are denied by default and opened by role.
- Access is also scoped by business unit, validated on every request.
- **Trade-off:** one extra database query per scoped request. Caching can wait until volume justifies it.

### Error contract
- Every error has the same shape: a stable code, a message and a request ID that links it to the server log.
- Submitted values are never echoed back or logged, so a malformed login request cannot leak part of a password.

### Sensitive data
- Personal identifiers are encrypted with AES-256-GCM.
- Exact-match search uses a separate HMAC blind index, so the data is never queried in plain text.

### Login protection
- Attempts are limited per account in the API and per IP address in the web server, covering both brute force and password spraying.
- **Trade-off:** counters live in memory, which only works with a single instance.

### Audit trail
- Relevant employee changes write a history event in the same database transaction. History is never edited.

## What's next

- Finish the web authentication flow and the employee screens
- Add continuous integration and end-to-end tests
- Move on to the next business modules
