---
name: web-accessibility
description: Apply WCAG 2.2, Horton & Quesenbery's A Web for Everyone and Pickering's Inclusive Components when designing, building, testing or auditing web pages and components for accessibility.
---

# Web accessibility: build for the full range of people who use the web

Use this skill when designing, coding, reviewing or auditing a web page, app or component so that disabled people can perceive, understand and operate it. It draws mainly on the W3C's *Web Content Accessibility Guidelines* (WCAG 2.2), Sarah Horton & Whitney Quesenbery's *A Web for Everyone* and Heydon Pickering's *Inclusive Components*. It adds the W3C *WAI-ARIA Authoring Practices Guide*, the *Inclusive Design Principles* (Swan, Pouncey, Pickering & Watson) and Pickering's *Inclusive Design Patterns*. Every rule below is paraphrased so it can be applied directly.

The idea the sources share: **accessibility is part of good design, not a layer added at the end. Start from real people and their situations, build on semantic HTML, make every interaction work with any input and any output, and check against WCAG as the measurable floor, never the ceiling.**

## When to use it

- Designing or building a page, form, navigation, modal, menu, tabs, carousel, data table or any custom widget.
- Reviewing a pull request or design file for accessibility.
- Auditing a site against WCAG 2.2 level AA (the usual legal and contractual target).
- Writing alt text, captions, link text, error messages or headings.
- Choosing colours, focus styles, target sizes and motion.
- Not for: general usability heuristics (use `hci-principles`), interface wording tone (use `ux-writing`), or visual style beyond contrast and legibility (use `visual-design`). This skill is not legal advice on compliance obligations.

## How to use it

1. **Start from people** (section 1): who might use this, with which disabilities, devices and assistive technologies.
2. **Get the structure right** (section 2): semantic HTML, landmarks, headings, labels.
3. **Build components that work for everyone** (section 3), using native elements first and ARIA patterns only where needed.
4. **Check against WCAG 2.2 AA** (section 4), paying attention to the criteria new in 2.2.
5. **Test with real tools and, ideally, real users** (section 5).
6. Run the checklist and report with the output format below.

---

## 1. People first (Horton & Quesenbery, Inclusive Design Principles)

- **Design for a spectrum of people, not a checklist of disabilities.** Consider vision (blind, low vision, colour vision differences), hearing, mobility and dexterity, speech, cognition, learning, memory and attention, plus ageing. Many people have more than one, and many don't call themselves disabled.
- **Consider the situation too.** Bright sunlight, one hand on a phone, a noisy train, a slow connection, a temporary injury or a second language create the same barriers. Accessible design helps all of these.
- **Know the assistive technologies**: screen readers, screen magnifiers, voice control, switch access, keyboard-only use, browser zoom and text resizing, high-contrast and forced-colours modes, captions and reduced-motion settings.
- **The accessible UX principles** of *A Web for Everyone*, paraphrased:
  - **People first**: involve disabled people in research and testing; write personas that include disabilities.
  - **Clear purpose**: each page and feature has an obvious goal; remove what doesn't serve it.
  - **Solid structure**: built on standards so meaning survives in any browser or assistive technology.
  - **Easy interaction**: every action can be done with any input, with forgiving timing and clear feedback.
  - **Helpful wayfinding**: people always know where they are, where they can go and how to get back.
  - **Clean presentation**: readable text, enough contrast, layout that adapts to zoom and small screens.
  - **Plain language**: short sentences, familiar words, the key point first.
  - **Accessible media**: captions, transcripts, audio description and text alternatives for images.
  - **Universal usability**: the result is easier for everyone, not a separate "accessible version".
- **Inclusive Design Principles**, paraphrased: offer a comparable experience to everyone; consider the situation; be consistent; give people control (don't hijack scrolling, zoom or autoplay); offer choice in how to complete a task; put core content and tasks first; add value through features that genuinely help, such as voice or device capabilities.

## 2. Structure and semantics (Pickering, WCAG, WAI-ARIA)

- **Use the right HTML element for the job.** A `<button>` for actions, an `<a href>` for navigation, `<label>` for form fields, `<table>` with headers for tabular data, lists for lists. Native elements give you keyboard support, focus and screen reader semantics for free.
- **First rule of ARIA: don't use it if a native element will do.** ARIA changes what assistive technology announces, not how the element behaves; a `div` with `role="button"` still needs focusability, Enter and Space handling and a visible focus style. Badly applied ARIA is worse than none.
- **Landmarks**: one `<main>`, plus `<header>`, `<nav>`, `<footer>` and `<aside>` where they apply; label duplicate landmarks (for example two navs).
- **Headings form an outline**: one clear page title, then levels in order without skipping for looks. Screen reader users navigate by headings more than by anything else.
- **Every page has a unique, descriptive `<title>` and a correct `lang` attribute**; mark passages in other languages.
- **Reading and focus order match visual order.** Don't rearrange with CSS in ways that make tab order jump around.
- **Names, roles and values are exposed** for every control: each has an accessible name (visible label, `aria-label` or `aria-labelledby`), the right role and its current state (expanded, selected, checked, pressed).
- **The accessible name should include the visible label text** so voice-control users can say what they see.

## 3. Inclusive components (Pickering, WAI-ARIA Authoring Practices)

- **Buttons and links**: link text makes sense out of context (no bare "click here" or "read more" without a hidden or visible qualifier). Toggle buttons expose pressed state; don't change the label and the state at once.
- **Forms**: every field has a persistent visible label (placeholder text is not a label); group related fields with `fieldset` and `legend`; mark required fields in text, not only colour; use `autocomplete` tokens for personal data; explain the format before the person types.
- **Errors**: identify the field, say what went wrong and how to fix it in text; move focus to an error summary or the first invalid field on submit; link `aria-describedby` to hints and errors; don't clear what the person typed.
- **Images**: informative images get alt text that conveys their purpose in context; decorative images get empty `alt=""`; complex images (charts, diagrams) get a longer description or a data table nearby. Icon-only buttons need an accessible name.
- **Menus and disclosure widgets**: a simple show/hide uses a button with `aria-expanded`; reserve the full ARIA menu pattern for application-style menus. Site navigation is usually a list of links, not a `role="menu"`.
- **Modal dialogs**: move focus into the dialog on open, keep focus inside while open, close on Escape, return focus to the trigger on close, and make the background inert. The native `<dialog>` element handles much of this.
- **Tabs, accordions, carousels, comboboxes**: follow the APG keyboard model for that pattern (for example arrow keys between tabs, Tab to move into the panel). Carousels need pause controls and must not auto-advance under a reader's eyes.
- **Dynamic updates**: announce important changes (search results count, saved, errors) with a polite live region or `role="status"`; use assertive announcements sparingly.
- **Data tables**: `<th>` with `scope`, a `<caption>`, no layout tables; sortable columns expose `aria-sort`.
- **Custom controls** (sliders, drag-and-drop, date pickers): provide the full keyboard model and a simple alternative, such as a text input or buttons.
- **Theming**: respect `prefers-reduced-motion`, `prefers-color-scheme` and forced-colours modes; never remove focus outlines without a stronger replacement.

## 4. WCAG 2.2: the measurable floor

WCAG is organised by four principles (paraphrased as **POUR**): content must be **perceivable**, **operable**, **understandable** and **robust**. Each guideline has testable success criteria at levels A, AA and AAA. Most laws and contracts point to level AA; meet all A and AA criteria.

Criteria that catch the most real-world failures (paraphrased):

- **Text alternatives** for non-text content; **captions** for prerecorded and live video audio; **audio description** or a transcript for visual information.
- **Info and relationships** conveyed by structure, not only presentation; **meaningful sequence**.
- **Don't rely on colour alone** to convey meaning.
- **Contrast**: at least 4.5:1 for normal text and 3:1 for large text (AA); at least 3:1 for UI component boundaries, focus indicators and meaningful graphics.
- **Resize and reflow**: text works at 200% zoom, and content reflows without two-dimensional scrolling at a 320 CSS pixel width; text spacing can be increased without loss.
- **Keyboard**: everything operable by keyboard, with no keyboard traps; **visible focus**; logical **focus order**.
- **Enough time**: time limits can be turned off, adjusted or extended; moving or auto-updating content can be paused.
- **Seizures**: nothing flashes more than three times a second.
- **Navigable**: a skip link or landmarks to bypass repeated blocks; descriptive titles, headings, labels and link purpose.
- **Pointer**: single-pointer alternatives to multi-finger gestures; actions fire on release so they can be cancelled.
- **Predictable**: focus or input doesn't trigger an unexpected change of context; navigation and identification are consistent.
- **Input assistance**: errors identified and described, labels or instructions provided, error prevention for legal, financial and data submissions.
- **Name, role, value** exposed for all controls; **status messages** announced without moving focus.

**New in WCAG 2.2** (October 2023), paraphrased:

- **Focus not obscured (minimum)** (AA): a focused element isn't fully hidden by sticky headers, cookie banners or other overlays. The enhanced version (AAA) asks for no part to be hidden.
- **Focus appearance** (AAA): the focus indicator is large enough and contrasts enough to see easily.
- **Dragging movements** (AA): anything done by dragging can also be done with a single pointer, such as tapping or clicking buttons.
- **Target size (minimum)** (AA): pointer targets are at least 24 by 24 CSS pixels, or have enough spacing, with a few exceptions such as inline links.
- **Consistent help** (A): help mechanisms (contact details, chat, help link) appear in the same relative place across pages.
- **Redundant entry** (A): don't make people re-enter information they already gave in the same process; prefill it or let them select it.
- **Accessible authentication (minimum)** (AA): logging in doesn't depend on a cognitive test such as remembering or transcribing a password or solving a puzzle, unless there's an alternative or help (password managers and paste must work; email links, passkeys and object-recognition are acceptable). The enhanced version (AAA) removes the object and personal-content exceptions.
- **Parsing** (4.1.1) was removed as obsolete in 2.2.

Conformance is claimed per full page and per complete process; one inaccessible step breaks the whole flow.

## 5. Testing (Horton & Quesenbery, WCAG, Pickering)

- **Automated checkers** (axe, Lighthouse, WAVE) catch only a minority of issues, roughly a third at best. Use them first, never alone.
- **Keyboard pass**: unplug the mouse; tab through the whole flow; check every control works, focus is always visible and never hidden or trapped, and order makes sense.
- **Screen reader pass**: at least one desktop pairing (NVDA or JAWS with a browser on Windows, VoiceOver with Safari on macOS) and one mobile (VoiceOver on iOS or TalkBack on Android). Navigate by headings, landmarks, links and form fields.
- **Zoom and reflow**: 200% and 400% zoom, a 320px-wide viewport, increased text spacing.
- **Visual checks**: contrast with a checker, greyscale to test colour dependence, forced-colours mode, reduced motion.
- **Voice control and touch**: can each control be named by its visible label; are targets large enough?
- **Content review**: alt text, captions, link text, headings, plain language.
- **Include disabled people in usability testing**; they find problems no checklist describes.
- **Shift left**: build accessibility into design systems, component libraries, definitions of done and code review so issues don't reach production.

---

## Step-by-step method

1. Define scope: pages, components and complete user flows; the target (usually WCAG 2.2 AA); supported browsers and assistive technologies.
2. List the people and situations to design for, including disabilities and constraints.
3. Review structure: titles, language, landmarks, headings, reading order, labels.
4. For each interactive component, check native elements are used or the APG pattern is fully implemented: name, role, state, keyboard model, focus management.
5. Check presentation: contrast, colour independence, focus visibility, target size, zoom, reflow, text spacing, motion.
6. Check content: alt text, captions and transcripts, link purpose, error messages, plain language.
7. Check the new 2.2 criteria: focus not obscured, dragging alternatives, target size, consistent help, redundant entry, accessible authentication.
8. Run an automated scan, then keyboard, screen reader, zoom and mobile passes.
9. Record each issue with the WCAG criterion, the people affected, severity and a concrete fix (ideally code).
10. Fix the shared component or design token, not just the page instance; retest; add regression checks.

## Checklist

- [ ] Each page has a unique title, a `lang` attribute, one `main` landmark and a logical heading outline.
- [ ] Native HTML elements are used wherever possible; any ARIA is correct and complete.
- [ ] Every control has an accessible name that includes its visible label, plus the right role and state.
- [ ] Everything works by keyboard, in a logical order, with no traps and a clearly visible focus indicator.
- [ ] Focused elements are never fully hidden by sticky or overlay content.
- [ ] Text contrast is at least 4.5:1 (3:1 for large text); UI and focus indicators at least 3:1.
- [ ] Colour is never the only way information is shown.
- [ ] Content reflows at 320px and works at 200% zoom and with increased text spacing.
- [ ] Pointer targets are at least 24 by 24 CSS pixels or adequately spaced; dragging has a single-pointer alternative.
- [ ] Images have purposeful alt text or are marked decorative; media has captions and transcripts.
- [ ] Form fields have visible labels, instructions, autocomplete where relevant, and clear text error messages.
- [ ] People aren't asked to re-enter information; login doesn't rely on memory or puzzles alone.
- [ ] Dialogs manage focus; dynamic changes are announced; help is in a consistent place.
- [ ] Motion respects reduced-motion settings; nothing flashes; moving content can be paused.
- [ ] Tested with automated tools, keyboard, a screen reader, zoom and mobile; results recorded.

## Output format

When auditing or reviewing, report findings by severity:

```
Summary: <one-sentence verdict and conformance estimate against WCAG 2.2 AA>
Scope: <pages/flows, target level, tools and assistive tech used>
Blockers (prevent a task for some users):
  - <location/component> - <issue> - WCAG <number and short name> (<level>) - <who is affected> - <specific fix, with code if useful>
Serious:
  - ...
Moderate / Minor:
  - ...
Passed highlights: <what already works well>
Not tested: <areas, criteria or assistive tech outside what could be checked>
```

A blocker stops someone completing a task (keyboard trap, unlabeled submit button, inaccessible login). Serious makes a task very hard; moderate and minor cause friction or confusion. Always name the WCAG criterion, the people affected and a concrete fix.

When building a component, deliver the code plus a short note:

```
Pattern: <native element or APG pattern used>
Keyboard: <keys and what they do>
Screen reader: <what is announced: name, role, state>
Notes: <focus management, live regions, reduced motion, known limits>
```

## Common pitfalls

- Treating an automated scan score as proof of accessibility.
- Rebuilding buttons, links and selects from `div`s and forgetting keyboard and state handling.
- Adding ARIA roles that promise behaviour the code doesn't provide, or `aria-label` that overrides the visible label.
- Removing focus outlines for looks, or letting sticky headers cover focused items.
- Placeholder text used as the only label; errors shown only in red.
- Alt text that repeats the file name or says "image of", or decorative images announced by screen readers.
- Tiny tap targets and drag-only interactions.
- Auto-playing video or carousels with no pause; animation that ignores reduced-motion settings.
- Fixing a single page instead of the shared component, so the bug returns everywhere else.
- Leaving accessibility to a final audit instead of designing it in and testing with disabled people.
- Aiming only for the letter of WCAG while the experience is still confusing to use.

## Sources

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2* and *Understanding WCAG 2.2*
- Sarah Horton & Whitney Quesenbery, *A Web for Everyone: Designing Accessible User Experiences*
- Heydon Pickering, *Inclusive Components*
- Heydon Pickering, *Inclusive Design Patterns*
- W3C, *WAI-ARIA Authoring Practices Guide* (APG)
- Henny Swan, Ian Pouncey, Heydon Pickering & Léonie Watson, *Inclusive Design Principles*
