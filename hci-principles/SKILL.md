---
name: hci-principles
description: Apply HCI principles from Norman, Nielsen, Shneiderman, Krug and human-AI research when designing, building or reviewing a user interface or UX flow.
---

# HCI Principles: design and review

Use this skill when building UI, critiquing a screen or flow, planning user research, or designing AI-powered features. It draws on classic HCI work (Norman, Nielsen, Shneiderman, Krug, Johnson, Cooper, Dix et al., Sharp/Rogers/Preece) and human-AI research (Horvitz, Amershi et al.). Every rule below is paraphrased so it can be applied directly.

## How to use it

1. **Establish context first.** Before judging anything, work out who the users are, what they're trying to do (their goal, not the feature), where they are (device, connectivity, literacy, language), and how often they'll use it. A design is good only relative to these.
2. **Pick a mode:**
   - *Designing / building* → walk through the Core Model and the Design Rules, then check the result against the Review Checklist.
   - *Reviewing* → run the Review Checklist and report findings by severity (see Output format).
   - *AI features* → add the Human-AI section.
   - *Research / validation* → use the Evaluation Methods section.
3. **Stay concrete.** Every finding names the element, the principle it breaks, the user impact and a specific fix. Don't stop at "improve clarity."

---

## 1. Core model: how people use things (Norman)

People go through a loop:
- **Gulf of execution**: "How do I do what I want?" Close it with visible actions, clear signifiers and natural mapping.
- **Gulf of evaluation**: "Did it work? What state is it in now?" Close it with immediate, legible feedback and visible system state.

Key concepts:
- **Affordance**: what an object actually lets you do. **Signifier**: the perceivable cue that shows *where* and *how* to act. In UI, you mostly design signifiers (button styling, underlines, drag handles, cursor changes).
- **Mapping**: controls should relate to their effects in space, order or meaning (e.g. a control sits next to the thing it changes).
- **Constraints**: physical, logical, semantic and cultural limits that prevent wrong actions (disable invalid options, use input types that restrict the format).
- **Conceptual model**: the user's mental picture of how the system works. The UI (the "system image") is the designer's only channel for conveying it, so it must be consistent and truthful.
- **Errors are design failures, not user failures.** *Slips* (right goal, wrong action) call for better layout, spacing, confirmation and undo. *Mistakes* (wrong goal or wrong model) call for a clearer conceptual model and better feedback.

## 2. Usability heuristics (Nielsen's 10, paraphrased)

1. **Show system status.** Always give timely feedback: loading, saving, progress, success, failure.
2. **Match the real world.** Use the users' language and concepts, not internal jargon. Follow real-world order and conventions.
3. **User control and freedom.** Give a clear exit, undo, cancel and back. Prefer undo over "Are you sure?"
4. **Consistency and standards.** Same word, same meaning, same place. Follow platform conventions (Jakob's Law: users spend most of their time on *other* sites).
5. **Error prevention.** Remove error-prone conditions: sensible defaults, constraints, inline validation, confirmation only for destructive or irreversible actions.
6. **Recognition over recall.** Make options, recent items and needed information visible. Don't make people remember things across screens.
7. **Flexibility and efficiency.** Add accelerators for experts (shortcuts, bulk actions, saved preferences) that don't get in novices' way.
8. **Aesthetic, minimalist design.** Every extra element competes with the relevant ones. Cut what isn't needed.
9. **Help users recover from errors.** Plain-language messages that state what went wrong and how to fix it, near the problem, with input preserved.
10. **Help and documentation.** Ideally unnecessary. When needed, make it searchable, task-focused, concrete and in context.

## 3. Shneiderman's Eight Golden Rules (paraphrased)

Strive for consistency · Serve both novices and experts · Give informative feedback · Design dialogs that bring a task to a clear close · Prevent errors and make recovery simple · Allow easy reversal of actions · Keep users in control (they start actions, the system responds) · Reduce short-term memory load.

For data-heavy UIs, use the information-seeking pattern: **overview first, then zoom and filter, then details on demand.**

## 4. Krug's practical web rules

- **Self-evident > self-explanatory > needs explaining.** Aim for a page users grasp without thinking.
- Users **scan, satisfice and muddle through**. They don't read, they pick the first reasonable option, and they rarely figure out how things work. Design for that.
- Make clickable things obviously clickable. Use clear visual hierarchy, conventions and well-defined areas.
- **Cut words hard.** Drop introductory text, instructions nobody reads, and marketing filler.
- Navigation should always answer: Where am I? What site is this? What are the main sections? How do I search?
- The **reservoir of goodwill**: every hidden fee, forced signup, unclear error or missing piece of information drains it.

## 5. Cognitive and perceptual foundations (Johnson, Card/Moran/Newell, Dix)

- **Perception is biased by expectation.** Users see what they expect to see, so conventions matter more than novelty.
- **Gestalt grouping:** proximity, similarity, continuity, closure, common region and figure/ground decide what users perceive as "together." Spacing *is* information.
- **Working memory is tiny** (a few chunks). Chunk content, show context, don't require cross-screen memorization.
- **Attention is limited and goal-driven.** Users miss things outside the focus of their task (change blindness). Put feedback where the user is looking.
- **Recognition is easier than recall** (see heuristic 6).
- **Fitts's Law:** time to hit a target grows with distance and shrinks with size. Make important and frequent targets large and close. Screen edges and corners are easy to hit. Touch targets should be at least ~44–48px.
- **Hick's Law:** decision time grows with the number of choices. Reduce, group or progressively disclose options.
- **Response-time thresholds:** ~0.1s feels instant. ~1s keeps flow (show a subtle indicator). Beyond ~10s attention is lost (show progress, allow backgrounding). Optimistic UI and skeleton screens help perceived speed.
- **Reading:** people read slower and skim more on screens. Use headings, short paragraphs, front-loaded sentences and meaningful link text.

## 6. Goal-directed design (Cooper)

- Design for **goals**, not tasks or features. Tasks are means to goals.
- Use concrete **personas** built from research, and design for a specific primary persona, not an "average user."
- Most users are **perpetual intermediates**: optimize for them, with ramps for beginners and accelerators for experts.
- Software should behave like a **considerate person**: remember preferences, don't ask questions it can answer itself, take responsibility for errors, and don't interrupt without good reason.
- Avoid **excise**: work the interface makes users do that doesn't serve their goal (unneeded dialogs, re-entering known data, forced navigation).

## 7. Interaction paradigms and context (Hutchins/Hollan/Norman, Weiser, Suchman, Dourish)

- **Direct manipulation:** continuous visible representation of objects, physical actions instead of complex syntax, and rapid, incremental, reversible operations with immediate feedback.
- **Ubiquitous / calm technology (Weiser):** the best tools recede into the background and move between the periphery and the center of attention as needed.
- **Situated action (Suchman):** people improvise based on their situation, and plans are resources, not scripts. Design for interruption, deviation and recovery rather than one "happy path."
- **Embodied interaction (Dourish):** meaning comes from use in real social and physical settings. Test in context, not only in the lab.

## 8. Accessibility and inclusion (non-negotiable)

- Follow WCAG: text contrast ≥ 4.5:1 (3:1 for large text and UI components), full keyboard operability, visible focus, semantic HTML and correct ARIA, alt text, labelled form fields, and no meaning carried by colour alone.
- Respect `prefers-reduced-motion`, allow zoom up to 200% and text resizing, and keep layouts responsive.
- Design for real conditions: low bandwidth, older devices, intermittent connectivity, shared devices, multiple languages and varying literacy (plain language, icons *with* labels).
- Inclusive design: solve for one constraint (permanent, temporary or situational) and extend to many.

## 9. Human-AI interaction (Horvitz 1999; Amershi et al., CHI 2019)

Apply these to any AI-powered feature (chat, suggestions, auto-categorization, generation, agents).

**At the start**
- Make clear **what the system can do** and **how well it does it**. Set expectations about accuracy and limits honestly.

**During interaction**
- Time services to context: don't interrupt at bad moments, and weigh the cost of a wrong action against the cost of asking.
- Show contextually relevant information, and match social and cultural norms in tone.
- Avoid reinforcing social biases or stereotypes.

**When wrong** (it will be)
- Support **efficient invocation** (easy to call on), **efficient dismissal** (easy to ignore or close) and **efficient correction** (easy to edit, refine or undo).
- **Scope services when in doubt**: ask, offer options, or degrade gracefully instead of guessing.
- **Explain why** the system did what it did, in terms the user can act on.

**Over time**
- Remember recent interactions, learn from user behaviour, and update and adapt cautiously (no disruptive changes).
- Let users give feedback, show the consequences of their actions, give them global controls over AI behaviour, and tell them when capabilities change.

**Mixed-initiative principles (Horvitz)**
- Add value over direct manipulation, don't replace it. Consider the uncertainty about the user's goal. Use dialog to resolve key uncertainties. Allow user-directed termination and correction. Keep a memory of past interactions. Gracefully hand control back and forth.

**Practical AI-UI patterns**
- Stream output and show progress for long generations. Label AI-generated content. Show confidence or sources where they help users judge output. Let users review before any irreversible or external action (sending, paying, deleting). Make the human the final approver for consequential decisions.

## 10. Evaluation methods (Lazar et al., Sharp/Rogers/Preece, Nielsen)

Choose by stage and budget:
- **Heuristic evaluation**: 3–5 evaluators independently apply the heuristics, then merge findings. Cheap and fast.
- **Cognitive walkthrough**: for each step of a task, ask: Will the user try to do the right thing? Will they notice the correct action? Will they connect it to their goal? Will they understand the feedback?
- **Usability testing (think-aloud)**: ~5 users per round finds most major issues. Iterate in rounds. Give realistic tasks, don't lead, and watch what users do rather than what they say.
- **Interviews / contextual inquiry**: observe users in their real environment to uncover goals, workarounds and constraints.
- **Surveys and analytics**: good for *what* and *how many*, weak on *why*. Validated instruments include SUS (System Usability Scale) and NASA-TLX (workload).
- **A/B tests**: for comparing variants at scale. Define metrics beforehand and watch for local optimisation that harms trust.
- Measure **effectiveness** (task success), **efficiency** (time, errors, steps) and **satisfaction**.

---

## Review checklist

Go through each screen or flow:

- [ ] **Goal fit:** Does it support the primary user's actual goal with minimal excise?
- [ ] **Signifiers:** Is every interactive element obviously interactive? Are non-interactive things clearly not?
- [ ] **Status and feedback:** Does every action get visible feedback within ~0.1–1s? Are loading, empty, error, success and offline states all designed?
- [ ] **Language:** Plain, user-centred words, with no internal jargon. Labels describe outcomes ("Save invoice", not "Submit").
- [ ] **Hierarchy:** Is the primary action obvious? One primary action per view. Grouping via spacing and alignment.
- [ ] **Consistency:** Components, terms, icons and placement are the same across the product and match platform conventions.
- [ ] **Errors:** Prevented by constraints and defaults. Messages are specific, constructive, placed near the cause, and keep the user's input.
- [ ] **Control:** Undo, cancel, back and exit are available. Destructive actions are reversible or confirmed.
- [ ] **Memory load:** Information needed for a decision is on screen. Recent and frequent items are surfaced.
- [ ] **Efficiency:** Shortcuts, bulk actions and smart defaults for repeat users.
- [ ] **Targets:** Primary targets are large and reachable (thumb zone on mobile), with ≥44px touch targets.
- [ ] **Choices:** Options are reduced or progressively disclosed, with sensible defaults preselected.
- [ ] **Accessibility:** Contrast, keyboard, focus, semantics, labels, alt text, reduced motion, zoom.
- [ ] **Context:** Works on low-end devices and slow networks, and in the users' languages and literacy levels.
- [ ] **AI features (if any):** Capabilities and limits are clear. Easy to dismiss and correct. Explanations or sources shown. Human approval before consequential actions. Content labelled as AI-generated.

## Output format for reviews

Group findings by severity:
- **Critical**: blocks task completion, causes data loss, or creates an accessibility barrier.
- **Major**: causes significant confusion, errors or delay.
- **Minor**: friction or inconsistency.
- **Polish**: aesthetic or nice-to-have.

For each finding: **Where** (element or screen) → **Issue** → **Principle** (e.g. "Heuristic 1: visibility of status", "Fitts's Law") → **Impact on user** → **Fix** (specific, with code or copy when relevant).

End with the 3 highest-leverage changes and, when useful, a suggested quick test (e.g. a 5-user think-aloud with specific tasks).

## When building UI code

- Use semantic HTML first, and ARIA only to fill gaps.
- Design every state: default, hover, focus, active, disabled, loading, empty, error, success.
- Use optimistic updates with rollback for snappy feedback, and skeletons instead of spinners for content areas.
- Validate inline, but only after the user has left a field or submitted. Never wipe input on error.
- Make primary actions visually dominant, place secondary actions nearby but quieter, and keep destructive actions separated and styled distinctly.
- Write microcopy in the user's language. Keep button labels as verbs plus objects.

## Further reading (for the user)

Norman, *The Design of Everyday Things* · Krug, *Don't Make Me Think, Revisited* · Johnson, *Designing with the Mind in Mind* · Cooper et al., *About Face* · Sharp, Rogers & Preece, *Interaction Design* · Dix et al., *Human-Computer Interaction* · Shneiderman et al., *Designing the User Interface* · Lazar et al., *Research Methods in HCI* · Horvitz, *Principles of Mixed-Initiative User Interfaces* (1999) · Amershi et al., *Guidelines for Human-AI Interaction* (2019) · Nielsen Norman Group articles.
