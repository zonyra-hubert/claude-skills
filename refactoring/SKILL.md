---
name: refactoring
description: Apply Fowler's Refactoring and Feathers' Working Effectively with Legacy Code when restructuring existing code, cleaning up smells, or safely changing untested legacy code.
---

# Refactoring: changing structure safely, without changing behaviour

Use this skill when improving the design of code that already exists: cleaning up a messy module before adding a feature, reviewing a refactoring pull request, planning how to change a large untested codebase, or deciding whether a cleanup is worth doing at all. It draws mainly on Martin Fowler's *Refactoring* (2nd edition) and Michael Feathers' *Working Effectively with Legacy Code*, with support from Kerievsky's *Refactoring to Patterns*, Beck's *Tidy First?*, the Mikado Method and Fowler's writing on the strangler fig pattern. Every rule below is paraphrased so it can be applied directly.

The idea both main books share: **refactoring is a disciplined sequence of tiny, behaviour-preserving steps, each verified by tests, and the hard part in old code is getting those tests in place.**

## When to use it

- Code works but is hard to read or change, and a feature or fix is about to touch it.
- A reviewer asks "is this refactor safe?" or "should this be split?"
- Someone wants to change code that has no tests, or can't be instantiated in a test harness.
- A team is weighing a rewrite against incremental improvement.
- Not for: designing brand-new code from scratch (use `clean-code`), or performance tuning (refactoring may slow code slightly; optimise separately, with a profiler).

## How to use it

1. **Pin down the goal.** What change is coming next, and what makes it hard today? Refactoring is done in service of a change, not for its own sake.
2. **Check the safety net.** Are there fast, reliable tests covering the code to be touched? If yes, go to the refactoring method. If no, start with the legacy-code method.
3. **Name the smells** (section 2) and pick the matching refactorings (section 3).
4. **Plan small steps.** Each step must leave the code compiling and the tests green. If a step can't, break it down further or use the Mikado approach (section 6).
5. **Keep refactoring and behaviour change separate.** Different commits, ideally different pull requests.
6. **Report or apply** using the output format below.

---

## 1. What refactoring is (Fowler)

- **Definition.** A change to the internal structure of software that makes it easier to understand and cheaper to modify, without changing what it observably does. "Refactoring" names both a single named transformation (Extract Function) and the activity of applying many of them.
- **Not restructuring in general.** If the code is broken for hours or days during the work, it's not refactoring, it's a rewrite in disguise. True refactoring keeps the system working after every small step.
- **The two hats** (from Kent Beck). At any moment you are either adding functionality or refactoring, never both. Switch hats deliberately; don't add a feature mid-refactor or tidy mid-feature without noticing.
- **Why refactor.** It improves design that decays as code is changed in a hurry, makes code easier to understand (for others and your future self), helps you find bugs because you understand the code better, and ultimately lets you add features faster.
- **When to refactor.**
  - *Preparatory*: reshape code so the coming change is easy. Beck's line, paraphrased: first make the change easy (which may be hard), then make the easy change.
  - *Comprehension*: when you have to work out what code does, move that understanding into the code with better names and structure.
  - *Litter-pickup*: leave code a little better than you found it, in small amounts.
  - *Planned*: occasionally a bigger, scheduled effort, but this should be rare if the habits above are routine.
- **When not to.** Code you never need to change or understand can stay ugly. Code that is cheaper to rewrite than to refactor should be rewritten. Don't refactor to a design nobody needs yet.
- **Self-testing code is a precondition.** Fowler's refactorings assume a suite you run after every step. Without it, you are guessing.
- **Refactoring and performance.** Write well-factored code first, then measure and optimise the few hot spots. Well-factored code is easier to tune.

## 2. Code smells: signs that a refactoring may help (Fowler & Beck)

Smells are hints, not rules; judge each in context. The most common:

| Smell | What it looks like | Typical remedies |
|---|---|---|
| Mysterious name | You can't tell what a function, variable or class is for | Rename Variable, Change Function Declaration |
| Duplicated code | Same logic in more than one place | Extract Function, Slide Statements, Pull Up Method |
| Long function | Needs comments or blank lines to explain its parts | Extract Function, Replace Temp with Query, Decompose Conditional |
| Long parameter list | Many arguments, often travelling together | Introduce Parameter Object, Preserve Whole Object, Combine Functions into Class |
| Global or mutable data | State changeable from anywhere | Encapsulate Variable, Split Variable, Separate Query from Modifier |
| Divergent change | One module changes for many unrelated reasons | Split Phase, Extract Class, Move Function |
| Shotgun surgery | One change forces edits in many modules | Move Function, Move Field, Inline Class |
| Feature envy | A function uses another module's data more than its own | Move Function, Extract Function |
| Data clumps | The same few fields or parameters always appear together | Extract Class, Introduce Parameter Object |
| Primitive obsession | Strings and numbers standing in for real concepts (money, ranges, phone numbers) | Replace Primitive with Object, Replace Type Code with Subclasses |
| Repeated switches | The same switch or if-chain on a type in several places | Replace Conditional with Polymorphism |
| Loops | A loop doing several things, or one a pipeline would state more clearly | Split Loop, Replace Loop with Pipeline |
| Speculative generality | Hooks, parameters or abstractions for needs that never came | Collapse Hierarchy, Inline Function, Remove Dead Code |
| Message chains / middle man | Long navigation chains, or a class that only delegates | Hide Delegate, Remove Middle Man |
| Large class | Too many fields and responsibilities | Extract Class, Extract Superclass |
| Refused bequest | A subclass ignores most of what it inherits | Replace Subclass/Superclass with Delegate |
| Comments as deodorant | A comment explaining code that should explain itself | Extract Function, Rename, Introduce Assertion |

## 3. Core refactorings and how to apply them (Fowler)

- **The everyday set.** Extract Function and its inverse Inline Function; Extract Variable and Inline Variable; Rename (anything); Change Function Declaration; Encapsulate Variable; Introduce Parameter Object; Combine Functions into Class; Split Phase. Most cleanup is these, repeated.
- **Moving features.** Move Function, Move Field, Move Statements into/out of Function, Slide Statements, Split Loop, Replace Loop with Pipeline, Remove Dead Code.
- **Organising data.** Split Variable (one variable, one purpose), Replace Derived Variable with Query, Change Reference to Value and back.
- **Simplifying conditionals.** Decompose Conditional, Consolidate Conditional Expression, Replace Nested Conditional with Guard Clauses, Replace Conditional with Polymorphism, Introduce Special Case (a null object), Introduce Assertion.
- **APIs.** Separate Query from Modifier, Parameterize Function, Remove Flag Argument, Replace Constructor with Factory Function, Replace Error Code with Exception where it fits the language.
- **Inheritance.** Pull Up / Push Down Method and Field, Extract Superclass, Collapse Hierarchy, and, often better, Replace Subclass with Delegate (favour composition when inheritance is strained).
- **Mechanics matter.** Each refactoring has a safe recipe: make the smallest change, compile, test, commit. For a risky rename or signature change, use the *migration* path: add the new form, switch callers over one at a time, then delete the old form.
- **Use the tools.** Automated IDE refactorings (rename, extract, move) are safer than hand edits; prefer them where the language has good support, and still run tests.
- **Inverse pairs are normal.** Inline a poorly split function to see the whole, then extract it again along better lines.

## 4. Legacy code: getting a safety net (Feathers)

- **Legacy code is code without tests.** Its age doesn't matter; what matters is that you can't change it with confidence.
- **Edit and pray versus cover and modify.** Changing code carefully and hoping is the industry default. The better way is to put tests around the area first, then change it.
- **The legacy code dilemma.** To change code safely you need tests; to add tests you often need to change code. Break the loop with small, conservative edits made purely to get code under test, done very carefully (ideally with automated refactorings or by leaning on the compiler).
- **The legacy code change algorithm:**
  1. Identify the change points.
  2. Find the test points (where you can observe the behaviour you care about).
  3. Break dependencies that stop you getting the code into a test.
  4. Write tests.
  5. Make the change and refactor.
- **Characterization tests.** When you don't know what the code is supposed to do, write tests that record what it *actually* does: call it, assert something you know is wrong, read the failure, and put the real value in. These pin current behaviour, bugs included, so you notice any unintended change. (Approval or snapshot testing is a practical variant for large outputs.)
- **Seams.** A seam is a place where you can change behaviour without editing the code at that spot. Each seam has an *enabling point* where you choose which behaviour runs. Object seams (pass in a different implementation) are usually the cleanest; link and preprocessor seams exist for languages where object seams are hard.
- **Sensing and separation.** You break dependencies for two reasons: to *sense* values you can't otherwise see, and to *separate* code so it can run in a test at all (no database, network, global singleton or UI).
- **Dependency-breaking techniques** (pick the least invasive that works):
  - Extract Interface, then pass a fake.
  - Parameterize Constructor or Parameterize Method to inject a collaborator.
  - Subclass and Override Method to stub out a troublesome call in a testing subclass.
  - Extract and Override Call / Factory Method.
  - Introduce Static Setter or Encapsulate Global References when singletons and globals block you.
  - Adapt Parameter or Wrap a class you can't change (such as a third-party API).
- **Adding new code without touching much old code:**
  - *Sprout Method / Sprout Class*: write the new behaviour as a new, fully tested unit and call it from one line in the old code.
  - *Wrap Method / Wrap Class*: keep the old function, rename it, and create a new one with the old name that calls it plus the new behaviour (decorator style).
- **Effect sketches and pinch points.** Trace what a change can affect; look for a narrow place where many effects pass through, and test there to cover a lot with few tests.
- **Scratch refactoring.** To understand frightening code, refactor freely on a throwaway branch with no tests, learn its shape, then discard the changes and do it properly.
- **Monster methods.** Find the seams inside them, extract small pieces with automated tools, and break out the most independent responsibilities first.

## 5. Larger-scale change (Fowler, Kerievsky, Beck)

- **Strangler fig.** Replace a legacy system gradually by building new parts around it and routing more traffic to them until the old part can be removed. Prefer this to big-bang rewrites, which routinely overrun and lose hidden behaviour.
- **Branch by abstraction.** Put an abstraction in front of the thing to replace, move callers to it, build the new implementation behind it, switch over, then remove the old one, all on the main branch.
- **Refactoring to (and away from) patterns.** Introduce a design pattern only when smells call for it, in small steps; remove a pattern that adds indirection without paying for it.
- **Tidy first, in small doses.** Small tidyings (guard clauses, dead code removal, normalising symmetries, explaining variables) are cheap to do before a change. Keep them in their own commits and stop when the change is easy enough.

## 6. When the steps get tangled: the Mikado method

- Try the change you want directly. If it breaks things, write down the prerequisites it revealed, **revert**, and try each prerequisite instead.
- Build a dependency graph of prerequisites; work from the leaves, committing each green step.
- This keeps the codebase working throughout and turns an overwhelming change into a visible list of small safe ones.

---

## Step-by-step method: refactoring tested code

1. Confirm the tests pass and run fast enough to run after every step.
2. State the target design in one sentence and the next behaviour change it enables.
3. List the smells in the area and choose refactorings for each.
4. Apply one refactoring at a time using its mechanics; run tests; commit.
5. If tests fail, revert to the last green commit rather than debug a half-done step.
6. Stop when the coming change is easy; then switch hats and make that change separately.

## Step-by-step method: changing legacy code

1. Identify the change point and the narrowest test point (a pinch point if you can find one).
2. Find what stops the code running in a test: constructors, globals, I/O, hidden dependencies.
3. Break the smallest set of dependencies using the least invasive technique, preferring automated refactorings.
4. Write characterization tests that pin current behaviour.
5. If the new behaviour is separable, sprout or wrap it as a tested unit instead of editing the old code deeply.
6. Make the change, then refactor the now-covered area.
7. Leave the tests behind; the coverage you added is the lasting gain.

## Checklist

- [ ] There is a concrete reason: a coming change, a bug, or code people keep struggling to read.
- [ ] Tests cover the area, or a plan to add characterization tests comes first.
- [ ] Behaviour changes and refactorings are in separate commits or pull requests.
- [ ] Each step is small, named and leaves the build green.
- [ ] Automated refactoring tools are used where available.
- [ ] Public interfaces change via a migration path (add new, move callers, delete old), not all at once.
- [ ] Smells were judged in context, not removed mechanically.
- [ ] No speculative abstractions were added "for later."
- [ ] Dependency-breaking edits for testability are minimal and safe.
- [ ] A big rewrite was considered and rejected in favour of strangling or branching by abstraction, or there is a clear reason it wasn't.
- [ ] Performance-sensitive paths were measured before and after, if relevant.

## Output format

When reviewing code or planning a refactor, respond with:

```
## Goal
<the change this refactoring enables, in one sentence>

## Safety net
<current test coverage of the area; tests to add first, including characterization tests>

## Smells found
| Location | Smell | Why it hurts here |

## Plan (each step leaves tests green)
1. <refactoring name>: <what moves where> — commit
2. ...

## Legacy notes (if untested)
<dependencies to break, technique chosen, seams and test points>

## Risks and what to leave alone
<behaviour that must not change, areas not worth touching>
```

When applying a refactoring directly, show the before and after for each step, name the refactoring used, and confirm that behaviour is unchanged (tests run, or tests to run).

## Common pitfalls

- **Refactoring without tests** and calling it safe. If coverage is missing, say so and add characterization tests first.
- **Mixing feature work and cleanup** in one diff, so reviewers can't tell which change broke what.
- **Giant steps.** A "refactor" that leaves the build red for a day is a rewrite; shrink the steps or use Mikado.
- **Cleaning code nobody needs to change.** Spend the effort where the next changes land.
- **Treating smells as laws.** A long function that reads clearly top to bottom may be fine; a tiny function with a vague name may be worse.
- **Over-abstracting.** Adding interfaces, factories and patterns with only one implementation and no test need.
- **Big-bang rewrites** that lose undocumented behaviour; prefer incremental replacement.
- **Fixing bugs found while characterising** without telling anyone. Record them; fix them as separate, deliberate behaviour changes.
- **Leaving testing hooks messy.** Seams added for tests should be as clean as the rest of the code, and temporary ones removed once better seams exist.

## Sources

- Martin Fowler (with Kent Beck), *Refactoring: Improving the Design of Existing Code* (2nd edition)
- Michael C. Feathers, *Working Effectively with Legacy Code*
- Joshua Kerievsky, *Refactoring to Patterns*
- Kent Beck, *Tidy First? A Personal Exercise in Empirical Software Design*
- Ola Ellnestam & Daniel Brolund, *The Mikado Method*
- Martin Fowler, *StranglerFigApplication* and *BranchByAbstraction* (martinfowler.com articles)
