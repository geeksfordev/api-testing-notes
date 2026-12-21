# API testing notes

> Short notes I keep while learning how to test APIs properly: what to test, how to mock things, and which tools actually save time.

These are working notes, not a course. I update them when I learn something that changes how I test.

## What's in here

* [Postman alternatives I've tried](notes/postman-alternatives.md): what I tested when moving off Postman, and when each tool makes sense
* [API testing basics](notes/api-testing-basics.md): the types of API tests and what each one catches
* [Mocking dependencies](notes/mocking-dependencies.md): why mocks matter and the usual ways to create them
* [Turning real traffic into tests](notes/traffic-to-tests.md): the record-and-replay approach I use now
* [Tools I use](notes/tools-i-use.md): my current toolbox, with notes on when I reach for each one
* [Checking API behaviour after a refactor](notes/checking-api-after-refactor.md): how we proved a big refactor didn't change what clients see
* [Deployment strategies cheat sheet](notes/deployment-strategies-cheatsheet.md): recreate, rolling, blue-green, canary and shadow, and when each one goes wrong
* [Feature flag testing checklist](notes/feature-flag-testing-checklist.md): what I check before merging, testing and rolling out a change behind a flag

I also write longer posts on my [blog](https://geeksfordev.github.io/).

*Disclosure: I work at Keploy, one of the tools mentioned in these notes.*
