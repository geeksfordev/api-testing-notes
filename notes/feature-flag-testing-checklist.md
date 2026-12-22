# Feature flag testing checklist

A checklist I run for any change that ships behind a flag. Most items came from a bug that reached production because we only tested one side of the flag.

If you're new to [feature flags](https://keploy.io/blog/community/feature-flags), the short version: both code paths are deployed, and configuration decides which one each user gets. That means every flag doubles the number of behaviours you need to check.

## Before merging

- [ ] **Flag defaults to off.** If the flag service is unreachable, users get the old behaviour.
- [ ] **Flag name says what it does.** `checkout-new-tax-calc` beats `ff_2291`.
- [ ] **Owner and removal date are recorded** next to the flag definition.
- [ ] **No reused names.** A recycled flag name can switch on dead code that still reads it.
- [ ] **The flag is checked in one place,** not scattered across ten files.

## Tests

- [ ] **Run the test suite with the flag off.** This is the behaviour every existing user has today.
- [ ] **Run the test suite with the flag on.** Parametrise the suite or run it twice in CI.
- [ ] **API responses compared in both states.** For API changes I replay a set of recorded real requests twice, once per flag state, and diff the responses. Anything that changes with the flag off is a bug.
- [ ] **Switching mid-session works.** A user who starts a flow with the flag off and finishes with it on shouldn't hit an error.
- [ ] **Data written with the flag on can be read with it off.** Turning a flag off doesn't undo rows already written.

## Rolling out

- [ ] Internal users first.
- [ ] Then a small percentage of real users. This works a lot like [canary releases](https://keploy.io/blog/community/deployment-strategies), except the split happens in code instead of at the load balancer.
- [ ] Error rate, latency and one business metric compared between flag-on and flag-off users.
- [ ] Someone knows how to switch it off, and it's been tried once.

## After 100%

- [ ] Flag stays at 100% for a set period (I use two weeks).
- [ ] Flag check and old code path removed in a follow-up PR.
- [ ] Flag deleted from the flag service.
- [ ] Tests for the off state removed along with the code.

## Flags I've stopped using

- **Permanent "temporary" flags.** If it's been at 100% for three months, delete it.
- **Flags that change database schemas.** Schema changes need their own expand and contract plan. A flag can't toggle a column out of existence.
- **Nested flags.** Two flags checking each other gives four states and nobody tests all four.
