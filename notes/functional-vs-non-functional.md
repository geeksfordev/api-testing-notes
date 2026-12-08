# Functional vs non-functional tests: a working reference

I keep this note because the same question comes up in almost every test planning session: does this check belong in the functional suite, or somewhere else? The rule I use is short. Functional tests ask whether the system does the right thing. Non-functional tests ask whether it does that thing well enough: fast enough, safely enough, reliably enough.

The table below is the version I point people to. The examples all use the same small orders API (`POST /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel`) so the difference between categories is easier to see.

## Test types at a glance

| Test type | Category | Question it answers | Example on the orders API | Common tools |
|---|---|---|---|---|
| Unit | Functional | Does this function return the right value? | `calculate_total()` applies a 10% coupon correctly | pytest, JUnit, Jest |
| Integration | Functional | Do two components work together? | Order service writes a row the payment service can read | pytest with a test DB, Testcontainers |
| API functional | Functional | Does the endpoint meet its contract? | `POST /orders` with an empty cart returns 422 | Postman, REST Assured, pytest + requests |
| Smoke | Functional | Is the build alive enough to test? | `GET /health` is 200 and one order can be created | curl script, a tagged subset of tests |
| Regression | Functional | Did a change break something that used to work? | Cancel still refunds after the tax refactor | The existing suite, rerun on every merge |
| End-to-end | Functional | Does the whole user journey work? | Browse, add to cart, pay, see confirmation | Playwright, Cypress, Selenium |
| User acceptance | Functional | Does it do what the business asked for? | Ops confirms cancelled orders show in their report | Manual sessions, checklists |
| Load | Non-functional | How does it behave under expected traffic? | 200 orders per second for 10 minutes, p95 under 300 ms | k6, JMeter, Locust |
| Stress | Non-functional | Where does it break, and how? | Ramp until errors start, then check it recovers | k6, Gatling |
| Security | Non-functional | Can it be misused? | User A cannot read user B's order by changing the ID | OWASP ZAP, Burp Suite |
| Reliability / soak | Non-functional | Does it stay healthy over time? | 12 hours of steady traffic with no memory growth | k6 long runs, monitoring dashboards |
| Usability | Non-functional | Can people use it without help? | New staff can cancel an order on the first try | Moderated sessions |

## How I decide where a check goes

I ask one question: if this check fails, is the system wrong, or just not good enough?

- "Cancel returned 200 but the order is still marked paid" means the system is wrong. That is functional.
- "Cancel worked but took four seconds" means it is not good enough. That is non-functional.

A second test I use: could a product owner write the expected result from the user story alone? If yes, it is almost always functional. If you need a number from an SLO, a threat model or a load profile, it is non-functional.

## One endpoint, both kinds of checks

For `POST /orders` the split looks like this.

Functional:

- Valid cart returns 201 with an order ID and the correct total.
- Empty cart returns 422 with a readable error.
- Out-of-stock item returns 409 and does not create a partial order.
- Coupon codes apply once, not per item.

Non-functional:

- p95 latency stays under 300 ms at expected peak.
- Duplicate submissions under load do not create two orders.
- An unauthenticated request gets 401, and a forged token gets 401 too.
- Error responses never include stack traces or SQL.

The duplicate-submission check is a good example of a grey area. The rule "one click, one order" is functional, but you only see it break under concurrency, so I run it with the load tools and file the bug as functional.

## Mix-ups I see in reviews

- **Timeouts inside functional tests.** Asserting `elapsed < 0.5s` in a functional test makes it flaky on slow CI runners. Move the timing check to the performance suite.
- **Calling everything an integration test.** If the test talks to a real database but only checks one function's output, it is closer to a unit test with a slow fixture.
- **Security as an afterthought.** Access-control checks (user A reading user B's data) are cheap to write as API tests and catch real bugs early. I keep a few in the functional suite as well as in the security scan.

## Further reading

For the full breakdown of each functional type, the step-by-step process, and examples beyond APIs, see [functional vs non-functional testing explained](https://keploy.io/blog/community/functional-testing-an-in-depth-overview). It also covers manual versus automated execution, which I don't go into here.

Related notes in this repo: `checking-api-after-refactor.md` covers what I rerun after a large refactor.
