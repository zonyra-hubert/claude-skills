---
name: engineering-management
description: Use when leading or advising an engineering team, such as one-on-ones, delegation, team health, hiring, performance issues, planning, reorgs or the move from engineer to manager.
---

# Engineering management

Use this skill when someone manages software engineers, or is about to: a new tech lead or first-time manager, a manager of managers, a director planning a reorg, or an engineer trying to understand what their manager should be doing. It combines Andrew Grove's *High Output Management* (management as a production system you can improve), Camille Fournier's *The Manager's Path* (what each rung of the engineering ladder actually requires) and Patrick Lencioni's *The Five Dysfunctions of a Team* (why teams of capable people still fail), plus widely recognised additions from Larson, Hogan, Edmondson, Forsgren et al. and Skelton & Pais. Every principle below is paraphrased so it can be applied directly.

This skill is about running a team and growing people. For a single tense conversation, use `difficult-conversations`. For wording a piece of feedback, use `giving-and-receiving-feedback`. For running a meeting, use `meeting-facilitation`.

## How to use it

1. **Establish context first.** What is the person's role (tech lead, line manager, manager of managers, director)? How big is the team, how senior, and how long has it existed? What does the business need from it this quarter? What has already been tried? If facts are missing, proceed with labelled assumptions and ask the one question that would most change the advice.
2. **Pick a mode:**
   - *Diagnosing a team* → run the Lencioni pyramid (Section 3) and the output-and-indicators check (Section 1), then name the lowest broken layer.
   - *Coaching an individual* → judge task-relevant maturity (Section 1) and pick the management style that fits, then plan one-on-ones.
   - *A specific situation* (underperformer, new hire, conflict, reorg, missed deadline) → use the situation table (Section 5).
   - *Career step* (engineer to lead, lead to manager, manager to manager of managers) → use Section 2 for what changes and what to stop doing.
   - *Reviewing* a plan, a team process or a manager's week → run the checklist and report with the review format.
3. **Stay concrete.** Every recommendation names who does what by when, what it should change, and how you will know. "Build trust" is not advice; "run a personal-histories exercise at Thursday's offsite and share your own first" is.

---

## 1. Management as leverage (Andrew Grove, *High Output Management*)

**The core idea.** A manager's output is the output of their team plus the output of the neighbouring teams they influence. Your own individual work counts only to the extent it moves that number. So the question for any hour is not "was I busy?" but "did this raise my team's output?"

**Leverage.** Some activities affect many people or a long stretch of time; others affect almost nobody. Prefer the high-leverage ones:
- Things that touch many people at once (a clear goal, a decision that unblocks a team, a well-run planning session).
- Things where a small act now changes someone's work for weeks (a good one-on-one, a well-placed piece of coaching, a sharp code-review standard).
- Things only you can supply because of your knowledge or position (context from leadership, a decision nobody else can make).
- Watch for negative leverage: a delayed decision, meddling in delegated work, or a vague request that sends five people off in different directions.

**Information gathering and nudging.** Much of management is collecting information (formal reports are less useful than conversations and walking around) and nudging decisions rather than issuing orders. Keep a running sense of what is happening; surprises mean your information channels are thin.

**Indicators.** Run the team like a production line you can observe:
- Track a small set of output indicators that lead to problems before they become crises (e.g. lead time, open incidents, review queue age, hiring pipeline).
- Pair each indicator with a counter-indicator so optimising one doesn't wreck another (velocity paired with defect rate; speed of hiring paired with quality of hires).
- Find the limiting step and fix that first; improving a non-bottleneck changes nothing.
- Catch defects at the lowest-value stage: a design review is cheaper than a production incident.

**Meetings as a tool.** Process-oriented meetings (one-on-ones, staff meetings, operations reviews) keep information flowing; mission-oriented meetings exist to make one decision and then disband. One-on-ones belong to the report: they set the agenda, the manager listens, asks follow-up questions until the real issue surfaces, and takes notes.

**Decision-making.** Get free discussion first, then a clear decision, then full support, even from those who argued against it. State in advance what is being decided, who decides, by when, and who must be consulted.

**Task-relevant maturity.** How closely you supervise someone should depend on their experience with *this specific task*, not their general seniority:
- Low maturity on the task → structured, specific direction: what, when, how.
- Medium → focus on the person: explain reasoning, discuss, support.
- High → set the objective, agree how you'll monitor, then get out of the way.
- Delegation without monitoring is abdication; monitoring should get lighter as maturity grows and be tuned to the risk.

**Performance reviews and motivation.** Reviews should be about the person's performance against what they were asked to do, judged on output not effort, with a few clear messages rather than a long list. The two jobs of a manager in the end are training and motivation; training your own people is among the highest-leverage things you can do.

## 2. The engineering career ladder (Camille Fournier, *The Manager's Path*)

Each step changes what "doing a good job" means. Name the step and what to stop doing as well as what to start.

**Being managed well.** Expect regular one-on-ones, honest feedback, help with your career and context about the business. Take ownership of your own growth: say what you want to learn and ask for it.

**Mentoring.** Usually the first taste of management (an intern or a new hire). Listen more than you instruct, adjust your explanations to what they already know, and make it safe to ask basic questions.

**Tech lead.** Still writing code, but now responsible for the technical direction and flow of a project. Key skills:
- Break big work into pieces others can pick up, and spot the risks early.
- Balance your own coding time against unblocking others; your code is rarely the critical path any more.
- Communicate in both directions: explain technical trade-offs to non-engineers, and business context to engineers.
- Lead through influence, not authority; your job is that the project succeeds, not that your design wins.

**Managing people.** The work is now humans. Core practices:
- Hold regular one-on-ones and adapt their style to the person.
- Build trust before you need it, give feedback early and often, and praise in specifics.
- Agree on goals and career plans; help people grow toward the next level.
- Deal with underperformance promptly; letting it slide damages everyone else's trust in you.
- Avoid the traps of being everyone's friend, of being a "process tyrant", and of solving every technical problem yourself.

**Managing a team.** Now you balance delivery, team health and technical quality:
- Stay technical enough to judge estimates, trade-offs and quality, but don't be the bottleneck.
- Spot dysfunction (missed commitments, low morale, a toxic high performer) and act on it.
- Shield the team from churn while keeping them informed; say no to some requests.
- Lead by example on work habits and on how you handle mistakes and incidents.

**Managing managers.** You manage through other people's judgement. Skip-level meetings, coaching managers to manage (not doing it for them), and holding them accountable for their teams' health as well as delivery. Learn to diagnose a team you don't sit in, and to debug an organisation, not just a codebase.

**Senior leadership (director, VP, CTO).** Set technical strategy, shape the organisation, and make decisions with incomplete information. Your time goes on alignment, hiring leaders, and culture. Be consistent: people read your mood and your offhand comments as signals.

**Culture and process.** Write down your values and how decisions are made before the team outgrows informal norms. Add process to solve a felt problem, keep it as light as possible, and remove it when it stops helping.

## 3. Why good teams fail (Patrick Lencioni, *The Five Dysfunctions of a Team*)

Lencioni describes five dysfunctions stacked like a pyramid; each one makes the next more likely. Fix them from the bottom up.

1. **Absence of trust** (the base). People won't admit weakness, mistakes or that they need help. Here trust means vulnerability-based trust: confidence that being open won't be used against you. *Signs:* hidden errors, reluctance to ask for help, guarded updates. *Fix:* the leader goes first in admitting mistakes; exercises such as sharing personal histories or each person's strengths and weaknesses.
2. **Fear of conflict.** Without trust, people avoid open debate about ideas and keep it polite and shallow. *Signs:* dull meetings, back-channel complaining, decisions reopened later. *Fix:* mine for buried disagreement, give permission in the moment ("this is the debate we need"), agree norms for productive conflict.
3. **Lack of commitment.** If people haven't argued, they don't truly buy in, even when they nod. *Signs:* ambiguity about what was decided, repeated discussions, missed follow-through. *Fix:* end discussions with an explicit decision, deadline and owner; aim for disagree-and-commit rather than consensus; cascade the same message to all teams.
4. **Avoidance of accountability.** Without commitment, peers won't call each other out on behaviour or results. *Signs:* mediocre standards tolerated, resentment, the manager as sole enforcer. *Fix:* publish goals and standards, hold short progress reviews, reward the team rather than individuals, and expect peers to raise concerns directly.
5. **Inattention to results** (the top). People put personal status, their own team's targets or ego ahead of the collective goal. *Signs:* local wins while the product fails, scoreboards nobody looks at. *Fix:* make shared results public and few, and tie recognition to them.

The leader's job runs through all five: model vulnerability, demand debate, force clarity, confront difficult issues and keep the focus on collective results.

## 4. Widely recognised additions

- **Psychological safety (Amy Edmondson; Google's Project Aristotle).** Teams learn and perform better when people believe they can speak up without punishment. This is the research version of Lencioni's base layer; it is not about comfort or lowered standards, but about making candour safe so high standards can be met.
- **Delivery performance (Forsgren, Humble & Kim, *Accelerate*; DORA).** Four widely used measures of software delivery: deployment frequency, lead time for changes, change failure rate and time to restore service. Use them to spot bottlenecks, never as individual targets.
- **Team design (Skelton & Pais, *Team Topologies*).** Keep teams long-lived and small, limit each team's cognitive load, and design team boundaries deliberately because the architecture tends to mirror the communication structure (Conway's law).
- **Systems for organisations (Will Larson, *An Elegant Puzzle*).** Size teams so managers have roughly six to eight reports; when a team is underwater, add people slowly and fix the system first; migrations and reorgs need explicit plans and owners.
- **Resilient management (Lara Hogan).** Know each report's core needs, and build a support network around each person (mentor, coach, sponsor) rather than being their only source of help.

## 5. Situation table: what to do when

| Situation | First move | Watch out for |
|---|---|---|
| First week as a new manager | Hold a one-on-one with everyone: what's working, what isn't, what they want from you. Change little for a month. | Rushing to prove yourself by changing processes or rewriting code. |
| Report missing expectations | Say it early, privately and specifically; agree what good looks like and a date to review. Write it down. | Waiting for review season; vague hints the person can't act on. |
| Brilliant but disruptive engineer | Address behaviour as part of performance; make the cost to the team explicit. | Excusing it because of their output; others are watching. |
| Team keeps missing deadlines | Find the limiting step (unclear scope, interruptions, review queue, dependencies) before pushing harder. | Adding people late, which usually slows things further. |
| Constant interruptions and firefighting | Track where the interruptions come from; set up an on-call or shield rotation; fix the top source. | Heroics becoming the norm. |
| Delegating a project | Judge task-relevant maturity, agree the goal and the check-in points, then step back. | Taking the work back at the first wobble. |
| Meetings with no debate | Ask each person for their view before you give yours; name the disagreement you suspect. | Treating silence as agreement. |
| Reorg or new team | Explain the why, the who and the when in one message; meet affected people individually first. | Leaks and rumours filling the gap. |
| Hiring | Define the role and the bar before interviewing; use structured interviews with the same questions for each candidate. | Hiring for "culture fit" that really means "like me". |
| Burnout on the team | Cut scope, not quality; make the trade-off visible to leadership. | Praising long hours. |

---

## Step-by-step method

1. **Define the team's output.** Write one or two sentences on what the team exists to deliver and to whom, plus three to five indicators (each with a counter-indicator).
2. **Map the people.** For each report, note their current work, their task-relevant maturity on it, their career goal and the last time you gave them real feedback.
3. **Diagnose team health.** Walk the Lencioni pyramid from the base; mark the lowest layer that is broken. Cross-check with delivery measures and recent incidents.
4. **Choose the highest-leverage moves.** Pick at most three: usually one about people, one about the system (bottleneck or process), one about clarity (goals, decisions).
5. **Set the operating rhythm.** Weekly or fortnightly one-on-ones owned by the report; a staff or team meeting with a fixed purpose; a regular review of indicators; a written decision log.
6. **Delegate and monitor.** Hand work out at the right level of supervision; agree check-in points that match the risk.
7. **Give feedback continuously.** Small, specific, timely; save nothing for the review.
8. **Review and adjust.** Every month or quarter, revisit indicators, the pyramid and each person's growth. Drop process that no longer helps.

## Checklist

- [ ] **Output:** The team's purpose and a few leading indicators (with counter-indicators) are written down.
- [ ] **Leverage:** The manager's calendar is mostly spent on high-leverage work, not on being a bottleneck.
- [ ] **One-on-ones:** Happen regularly, the report owns the agenda, and topics include growth, not only status.
- [ ] **Maturity match:** Supervision for each piece of work fits the person's experience with that task.
- [ ] **Trust:** The leader has admitted a mistake recently; people ask for help openly.
- [ ] **Conflict:** Meetings include genuine debate; disagreements surface in the room.
- [ ] **Commitment:** Every decision has an owner, a date and a written record; nobody is unsure what was decided.
- [ ] **Accountability:** Standards are visible; peers raise concerns with each other, not only through the manager.
- [ ] **Results:** Shared team goals outrank individual or sub-team scorecards.
- [ ] **Performance:** Underperformance is addressed early, specifically and in writing.
- [ ] **Growth:** Each person has a career conversation at least quarterly and someone besides the manager in their corner.
- [ ] **System:** The current bottleneck is known and someone owns fixing it.
- [ ] **Load:** Interruptions, on-call and scope are sustainable; overtime is not praised.
- [ ] **Communication:** Context flows down, concerns flow up, and changes are explained with the why.

## Output format

When diagnosing or reviewing, report as:

1. **Summary** (two or three sentences): the team's situation and the single most important issue.
2. **Diagnosis:** lowest broken layer of the pyramid, the current bottleneck, and any person-level issues, each with the evidence that supports it.
3. **Recommendations** (at most three, ranked by leverage): for each, *what* → *who* → *by when* → *principle* (e.g. "Grove: task-relevant maturity", "Lencioni: lack of commitment") → *how you'll know it worked*.
4. **Scripts** where useful: exact opening lines for the one-on-one, team announcement or feedback conversation.
5. **Risks and open questions:** what could make this advice wrong, and what to find out first.

For a one-on-one or meeting plan, give an agenda with questions; for a career step, give a start/stop/continue list.

## Common pitfalls

- **Staying the best engineer on the team**: picking up the hardest tickets while the team waits on your reviews and decisions.
- **Measuring activity instead of output**: commits, hours or story points used as performance proxies.
- **One-size supervision**: micromanaging an expert or leaving a newcomer alone with a vague goal.
- **Status-report one-on-ones**: covering ticket progress that a tool could show, and never reaching the real concerns.
- **Artificial harmony**: mistaking quiet meetings for a healthy team.
- **Consensus or nothing**: waiting for everyone to agree, so decisions drift.
- **Saving feedback for review season**, so the review is a surprise.
- **Process as a reflex**: adding meetings and forms to every problem and never removing them.
- **Metrics as targets**: using delivery measures to rank individuals, which invites gaming.
- **Being the only support**: one person can't be a report's mentor, coach, sponsor and manager at once.
- **Ignoring your own manager and peers**: your output includes the teams around you.

## Sources

- Andrew S. Grove, *High Output Management*
- Camille Fournier, *The Manager's Path: A Guide for Tech Leaders Navigating Growth and Change*
- Patrick Lencioni, *The Five Dysfunctions of a Team: A Leadership Fable*
- Amy C. Edmondson, *The Fearless Organization* (psychological safety)
- Nicole Forsgren, Jez Humble & Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Matthew Skelton & Manuel Pais, *Team Topologies*
- Will Larson, *An Elegant Puzzle: Systems of Engineering Management*
- Lara Hogan, *Resilient Management*
