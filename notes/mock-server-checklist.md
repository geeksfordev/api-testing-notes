# Mock server checklist

A short checklist I run through before trusting a mock server in tests or CI. Each item comes from a bug that a passing test suite didn't catch.

## Setup

- [ ] **Base URL comes from config.** The app reads the API URL from an environment variable. No `localhost:3001` anywhere in application code.
- [ ] **Random or configurable port.** Fixed ports collide when tests run in parallel.
- [ ] **Mappings live in files under version control,** not inline strings copied between tests.
- [ ] **Each mapping has an owner** (team or person) noted in metadata or a README.

## Coverage

For every mocked endpoint:

- [ ] Success response with realistic data (copied or recorded from the real API, not invented)
- [ ] Empty result (`[]`, `null`, or 404, whatever the real API does)
- [ ] Validation error (4xx with the real error body shape)
- [ ] Server error (5xx)
- [ ] Rate limit (429 with `Retry-After`) if the real API has one
- [ ] Slow response longer than the client timeout
- [ ] Malformed or truncated body

## Matching

- [ ] Request matching is as loose as it can be while still meaningful (match on path and key fields, not the entire body), so adding a field to a request doesn't break every test.
- [ ] Unmatched requests fail loudly. In WireMock, check `/__admin/requests/unmatched` at the end of the run.

## Staying honest

- [ ] A scheduled job calls the real API (or sandbox) and diffs the response shape against the mock.
- [ ] Mocks are re-recorded on a schedule (monthly works for most third-party APIs).
- [ ] When a real-API test fails, the mock is updated in the same fix.
- [ ] If a mapping needs conditional logic or templating to behave correctly, consider testing against a real instance instead. A mock shouldn't become a second backend.

## Tools

| Need | Options |
|---|---|
| Serve from an OpenAPI spec | Prism |
| JSON mappings, JVM or Docker | WireMock, MockServer |
| Quick REST with state | json-server |
| Desktop GUI | Mockoon |
| Shared, hosted mock URL | Postman mock servers, Beeceptor |
| Record real traffic and replay as mocks | WireMock recorder, Keploy |

## Background

For the concepts behind this list (how matching works, mock server vs stub vs service virtualization, and a five-step guide to setting up a mock server), see [setting up a mock server](https://keploy.io/blog/community/mock-server).

Related notes in this repo: `checking-api-after-refactor.md`.
