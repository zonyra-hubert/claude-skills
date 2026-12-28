---
name: debugging
description: Apply Agans' nine debugging rules and Zeller's scientific debugging from Why Programs Fail when a bug, crash, flaky test or unexplained behaviour needs finding and fixing.
---

# Debugging: find the cause, prove it, fix it once

Use this skill when code fails and the cause isn't obvious: a crash, a wrong result, a flaky test, a production incident, a performance cliff, or behaviour that "can't happen". It draws mainly on David J. Agans' *Debugging: The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems* and Andreas Zeller's *Why Programs Fail: A Guide to Systematic Debugging*, with support from Diomidis Spinellis' *Effective Debugging*, Hunt & Thomas's *The Pragmatic Programmer*, John Regehr's writing on test-case reduction, and Brendan Gregg's USE method. Every rule below is paraphrased so it can be applied directly.

The idea both main books share: **debugging is not guessing. It is a search, run like an experiment: reproduce the failure, observe what actually happens, form a hypothesis, test it, and narrow the space until the cause is proven. A fix you can't explain is not a fix.**

## When to use it

- A bug report, failing test, stack trace or incident needs a root cause.
- A fix was tried and the problem came back, or nobody knows why it went away.
- Intermittent or environment-specific failures ("only on CI", "only in production", "only on Tuesdays").
- Reviewing someone's debugging write-up or proposed fix.
- Not for: designing tests up front (use `testing-strategy`), or cleaning up code that works (use `refactoring` or `clean-code`).

## How to use it

1. **Write the failure down precisely.** Expected behaviour, actual behaviour, the exact input, environment and version. Vague failures produce vague searches.
2. **Reproduce it** (section 1, rule 2), ideally with one automated command.
3. **Observe before theorising** (rule 3): logs, debugger, traces, the actual data.
4. **Run the scientific loop** (section 2): hypothesis, prediction, experiment, conclusion, recorded each time.
5. **Narrow mechanically** when hypotheses run out (section 3): bisect history, inputs, configuration or code.
6. **Fix the cause, not the symptom**, then prove the fix by making the failure disappear and come back when the fix is removed (rule 9).
7. **Guard against recurrence** with a regression test and, where useful, an assertion. Report with the output format below.

---

## 1. Agans' nine rules

1. **Understand the system.** Read the manual, the docs, the spec and the code you're relying on before blaming it. Know what normal looks like and how the parts are meant to interact. Many "bugs" are a misunderstanding of how a library, protocol or chip actually behaves.
2. **Make it fail.** Find a way to trigger the failure on demand. Recreate the conditions rather than simulate them, because a simulation may hide the cause. Automate the trigger so you can repeat it cheaply. For intermittent bugs, find the conditions that raise the failure rate, and capture as much data as possible on every occurrence rather than waiting for a clean repro.
3. **Quit thinking and look.** Theories are cheap and often wrong; observation settles them. Add instrumentation, use the debugger, read the actual packets and rows. Look at the failure's details until you see the cause itself, not just a plausible spot. Be aware that instrumentation can change timing and hide the bug.
4. **Divide and conquer.** Narrow the search space by halves: find a point where things are still good and a point where they're bad, then check in between. Start at the symptom and work back upstream. Fix any obvious noise bugs you find along the way, since they can mask the real one.
5. **Change one thing at a time.** Isolate a single variable per experiment, and undo changes that made no difference. Compare a good case with a bad case and look at what differs: versions, logs, configuration, data.
6. **Keep an audit trail.** Write down what you did, in what order, and what happened, including details that seem irrelevant. Memory distorts sequence, and the clue is often in a correlation you only see on paper. Note the exact versions and settings.
7. **Check the plug.** Question your assumptions, starting with the obvious ones: is it plugged in, is this the build you think it is, is the config actually loaded, is the test even running? Check that your tools work too.
8. **Get a fresh view.** Explain the problem to someone else, even an inanimate listener; the act of explaining often reveals the gap. Ask an expert or a colleague, and report symptoms rather than your theory so you don't bias them.
9. **If you didn't fix it, it ain't fixed.** Confirm the fix by checking the failure is gone, then remove the fix and check it returns. Bugs that "went away" will come back. Fix the underlying cause and the process that let it in, not just the instance.

## 2. Scientific debugging (Zeller)

- **The chain from defect to failure.** A *defect* is wrong code. When executed it may create an *infection*: program state that differs from what was intended. Infections propagate through later state until one becomes a visible *failure*. Debugging means tracing a failure back through infected state to the defect that started it. Not every defect infects, and not every infection reaches the output, which is why bugs hide.
- **TRAFFIC**, Zeller's seven steps:
  - *Track* the problem in a tracker so it isn't lost.
  - *Reproduce* the failure.
  - *Automate* the test case and *simplify* it.
  - *Find* possible infection origins by following dependencies back from the failure.
  - *Focus* on the most likely origins first: known bugs, recently changed code, code that smells.
  - *Isolate* the infection chain by observing state and narrowing until you reach the defect.
  - *Correct* the defect, and verify the failure is gone.
- **The scientific method, explicitly.** State a hypothesis that explains all observations so far. Derive a prediction from it. Run an experiment that tests the prediction. If the prediction holds, refine the hypothesis; if not, reject it and form another. Repeat until the hypothesis names the cause and you can show it. Write each round down (a debugging logbook) so you don't retest rejected ideas.
- **Kinds of reasoning, from weakest to strongest evidence:** *deduction* from the code alone (static reasoning), *observation* of a single run, *induction* across many runs (which statements correlate with failure), and *experimentation* that changes something and watches the effect. Only experiments establish cause.
- **Simplify the failing input (delta debugging).** Systematically remove parts of the input, keeping the failure, until every remaining part is needed. The same idea isolates the difference between a passing and failing input, configuration or code version. A one-line repro is easier to understand than a megabyte one.
- **Follow dependencies backwards.** For a wrong value, ask which statements could have written it and which values they read: a backward slice. This bounds where the defect can be.
- **Assertions as automated observation.** Add checks for invariants and pre- and postconditions so infections are caught near their origin, not many steps later at the failure.
- **Cause is a difference.** A cause is something that, if altered, makes the failure go away. Proving cause needs two runs: one with it, one without.

## 3. Mechanical narrowing tools

- **Bisect history.** If it used to work, use `git bisect` (or the equivalent) with an automated pass/fail script to find the commit that introduced it.
- **Bisect inputs and configuration.** Halve the data set, the feature flags, the dependency versions, the environment differences between good and bad machines.
- **Bisect the code path.** Log or break at the midpoint of the execution; is the state already wrong there?
- **Reduce the test case** (Regehr, Zeller). Use or write a reducer that strips the failing input automatically while an "interesting" check still passes.
- **Diff good and bad.** Compare logs, traces, heap dumps or configurations from a passing and failing run; the cause usually hides in the difference.

## 4. Practical tactics (Spinellis, Hunt & Thomas, Gregg)

- **Start from the most informative evidence:** the full error message and stack trace, the first error in the log rather than the last, and the exact failing assertion.
- **Use the debugger properly:** conditional breakpoints, watchpoints on the corrupted variable, stepping backwards where reverse debugging is available.
- **Log with intent.** Add structured, temporary logging around the hypothesis under test; remove or downgrade it afterwards.
- **Rubber duck.** Explain the code line by line aloud; the point where you can't explain is suspect.
- **Don't assume, prove.** "That can't happen" means an assumption is wrong. Check it with an assertion.
- **Suspect your own code first.** The compiler, the OS and popular libraries are rarely at fault; your recent change usually is. But verify rather than dismiss when evidence points elsewhere.
- **For performance bugs, measure, don't guess.** Profile first. Gregg's USE method checks each resource for utilisation, saturation and errors before going deeper.
- **For concurrency bugs,** look for shared mutable state, missing synchronisation and ordering assumptions; stress, add jitter or use race detectors to raise the failure rate.
- **For "works on my machine",** list every difference between environments (versions, config, data, locale, time zone, permissions, hardware) and test them one at a time.

## 5. Symptom-to-first-move table

| Symptom | First move |
|---|---|
| Crash with stack trace | Read the whole trace; break at the top frame in your code; inspect the values there |
| Wrong output, no error | Find the first point where state is wrong; slice backwards from the bad value |
| Used to work | `git bisect` with an automated check |
| Intermittent / flaky | Log every occurrence; raise the failure rate (load, jitter, repetition); suspect time, order, races, shared state |
| Only in one environment | Diff environments; change one difference at a time |
| Large failing input | Reduce it automatically before reasoning about it |
| Slow, not wrong | Profile; check resource utilisation, saturation, errors |
| Fix didn't stick | Remove the fix and see whether the bug returns; if not, the fix wasn't the cause |
| Heisenbug (vanishes when observed) | Use lower-overhead observation: post-mortem dumps, ring-buffer logs, record and replay |

---

## Step-by-step method

1. Record the failure: expected vs actual, exact steps, input, versions, environment.
2. Check the plug: right build, right config, tests actually running, tools working.
3. Reproduce it, then automate the repro as a single command or a failing test.
4. Simplify the repro until every part is necessary.
5. Read the evidence: full error, first log anomaly, actual state at the failure point.
6. Form one hypothesis that explains all observations; write it and its prediction in the log.
7. Run one experiment that changes one thing; record the result; keep or reject the hypothesis.
8. When stuck, narrow mechanically: bisect history, input, config or code path; or explain it to someone.
9. Identify the defect and the infection chain from it to the failure.
10. Fix the cause. Show the failure disappears with the fix and returns without it.
11. Keep the repro as a regression test; add assertions where the infection could have been caught earlier.
12. Search for the same defect pattern elsewhere, and note what process let it in.

## Checklist

- [ ] The failure is stated precisely, with expected and actual behaviour.
- [ ] Obvious assumptions (build, config, environment, tools) were checked.
- [ ] The failure reproduces on demand, ideally automatically.
- [ ] The repro was simplified before deep analysis.
- [ ] Conclusions rest on observation or experiment, not on reasoning alone.
- [ ] Each experiment changed one thing, and its result was recorded.
- [ ] The cause explains every observed symptom, not just one.
- [ ] The fix targets the defect, not the place the symptom appears.
- [ ] Removing the fix brings the failure back; applying it removes the failure.
- [ ] A regression test now covers the case.
- [ ] Similar code was checked for the same defect.
- [ ] Temporary logging and debug changes were removed.

## Output format

While investigating, keep a running log:

```
Failure: <expected vs actual, exact repro, environment>
Repro: <command or test, and how reliably it fails>

Hypothesis 1: <cause>
  Prediction: <what we should see if true>
  Experiment: <one change or observation>
  Result: <observed> -> confirmed | rejected
Hypothesis 2: ...
```

When reporting the result:

```
Summary: <one sentence: what broke and why>
Root cause: <the defect, file and line, and the infection chain to the failure>
Evidence: <the experiment that proves cause: fails with X, passes without>
Fix: <change made, and why it addresses the cause>
Verification: <tests run; failure gone; returns when fix reverted>
Regression guard: <test or assertion added>
Follow-ups: <same pattern elsewhere; process or tooling gap>
```

When the cause is not yet found, say so plainly and give: what is ruled out, the current best hypothesis, and the next experiment.

## Common pitfalls

- Changing code on a hunch before the failure reproduces, then not knowing whether anything helped.
- Changing several things at once, so a success can't be attributed and a failure can't be undone.
- Stopping at the line where the symptom appears instead of tracing back to where the state first went wrong.
- Wrapping the symptom in a try/catch, null check or retry, and calling it fixed.
- Trusting memory instead of a written log, and re-running rejected experiments.
- Ignoring "impossible" evidence because it contradicts the favourite theory.
- Debugging the wrong build, stale cache or a config that never loaded.
- Telling a helper your theory instead of the symptoms, so they inherit your blind spot.
- Declaring victory when a flaky failure stops for a while, without proving the cause.
- Leaving debug logging, disabled checks or commented-out code behind after the fix.

## Sources

- David J. Agans, *Debugging: The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems*
- Andreas Zeller, *Why Programs Fail: A Guide to Systematic Debugging* (2nd edition)
- Andreas Zeller & Ralf Hildebrandt, *Simplifying and Isolating Failure-Inducing Input* (IEEE TSE, 2002)
- Diomidis Spinellis, *Effective Debugging: 66 Specific Ways to Debug Software and Systems*
- David Thomas & Andrew Hunt, *The Pragmatic Programmer* (debugging chapter, rubber ducking)
- John Regehr et al., *Test-Case Reduction for C Compiler Bugs* (PLDI 2012)
- Brendan Gregg, *Systems Performance* (the USE method)
