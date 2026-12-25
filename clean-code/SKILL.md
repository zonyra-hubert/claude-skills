---
name: clean-code
description: Apply clean-code principles from Martin, Ousterhout, and Hunt & Thomas when writing, reviewing or restructuring code so it stays readable, simple and easy to change.
---

# Clean Code: writing and reviewing readable, changeable code

Use this skill when writing new code, reviewing a pull request, judging whether a module is well designed, or advising on naming, functions, comments, error handling and structure. It draws on Robert C. Martin's *Clean Code*, John Ousterhout's *A Philosophy of Software Design* and Hunt & Thomas's *The Pragmatic Programmer*, with support from McConnell's *Code Complete*, Kernighan & Pike's *The Practice of Programming* and Kent Beck's rules of simple design. Every rule below is paraphrased so it can be applied directly.

The sources mostly agree, and where they disagree this skill says so. The single idea they share: **code is read far more often than it is written, so optimise for the next person who has to understand and change it.**

## How to use it

1. **Establish context first.** What language and idioms apply? Is this a prototype, a library, a hot path or long-lived business logic? Who will maintain it? What conventions does the existing codebase already follow? Local consistency usually beats any rule here.
2. **Pick a mode:**
   - *Writing code* → design the interface first (section 2), then apply the naming, function and error rules, then run the checklist.
   - *Reviewing code* → run the checklist and report findings by severity (see Output format).
   - *Design question* ("is this module too big / too shallow?") → use sections 1 and 2.
3. **Stay concrete.** Every finding names the line or symbol, the principle, why it costs the reader, and a specific rewrite. Don't stop at "make this cleaner."
4. **Respect the cost of change.** Suggest the smallest edit that removes the problem. Don't rewrite working code for taste, and keep behaviour changes separate from cleanups.

---

## 1. The core idea: complexity is the enemy (Ousterhout)

- **Complexity** is anything about the code's structure that makes it hard to understand or modify. It shows up as three symptoms:
  - *Change amplification*: one simple change needs edits in many places.
  - *Cognitive load*: the reader must hold a lot in their head to make a change safely.
  - *Unknown unknowns*: it isn't obvious what you need to know or touch. This is the worst of the three.
- Complexity has two causes: **dependencies** (code that can't be understood or changed in isolation) and **obscurity** (important information that isn't obvious).
- Complexity is **incremental**. No single shortcut ruins a codebase; hundreds of small ones do. So small choices matter.
- **Strategic over tactical programming.** A tactical programmer aims to get the feature working as fast as possible. A strategic one treats working code as the minimum and invests a little extra (roughly 10–20% of effort) in good design on every change. The "tactical tornado" who ships fast and leaves a mess is not productive over time.

## 2. Modules and interfaces (Ousterhout, Hunt & Thomas)

- **Deep modules.** The best modules hide a lot of functionality behind a small, simple interface. A shallow module (an interface nearly as complex as its implementation) adds cost without hiding much. Judge a class or function by how much it saves its callers from knowing.
- **Information hiding.** Each module should encapsulate design decisions (data formats, algorithms, protocols) so they can change without rippling outward. Watch for *information leakage*: the same knowledge baked into two modules.
- **Avoid temporal decomposition.** Don't split code by the order things happen (read, then parse, then write) if the same knowledge ends up spread across steps. Split by what knowledge each piece owns.
- **Somewhat general-purpose interfaces.** Design the interface to be a little more general than today's single use; it is usually simpler and deeper. Keep the implementation focused on current needs.
- **Pull complexity downward.** When complexity is unavoidable, it is better for the module's implementer to absorb it than to push it onto every caller via extra parameters or configuration.
- **Different layer, different abstraction.** Pass-through methods and pass-through variables that just forward to the next layer are a sign the layering is wrong.
- **Define errors out of existence.** Where possible, design the semantics so the error case cannot arise (for example, deleting something already absent simply succeeds), instead of making every caller handle an exception.
- **Design it twice.** Before committing to an interface, sketch at least one radically different alternative and compare.
- **Orthogonality (Hunt & Thomas).** Components should be independent: changing one should not force changes in others. Orthogonal systems are easier to test, reuse and reason about.
- **Decoupling and the Law of Demeter.** A unit should talk to its immediate collaborators, not reach through chains of objects (`a.getB().getC().doThing()`). Tell objects what to do rather than asking for their internals and deciding for them.

## 3. Pragmatic principles (Hunt & Thomas)

- **Easier to change (ETC).** The underlying value behind most design rules: good design is design that is easier to change. When unsure between two options, pick the one that keeps future change cheaper.
- **DRY: don't repeat yourself.** Every piece of *knowledge* should have one authoritative representation. DRY is about duplicated knowledge and intent, not identical-looking text: two snippets that look alike but would change for different reasons are not duplication, and merging them creates coupling.
- **Reversibility.** Avoid decisions that are hard to undo; hide vendors, databases and frameworks behind seams you control.
- **Tracer bullets.** Build a thin, working end-to-end slice early, then fill it in. It exposes integration problems while they are cheap.
- **Don't program by coincidence.** Know why the code works. If it works only because of an accident you don't understand, it will break when that accident changes.
- **Broken windows.** Fix small messes (bad names, dead code, ignored warnings) when you see them, or at least flag them. Visible neglect invites more neglect.
- **Crash early; use assertions.** A program that detects an impossible state should fail loudly near the cause rather than carry on and corrupt data.
- **Finish what you start.** The code that acquires a resource (file, lock, connection) should release it, ideally via the language's scoped construct.

## 4. Names (Martin, McConnell, Kernighan & Pike)

- Names should **reveal intent**: what it is, why it exists, how it's used. If a name needs a comment to explain it, rename it.
- Use **pronounceable, searchable** names. Single letters only for tiny scopes (loop indices, lambdas).
- **Name length tracks scope.** Short names for short-lived locals; longer, precise names for widely used functions, classes and globals.
- Avoid **disinformation**: don't call something `list` if it's a set, or `getX` if it does expensive work or has side effects.
- Make **meaningful distinctions**. `data`, `info`, `manager`, `processor`, `doStuff` and number suffixes (`user2`) tell the reader nothing.
- **Classes and types are nouns; functions are verbs** or verb phrases. Booleans read as predicates (`isActive`, `hasAccess`).
- **One word per concept.** Don't mix `fetch`, `retrieve` and `get` for the same idea across a codebase; use the domain's own vocabulary.
- Ousterhout adds: if you struggle to find a precise name, the thing itself may be poorly defined. Treat naming difficulty as a design signal.

## 5. Functions (Martin, Ousterhout, Beck)

- **Do one thing at one level of abstraction.** Don't mix high-level policy with low-level detail in the same function. Read top-down: high-level steps first, details in helpers below.
- **Keep them short enough to grasp**, but this is where the sources diverge:
  - Martin favours very small functions and extracting aggressively.
  - Ousterhout warns that splitting a function into many tiny shallow pieces can *increase* complexity: the reader has to jump around and keep the pieces in mind together. Split when the piece is a coherent abstraction that can be understood on its own; keep code together when the pieces are tightly entangled.
  - **Rule to apply:** extract when it gives a named, self-contained idea and simplifies the caller. Don't extract just to hit a line count.
- **Few arguments.** Zero to two is easy; three needs a reason; more suggests a missing object or an over-broad function. Avoid boolean flag arguments that make one function do two things; split it or use an enum.
- **No hidden side effects.** A function named `checkPassword` shouldn't also start a session.
- **Command-query separation.** A function should either change state or return information, not both, unless the language idiom says otherwise.
- **Beck's rules of simple design**, in priority order: passes the tests; reveals intention; has no duplication; has the fewest elements. Remove anything that serves none of these.

## 6. Comments and documentation (Martin, Ousterhout)

The sources disagree in emphasis here too:
- Martin treats most comments as a failure to express intent in code, and prefers renaming and extracting.
- Ousterhout argues comments are essential for anything the code cannot say: the *why*, the abstraction a module provides, units, invariants, and the non-obvious.

**Rule to apply:**
- Don't write comments that restate the code (`i++ // increment i`). Fix unclear code before commenting it.
- Do write **interface comments** on every non-trivial public module, class and function: what it does, what callers must know, parameters, return values, side effects, errors. Ideally write them *before* the implementation; if it's hard to describe simply, the design may be wrong.
- Do write comments for **why**: rationale, rejected alternatives, workarounds for external bugs, performance trade-offs, surprising constraints.
- Delete **commented-out code** and stale comments; version control remembers. A wrong comment is worse than none.
- TODOs carry an owner or ticket reference, or they never get done.

## 7. Error handling (Martin, Hunt & Thomas, Ousterhout)

- Prefer **exceptions or result types** (per language idiom) over magic return codes that callers can silently ignore.
- **Don't swallow errors.** An empty catch block or a logged-and-ignored failure hides bugs. Handle, translate with context, or propagate.
- Add **context** when rethrowing: what was being attempted, with what input.
- **Don't return or pass null** where you can avoid it; use empty collections, optional types or a well-defined default.
- Keep error-handling code from burying the main logic; separate the happy path from the handling.
- Reduce the number of places exceptions must be handled: define errors out of existence, mask low-level errors inside a module where it can recover, and aggregate handling at one level higher up.
- Validate at **boundaries** (user input, network, files); trust internal invariants and assert them.

## 8. Structure, formatting and tests (Martin, McConnell, Kernighan & Pike)

- **Follow the codebase's formatter and style guide.** Automate it; formatting arguments in review are waste.
- **Vertical order tells a story**: related code close together, callers above callees, declarations near first use.
- **Keep variables in the smallest scope** and live for the shortest span. Avoid shared mutable state and globals.
- **Replace magic numbers and strings** with named constants or enums.
- **Classes should be small and cohesive**, with a single reason to change (single responsibility). Ousterhout's caveat applies: don't fragment so far that each class is shallow.
- **Prefer clarity over cleverness.** Write the straightforward version first; optimise only after measuring.
- **Clean tests matter as much as clean code**: readable, one concept per test, fast, independent, repeatable and named for the behaviour they check. Tests are what make cleanup safe.
- **Leave the code a little better than you found it**, within the scope of the change.

---

## Step-by-step method for writing code

1. **Clarify the job.** State in one sentence what the unit must do and for whom. If you can't, the design isn't ready.
2. **Design the interface first.** Write the signature and interface comment. Ask: is this deep? What does it hide? Could the caller's life be simpler? Sketch one alternative.
3. **Write the simplest version that works**, with intent-revealing names, following local conventions.
4. **Handle errors deliberately**: define away what you can, validate at boundaries, propagate with context.
5. **Add or update tests** for the behaviour, including edge cases.
6. **Clean up**: remove duplication of knowledge, rename unclear symbols, extract coherent helpers, delete dead code and redundant comments, add *why* comments.
7. **Run the checklist** and re-read the change as a stranger would.

## Step-by-step method for reviewing code

1. Read the description and tests first to learn the intent.
2. Read the public interfaces before implementations: are they deep, minimal and well named?
3. Walk the main path, then the error paths.
4. Look for the three complexity symptoms: change amplification, cognitive load, unknown unknowns.
5. Note findings with severity; separate must-fix from suggestions and from personal taste.
6. Pick the few changes with the most leverage.

---

## Checklist

- [ ] **Intent:** Can a newcomer tell what each unit does and why from names and interface comments alone?
- [ ] **Depth:** Do modules hide meaningful complexity behind small interfaces? Any shallow wrappers or pass-through layers?
- [ ] **Information hiding:** Is each design decision owned by one place? Any leaked knowledge or duplicated formats?
- [ ] **DRY:** Is each piece of knowledge represented once, without merging code that changes for different reasons?
- [ ] **Coupling:** Can components change independently? Any reach-through chains or shared mutable state?
- [ ] **Names:** Precise, consistent, scope-appropriate, no disinformation or noise words.
- [ ] **Functions:** One job, one level of abstraction, few arguments, no flag arguments, no hidden side effects.
- [ ] **Comments:** No restating of code; interface comments present; *why* explained; no commented-out code or stale notes.
- [ ] **Errors:** None swallowed; context added; null avoided; impossible states asserted; boundaries validated.
- [ ] **Resources:** Acquired and released in the same scope.
- [ ] **Simplicity:** Nothing speculative; no clever tricks without need; magic values named.
- [ ] **Consistency:** Matches the codebase's style, idioms and vocabulary; formatter applied.
- [ ] **Tests:** Behaviour covered, readable, independent, fast; cleanup is safe to make.
- [ ] **Scope:** Refactors separated from behaviour changes; the diff is reviewable.

## Output format for reviews

Group findings by severity:
- **Critical**: likely bug, data loss, swallowed error, resource leak or security risk.
- **Major**: design problem that will make future change expensive (shallow or leaky module, duplicated knowledge, tight coupling, misleading name).
- **Minor**: local readability issue (unclear name, long function, missing *why* comment).
- **Nit**: style or taste; mark it as optional.

For each finding: **Where** (file, line or symbol) → **Issue** → **Principle** (e.g. "deep modules", "DRY", "command-query separation") → **Cost to the reader or maintainer** → **Fix** (a concrete rewrite or code snippet).

End with the 3 highest-leverage changes, and note anything that is good and worth keeping.

When writing code rather than reviewing, deliver the code, then a short note of any design trade-offs made and anything deliberately left out.

## Common pitfalls

- **Treating rules as laws.** Line counts, argument counts and "no comments" are heuristics. Apply them in service of readability, not for their own sake.
- **Over-extraction.** Chopping code into many tiny functions or classes that must be read together. Depth beats smallness.
- **False DRY.** Merging look-alike code with different reasons to change, producing a tangled shared helper full of flags.
- **Speculative generality.** Adding abstraction layers, plugin points or configuration for needs that don't exist. Generalise the interface a little; don't build frameworks.
- **Comment absolutism.** Deleting comments that explained the *why*, or adding comments that restate the code.
- **Big-bang cleanups.** Rewriting large areas in one change, mixed with behaviour changes, without tests. Clean incrementally behind tests.
- **Ignoring local convention.** Imposing a personal style on a codebase that already has a consistent one.
- **Review by taste.** Presenting preferences as defects. Label nits as nits.
- **Clever code.** Dense one-liners and tricks that save the writer seconds and cost every reader minutes.

## Sources

- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
- John Ousterhout, *A Philosophy of Software Design* (2nd edition)
- David Thomas & Andrew Hunt, *The Pragmatic Programmer: Your Journey to Mastery* (20th anniversary edition)
- Steve McConnell, *Code Complete* (2nd edition)
- Brian W. Kernighan & Rob Pike, *The Practice of Programming*
- Kent Beck, *Extreme Programming Explained* (the rules of simple design)
- John Ousterhout & Robert C. Martin, *A Philosophy of Software Design vs Clean Code* (public discussion, 2024–2025)
