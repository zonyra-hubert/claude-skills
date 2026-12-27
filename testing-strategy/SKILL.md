---
name: testing-strategy
description: Apply Beck's TDD, Khorikov's Unit Testing and Meszaros' xUnit Test Patterns when writing tests, reviewing a test suite, choosing what and how to test, or using mocks.
---

# Testing strategy: tests that catch bugs and survive refactoring

Use this skill when writing tests for new or existing code, doing test-driven development, reviewing a pull request's tests, deciding what to mock, untangling a slow or flaky suite, or planning the testing approach for a service. It draws mainly on Kent Beck's *Test-Driven Development: By Example*, Vladimir Khorikov's *Unit Testing Principles, Practices, and Patterns* and Gerard Meszaros' *xUnit Test Patterns*, with support from Freeman & Pryce's *Growing Object-Oriented Software, Guided by Tests*, Mike Cohn's test pyramid, Google's *Software Engineering at Google* and Martin Fowler's writing on test doubles. Every rule below is paraphrased so it can be applied directly.

The idea the three main books share: **a test is valuable when it fails for real defects, stays green through harmless refactoring, runs fast and reads like a specification. Everything else (coverage numbers, mock counts, test counts) is a proxy.**

## When to use it

- Writing tests for a feature, bug fix or legacy module.
- Practising TDD, or deciding whether to.
- Reviewing tests: are they checking the right thing, at the right level, in a readable way?
- A suite is slow, flaky, or breaks on every refactor.
- Choosing between mocks, fakes and real dependencies.
- Not for: restructuring production code itself (use `refactoring`), or general code style (use `clean-code`).

## How to use it

1. **Find the behaviour.** State, in domain terms, what the code must do for its callers. Tests target that, not the code's internal steps.
2. **Classify the code** (section 4): domain logic, controller/orchestration, trivial, or overcomplicated. This decides how much and what kind of testing it deserves.
3. **Pick the level.** Unit tests for domain logic and algorithms; a smaller number of integration tests for controllers and real out-of-process dependencies; a handful of end-to-end tests for the critical paths.
4. **Decide what to replace with doubles** (section 5). Default: keep real collaborators; double only what you don't control or can't run quickly.
5. **Write each test in the four-phase shape** (section 3) with a name that states the behaviour.
6. **Check it fails for the right reason.** Watch it go red before green, or break the code deliberately once.
7. **Report or apply** using the output format below.

---

## 1. Test-driven development (Beck)

- **The cycle.** Write a small failing test (red), make it pass in the quickest way possible (green), then clean up both test and code while keeping it green (refactor). Repeat in minutes, not hours.
- **Two rules underneath.** Write new production code only when a failing test calls for it, and remove duplication once the test passes. The second rule is where design happens.
- **Keep a test list.** Before starting, jot down the cases you can think of. Pick the next one that teaches you something and is easy to make pass. Add new ideas to the list instead of chasing them immediately.
- **Three ways to get to green.**
  - *Fake it*: return a constant, then generalise as more tests force you to.
  - *Triangulate*: add a second example that makes the fake impossible, so the real abstraction emerges.
  - *Obvious implementation*: if you know the answer, just write it; drop back to smaller steps the moment you get a surprise red.
- **Step size is a dial.** Take bigger steps when confident, tiny ones when lost. The skill is noticing which state you're in.
- **Assert first.** When stuck on a test, write the assertion line first, then work backwards to the setup it needs.
- **Tests are isolated.** Each test must run alone and in any order; no test depends on another's leftovers.
- **Courage, not certainty.** Beck frames TDD as a way to manage fear: a steady suite lets you make changes without anxiety. It doesn't prove correctness.
- **When TDD helps most.** Logic with clear inputs and outputs, bug fixes (first write a test that reproduces the bug), and code whose design you're unsure of. It helps least for exploratory spikes; throw the spike away and test-drive the real version.

## 2. What makes a good unit test (Khorikov)

- **The goal.** Testing exists to let a project grow steadily. A test that costs more to maintain than it saves is a liability, so fewer, more valuable tests beat many weak ones.
- **Four properties of a good test**, which trade off against each other:
  1. *Protection against regressions*: it exercises meaningful code and would catch a real bug.
  2. *Resistance to refactoring*: it doesn't fail when the internals change but behaviour doesn't. Failures of this kind (false positives) erode trust in the whole suite.
  3. *Fast feedback*: it runs quickly enough to run constantly.
  4. *Maintainability*: it's short, easy to read and needs little setup.
  Resistance to refactoring is close to non-negotiable; the real choice is how to balance the other three. End-to-end tests buy protection at the cost of speed; tiny tests of trivial code are fast but protect nothing.
- **Test observable behaviour, not implementation details.** Observable behaviour is what a client of the code uses to reach its goals: return values, resulting state it can see, and calls it relies on leaving the system. Private methods, intermediate steps and internal collaborator calls are implementation details. Asserting on them makes tests brittle.
- **A unit is a unit of behaviour, not a class.** The *classical* (Detroit) school treats a test as isolated from other tests, so real collaborators are fine and only shared state is replaced. The *London* (mockist) school isolates each class from its collaborators with mocks. Khorikov argues the classical view produces tests that survive refactoring better; GOOS (section 6) makes the case for the London style in outside-in design. Know which you are using and why.
- **Three styles of testing**, in order of preference:
  1. *Output-based*: feed input, check the return value. Highest quality, needs pure functions.
  2. *State-based*: act, then check the resulting state of the system or its collaborators.
  3. *Communication-based*: check calls made to doubles. Use only where the communication itself is the observable behaviour.
- **Coverage is a negative indicator.** Low coverage signals a problem; high coverage proves little. Don't set coverage as a target, because it rewards tests that execute code without checking it.

## 3. Test anatomy and readability (Meszaros, Khorikov, Beck)

- **Four-phase test.** Set up the fixture, exercise the system under test, verify the outcome, tear down. Khorikov's equivalent is arrange-act-assert. Keep the phases visible and in order.
- **One behaviour per test.** A test may have several assertions if they describe one outcome; it shouldn't walk through several acts. More than one act line usually means two tests.
- **Short act section.** If acting takes several calls, the API may be leaking an invariant the caller shouldn't have to maintain.
- **Name tests after behaviour,** in plain language a domain expert could read ("delivery with past date is rejected"), not after the method under test.
- **Tests as documentation.** A reader should learn what the code does from the tests alone. Hide irrelevant setup in well-named helpers; show the values that matter for this case.
- **Fixture strategies.** A fresh fixture per test is the safe default. Shared fixtures save time but couple tests together and cause order-dependent failures. Prefer small factory methods or test data builders over large setup methods that every test inherits.
- **No logic in tests.** Avoid loops, branches and computed expected values; a test with logic needs its own tests. Hard-code expected results; use parameterised tests for many similar cases.
- **Defect localisation.** A good failure message and narrow test point straight at the broken behaviour.

## 4. What to test, and at which level (Khorikov, Cohn, Google)

- **Sort code by two axes:** complexity or domain significance, and number of collaborators.
  - *Domain model and algorithms* (complex, few collaborators): unit test thoroughly. Best return on investment.
  - *Controllers / orchestration* (simple, many collaborators): cover with integration tests.
  - *Trivial code* (simple, few collaborators): usually don't test.
  - *Overcomplicated code* (complex and many collaborators): refactor first, splitting it into domain logic and a thin controller (the humble object idea), then test each part properly.
- **Functional core, imperative shell.** Push decisions into pure code that's easy to test by output; keep side effects in a thin outer layer covered by a few integration tests.
- **Test pyramid.** Many fast unit tests, fewer integration tests, very few end-to-end tests. The shape matters less than the reason: each step up costs speed and stability, so use higher levels only for what lower ones can't check.
- **Integration tests: happy path plus edge cases the unit tests can't reach.** Typically one test for the longest happy path through a controller, and one per edge case that unit tests can't cover.
- **Fail fast.** Code that validates early and throws on bad state reduces the number of integration tests needed.
- **Test sizes (Google).** Classify tests by resources, not by name: small (single process, no I/O), medium (single machine, local services), large (multiple machines). Small tests should dominate because they are fast and deterministic.

## 5. Test doubles and mocking (Meszaros, Khorikov, Fowler)

- **Vocabulary** (Meszaros). *Test double* is the umbrella term.
  - *Dummy*: passed in but never used.
  - *Stub*: returns canned answers to feed input into the system under test.
  - *Spy*: a stub that also records calls for later checking.
  - *Mock*: pre-programmed with expectations and checks the calls it receives.
  - *Fake*: a working but simplified implementation (an in-memory database).
- **Mocks check outgoing interactions; stubs supply incoming data.** Never assert on calls to a stub; that couples the test to implementation.
- **Mock only unmanaged out-of-process dependencies** (Khorikov). Dependencies other systems can see (an email gateway, a message bus, a third-party API) are part of observable behaviour, so mock them and verify the messages. Dependencies only your app touches (its own database) are implementation details; use the real thing in integration tests.
- **Mock at the edge, with types you own.** Wrap a third-party client in your own adapter and double the adapter, not the library.
- **Don't mock what you can construct.** Value objects and in-process collaborators should be real.
- **Verify the right count.** Check that the expected call happened and that no unexpected calls did, but don't over-specify argument details that don't matter.
- **Mockist vs classicist** (Fowler). Mockist tests drive interface design and isolate failures; classicist tests are less coupled to structure. Either works when applied consistently and with care about implementation coupling.

## 6. Growing design with tests (Freeman & Pryce)

- **Start with a walking skeleton:** the thinnest end-to-end slice that can be built, deployed and tested automatically.
- **Outside-in.** Begin each feature with a failing acceptance test, then test-drive the objects needed to pass it, using mocks to discover the roles neighbouring objects should play.
- **Listen to the tests.** When a test is painful to write (huge setup, many mocks, need to reach private state), treat the pain as feedback about the production design.

## 7. Test smells and their fixes (Meszaros)

| Smell | Symptom | Likely cause | Fix |
|---|---|---|---|
| Obscure test | Can't tell what's being checked | Irrelevant detail, mystery guest (data in an external file) | Builders, named helpers, show only relevant values |
| Fragile test | Breaks on harmless changes | Asserting implementation, overspecified mocks, shared fixture | Test observable behaviour; fresh fixture |
| Erratic (flaky) test | Passes and fails randomly | Shared state, time, randomness, concurrency, test order | Isolate; inject clock and randomness; await explicitly |
| Slow tests | Suite takes minutes; people stop running it | Real I/O in unit tests, heavy setup | Move logic to unit-testable core; fakes; parallelise |
| Assertion roulette | Failure doesn't say which check failed | Many unlabelled asserts | One behaviour per test; clear messages |
| Conditional test logic | `if` or loops in tests | Testing several cases at once | Separate or parameterised tests |
| Test code duplication | Same setup copy-pasted | No helpers | Extract creation methods and custom assertions |
| Test logic in production | Flags or hooks only tests use | Hard-to-test design | Inject dependencies; seams |
| Hard-to-test code | Needs elaborate harness | Tight coupling, hidden dependencies, static state | Refactor toward functional core and injected dependencies |

---

## Step-by-step method

1. Write down the behaviours to cover as a test list, in domain language.
2. Classify the code and pick a level for each behaviour.
3. Choose doubles: real collaborators by default; mocks only for unmanaged external systems; fakes for slow managed ones in unit tests where needed.
4. For each test: name it, arrange minimal fixture, act once, assert observable outcome.
5. See it fail for the expected reason. If writing new code, make it pass in a small step.
6. Refactor test and code. Remove duplication; extract builders.
7. For bugs: reproduce with a failing test first, then fix.
8. Run the whole suite; check speed and determinism. Fix flakiness immediately rather than retrying.

## Checklist

- [ ] Each test names one behaviour in plain language.
- [ ] Tests assert observable behaviour, not private methods or internal calls.
- [ ] Every test would fail if the behaviour broke (seen red at least once).
- [ ] A pure refactor of the internals would leave the tests green.
- [ ] Mocks are used only for unmanaged out-of-process dependencies; stubs are never asserted on.
- [ ] Arrange, act and assert are distinct; act is one line or close to it.
- [ ] No branches, loops or computed expected values in tests.
- [ ] Tests are independent of each other and of run order, time and randomness.
- [ ] Unit tests run in milliseconds; no network or real disk in them.
- [ ] Domain logic is unit tested; controllers have a few integration tests; critical paths have end-to-end coverage.
- [ ] Overcomplicated code is flagged for splitting rather than tested through heavy mocking.
- [ ] Coverage is used to find gaps, not as a target.

## Output format

When writing tests, give the code, then a short note:

```
Behaviours covered: <list>
Level and doubles: <unit/integration; what is real, what is doubled, why>
Not covered: <deliberately skipped, with reason>
```

When reviewing a suite or a PR's tests:

```
Summary: <one or two sentences on overall test value>

Findings (most severe first):
1. [High|Medium|Low] <test or file>: <problem>
   Principle: <e.g. resistance to refactoring; mock only unmanaged deps>
   Impact: <missed bugs, false alarms, slowness, unreadability>
   Fix: <concrete change, with a short code sketch if useful>

Gaps: <important behaviours with no test>
Suggested next test: <name>
```

When planning a strategy for a system, give a table of components with their category (domain, controller, trivial, overcomplicated), test level, doubles and the riskiest behaviours to cover first.

## Common pitfalls

- Testing that a method called another method, when the caller only cares about the result.
- Mocking the database the app owns, so tests pass while real queries are broken.
- One mock-heavy test per class, giving a suite that breaks on every refactor and catches few bugs.
- Chasing 100% coverage with tests that have no meaningful assertions.
- Writing all the tests after the code and never seeing them fail.
- Large shared setup that every test inherits, hiding what each test depends on.
- Retrying flaky tests instead of fixing their cause, until nobody trusts a red build.
- Testing private methods directly instead of through the public behaviour (or extracting them into a class with its own public API if they really matter).
- Putting most effort into slow end-to-end tests, then skipping the suite because it takes too long.
- Treating TDD as dogma: it's a tool for feedback and design, best used where its feedback loop is short.

## Sources

- Kent Beck, *Test-Driven Development: By Example*
- Vladimir Khorikov, *Unit Testing Principles, Practices, and Patterns*
- Gerard Meszaros, *xUnit Test Patterns: Refactoring Test Code*
- Steve Freeman & Nat Pryce, *Growing Object-Oriented Software, Guided by Tests*
- Mike Cohn, *Succeeding with Agile* (the test pyramid)
- Titus Winters, Tom Manshreck & Hyrum Wright, *Software Engineering at Google* (testing chapters and test sizes)
- Martin Fowler, *Mocks Aren't Stubs* (martinfowler.com)
