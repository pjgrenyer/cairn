# Haven Checkout Testing Rules

These rules apply to all Haven **checkout** repos. They will eventually move
back into the `haven-checkout` plugin in the marketplace; for now they live
here so the team can iterate on them in a real project.

## 1. Avoid mocking — prefer end-to-end

Default to real implementations in tests. Mocks should be the exception, not
the starting point.

- Run code paths end-to-end where you can — real domain logic, real parsing,
  real serialisation.
- A mock that imitates code you own is almost always wrong. Test the real code.
- If a mock is the easier path, ask whether the seam is in the wrong place
  before adding it.

## 2. Don't run Docker containers in tests

Tests must not require Docker, docker-compose, or any local containerised
service. They should run on a clean machine with only the language toolchain
installed.

- No DynamoDB Local in a container, no Localstack, no Postgres in a container.
- For services like DynamoDB, S3, SES, SQS, etc., **mock at the AWS SDK
  boundary** (e.g. `aws-sdk-client-mock` for v3 clients).
- For databases you own (e.g. Postgres in non-AWS contexts), the same
  principle: mock at the client/driver boundary, or substitute a pure
  in-memory implementation that lives behind the same interface as
  production.

## 3. Never mock HTTP clients — use nock

For any test that involves outbound HTTP, do **not** mock the HTTP client
(axios, fetch, an SDK wrapper, etc.). Use [`nock`](https://github.com/nock/nock)
to intercept real HTTP traffic at the network layer.

- The request shape, headers, query string, and body go through the client's
  real serialisation path — exactly as they would in production.
- Mocks of the client itself silently bypass that path and let bugs through.
- `nock` works for axios, native `fetch`, and any client that uses Node's
  `http` / `https` module under the hood.

This rule takes precedence over rule 2: AWS SDK calls that go over HTTP can be
intercepted with `nock` instead of `aws-sdk-client-mock` if doing so gives a
more realistic test, but never reach for an HTTP-client mock.

## How to apply

- Pure domain logic: test directly. No mocks, no I/O — that's not mocking,
  that's well-bounded code.
- AWS SDK calls (DynamoDB, S3, SES, SQS, ...): mock at the SDK boundary.
- Outbound HTTP to anything else: `nock`.
- Never mock `handleException` (per the global checkout logging guidelines —
  pass real errors through).
