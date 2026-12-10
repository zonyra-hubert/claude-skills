---
name: ux-writing
description: Apply UX writing principles from Podmajersky, Yifrah and Redish when writing or reviewing interface text such as buttons, errors, forms, empty states and notifications.
---

# UX Writing: interface text that helps people act

Use this skill when writing, editing or reviewing the words inside a product: button labels, form labels and hints, error and success messages, empty states, onboarding, notifications, confirmation dialogs, tooltips, settings and web content people scan to get a task done. It draws on Torrey Podmajersky (*Strategic Writing for UX*), Kinneret Yifrah (*Microcopy: The Complete Guide*) and Ginny Redish (*Letting Go of the Words*), plus widely used additions from content design (Sarah Richards, Metts & Welfle, Nielsen Norman Group). Everything is paraphrased so it can be applied directly.

**Use it for:** microcopy, UI strings, product flows, help and task-focused web pages, voice and tone guides, copy reviews.
**Don't use it for:** long-form persuasive copy (use a copywriting skill), essays and reports (use clear-writing), or visual layout questions on their own (use hci-principles).

## How to use it

1. **Find the conversation.** Before writing a word, work out who is reading, what they are trying to do at this exact moment, what they already know, and what the product needs from them. Interface text is one side of a dialogue; write that dialogue first.
2. **Pick a mode:**
   - *Writing new copy* → follow the Method below, then run the Checklist.
   - *Reviewing existing copy* → run the Checklist on every string, then report using the Output format.
   - *Setting voice* → use the Voice and tone section to build a voice chart before writing individual strings.
3. **Work in context.** Always judge copy where it appears (screen, state, device, character limit). A label that reads fine in a spreadsheet of strings can fail on the screen.
4. **Deliver strings, not advice.** Every finding ends in a concrete rewrite.

---

## 1. Writing as part of the product (Podmajersky)

- **Words are design material.** Interface text should be planned alongside layout and interaction, not poured in at the end. Draft copy early; it exposes gaps in the flow.
- **Serve both sides.** Good UX text moves the user toward their goal and the organisation toward its goal at the same time. If the two conflict, the text will feel manipulative; fix the flow, not the wording.
- **Write the conversation first.** Script the exchange between the person and the product as if it were spoken between two people, then trim it down into UI elements. This shows what each screen must say and in what order.
- **Four qualities to aim for.** Text should be *purposeful* (it exists for a reason the reader cares about), *concise* (no more words than the reader needs), *conversational* (sounds like a helpful person, in the reader's language) and *clear* (one obvious meaning, no ambiguity).
- **Voice chart.** Turn a handful of product principles into concrete writing rules: which concepts you talk about, which vocabulary you use and avoid, how verbose you are, and your grammar, punctuation and capitalisation habits. A chart makes voice consistent across many writers.
- **Patterns by element.** Each UI element has a job: titles orient, buttons commit to an action, instructions guide, input labels name what goes in a field, transitional text covers waits, notifications interrupt only for something worth it, errors help recovery, and empty states teach what will appear and how to start. Write to the element's job.
- **Know where the reader is in their journey.** Someone discovering a product needs different words from someone who uses it daily or someone about to leave. Match the depth and tone of copy to that stage.
- **Measure it.** Review copy against heuristics, test it with real users (comprehension, task success), and track outcomes such as completion rates or support tickets. Words are not finished until they work.

## 2. Microcopy that guides and reassures (Yifrah)

- **Talk like a person facing the user.** Imagine saying the text out loud to someone across a desk. If you would not say it that way, rewrite it.
- **Decide on a voice deliberately.** Define a personality for the product and keep it steady, while adjusting tone to the moment. Personality is welcome in low-stakes moments and should step back when the user is stressed, confused or losing something.
- **Give motivation at the point of action.** Next to a sign-up, payment or permission request, say briefly what the person gets and why it is safe (for example, a short note that you will not share their email). Address the worry where it arises.
- **Buttons say what happens.** Label a button with the outcome, using a verb and often an object ("Create invoice", "Send code"). A useful test: the label should complete the phrase *I want to…* from the user's point of view. Avoid generic labels like "Submit" or "OK" when a specific one fits.
- **Forms:** keep visible labels (placeholders vanish when typing and should not replace labels), explain unusual requirements before the user gets them wrong, show format examples, ask only for what you need and say why you need sensitive data.
- **Errors:** first prevent them (constraints, hints, sensible defaults). When one happens, say what went wrong in plain words, how to fix it, and never blame the user. Keep their input. Humour almost never belongs in an error.
- **Empty states, success and waiting:** use empty screens to explain what belongs there and offer the first action; confirm success clearly and point to the next step; turn waits and loading into reassurance about progress.
- **Accessibility is part of microcopy.** Write meaningful link and button text that makes sense out of context, give icons text alternatives, and do not rely on colour or position alone to carry meaning.

## 3. Web content as conversation (Redish)

- **People come to do something.** Readers arrive with a task or question and leave as soon as it is answered or seems out of reach. Content succeeds when they find, understand and use what they need in the time and effort they are willing to spend.
- **They skim, scan and grab.** Most people do not read screens line by line. Put the key message first, then supporting detail (inverted pyramid).
- **Plan from purposes and personas.** List why the content exists and who it serves; build personas with their goals, questions and context; then write the conversation each persona wants to have.
- **Start with the user's questions.** Organise by what people want to know or do, in the order they need it, not by your org chart or internal categories.
- **Break up the text.** Use meaningful headings (often phrased as questions or action statements), short sections, bulleted lists for parallel items, numbered steps for sequences, and tables for comparisons.
- **Write plainly.** Address the reader as *you*, use active voice and short sentences, prefer common words, and define any necessary specialist term.
- **Links carry meaning.** Link text should say where it goes; never "click here". Front-load the distinctive word.
- **Test with real people.** Ask users to find and act on information; watch where they stall. Usability testing beats internal debate.

## 4. Widely recognised additions (content design practice)

- **Content design (Richards, GOV.UK):** start from user needs, not from the content you already have. Use the words people actually search for and say. Sometimes the right answer is no content, or a tool instead of a page.
- **Writing is designing (Metts & Welfle):** treat words as part of the interface, check them for usefulness, clarity, inclusivity and honesty, and avoid copy that pressures or tricks people (dark patterns).
- **Tone dimensions (Nielsen Norman Group):** tone can be placed on scales such as funny–serious, formal–casual, respectful–irreverent and enthusiastic–matter-of-fact. Choose a position per context instead of one tone everywhere.
- **Consistency:** one term per concept across the product. If you call it a "workspace" in one place, never call it a "project" elsewhere.
- **Localisation:** avoid idioms, puns and text baked into images; leave room for strings to grow by a third or more; use full sentences rather than concatenated fragments.

---

## Method: writing interface text step by step

1. **State the moment.** One sentence: *who* is here, *what* they want, *what just happened*, and *what the product needs* from them.
2. **Script the conversation.** Write the exchange as natural dialogue between the user and a helpful person.
3. **Map lines to elements.** Assign each line to a title, body, label, button, hint, error or notification. Drop lines that do no job.
4. **Draft in the voice.** Apply the voice chart (vocabulary, verbosity, grammar, capitalisation). Choose the tone for this moment.
5. **Front-load and trim.** Put the most important words first. Cut filler ("please note", "in order to", "simply"). Keep one idea per sentence.
6. **Make actions specific.** Buttons and links name the outcome. Primary and secondary actions are clearly different ("Delete file" / "Keep file", not "Yes" / "No").
7. **Cover every state.** Write default, empty, loading, success, error, offline, permission-denied and destructive-confirmation text.
8. **Check fit and access.** Test at real widths and character limits, with screen-reader labels, in other languages if applicable.
9. **Validate.** Read it aloud; run the checklist; where stakes are high, test with users (can they predict what the button does? can they fix the error?).

## Checklist

- [ ] **Purpose:** Every string has a job; nothing exists only to fill space.
- [ ] **User's language:** Words the audience uses, no internal jargon, codes or system terms.
- [ ] **Front-loaded:** The key word or message comes first in titles, sentences and links.
- [ ] **Concise:** No filler, hedging or duplicated information between title and body.
- [ ] **Specific actions:** Buttons use verb plus object and match what actually happens next.
- [ ] **Consistent terms:** One name per concept; button labels match the titles of the screens they open.
- [ ] **Errors:** Explain what happened and how to fix it, near the problem, without blame, keeping input.
- [ ] **Reassurance:** Concerns (privacy, cost, commitment) are answered where the user decides.
- [ ] **Tone fits the moment:** Playful only when stakes are low; calm and direct when something went wrong.
- [ ] **States covered:** Empty, loading, success, error, offline and confirmation text all exist.
- [ ] **Scannable:** Headings, lists and short paragraphs in longer content; headings make sense on their own.
- [ ] **Accessible:** Link and button text makes sense out of context; icons have labels; nothing relies on colour alone.
- [ ] **Honest:** No confirm-shaming, hidden costs, trick wording or double negatives.
- [ ] **Fits:** Works at real widths, character limits and in translation.

## Output format

**When writing copy**, return a table or list per screen:

| Element | Copy | Notes |
|---|---|---|
| Title | … | why this wording |
| Body | … | |
| Primary button | … | |
| Secondary button | … | |
| Error (field X) | … | trigger condition |

Include alternatives (two or three options) for high-visibility strings such as headlines and primary buttons, and say which you recommend.

**When reviewing copy**, group findings by impact:
- **Blocking:** users cannot understand or complete the task, or the text is misleading.
- **Major:** causes hesitation, errors or loss of trust.
- **Minor:** wordy, inconsistent or off-voice.

For each finding: **Where** → **Current text** → **Problem** (principle broken) → **Rewrite**. End with the three changes that will help users most.

## Worked examples (before → after)

**Error message**
- Before: "Error 403: Invalid credentials."
- After: "That email and password don't match. Check for typos or reset your password." + link "Reset password"
- Why: plain language, no code, a fix and a next action.

**Destructive confirmation**
- Before: title "Are you sure?" with buttons "Yes" / "No"
- After: title "Delete 'Q3 report'?" body "You can't undo this. Shared links will stop working." buttons "Delete report" / "Keep report"
- Why: names the object, states the consequence, buttons say what happens.

**Empty state**
- Before: "No data."
- After: "No invoices yet. When you send one, it will appear here." button "Create invoice"
- Why: explains what belongs here and offers the first step.

**Permission request**
- Before: "Allow notifications?"
- After: "Get a message when your order ships? We only notify you about your orders." buttons "Turn on" / "Not now"
- Why: motivation and reassurance at the point of decision; a respectful decline option.

**Form hint**
- Before: placeholder "Password" disappearing on typing; error after submit "Password invalid"
- After: label "Password", hint "At least 8 characters, including a number", shown before typing
- Why: requirement stated up front prevents the error.

## Common pitfalls

- Writing copy last, after the flow is locked, so words have to patch design problems.
- Generic buttons ("Submit", "OK", "Yes/No") that force users to read the surrounding text to know what happens.
- Placeholder text used as the only label.
- Error messages that state a code or blame the user ("Invalid input") with no fix.
- Jokes or cute phrasing in errors, payment or data-loss moments.
- Using different words for the same thing across screens.
- Front-loading pleasantries ("Welcome! We're so excited…") instead of the information.
- Long instructions nobody reads; fix the interface instead of explaining it.
- Confirm-shaming and other manipulative wording that trades trust for a short-term click.
- Concatenating string fragments, which breaks in translation.
- Debating wording internally instead of testing it with users.

## Sources

- Torrey Podmajersky, *Strategic Writing for UX: Drive Engagement, Conversion, and Retention with Every Word*
- Kinneret Yifrah, *Microcopy: The Complete Guide*
- Janice (Ginny) Redish, *Letting Go of the Words: Writing Web Content that Works*
- Sarah Richards, *Content Design*
- Michael J. Metts & Andy Welfle, *Writing Is Designing: Words and the User Experience*
- Kate Moran, *The Four Dimensions of Tone of Voice* (Nielsen Norman Group)
