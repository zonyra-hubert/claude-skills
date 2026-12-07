# claude-skills

Custom [Claude](https://claude.ai) skills I've built. A skill is a folder of instructions that Claude loads when a task calls for it.

## Skills

| Skill | What it does |
|---|---|
| [`hci-principles`](./hci-principles/SKILL.md) | Applies HCI principles from Norman, Nielsen, Shneiderman, Krug, Cooper and human-AI interaction research when designing, building or reviewing a UI or UX flow. It includes a review checklist, a severity-based report format, accessibility rules and guidance for AI-powered features. |
| [`clear-writing`](./clear-writing/SKILL.md) | Applies clear-writing principles from Zinsser, Pinker, Williams & Bizup and Strunk & White when drafting, editing or reviewing prose. It includes a large-to-small editing method, a characters-and-actions sentence diagnostic, a checklist and a review format with rewrites. |

## Using a skill

**Claude apps:** download the skill folder, zip it so that `SKILL.md` sits at the top level or inside one folder, and upload it under Settings → Capabilities → Skills (if your plan or organization allows custom skills).

**Claude Code:** copy the folder into `~/.claude/skills/` (personal) or `.claude/skills/` (project):

```bash
git clone https://github.com/zonyra-hubert/claude-skills.git
cp -r claude-skills/hci-principles ~/.claude/skills/
```

Then ask Claude something like *"Review this signup screen for usability"* and it will apply the skill.

## hci-principles: sources

The skill paraphrases and condenses ideas from:

- Don Norman, *The Design of Everyday Things*
- Steve Krug, *Don't Make Me Think, Revisited*
- Jeff Johnson, *Designing with the Mind in Mind*
- Alan Cooper et al., *About Face*
- Sharp, Rogers & Preece, *Interaction Design: Beyond Human-Computer Interaction*
- Dix, Finlay, Abowd & Beale, *Human-Computer Interaction*
- Shneiderman et al., *Designing the User Interface*
- Lazar, Feng & Hochheiser, *Research Methods in HCI*
- Jakob Nielsen, *10 Usability Heuristics*
- Hutchins, Hollan & Norman, *Direct Manipulation Interfaces* (1985)
- Mark Weiser, *The Computer for the 21st Century* (1991)
- Lucy Suchman, *Plans and Situated Actions*; Paul Dourish, *Where the Action Is*
- Eric Horvitz, *Principles of Mixed-Initiative User Interfaces* (CHI 1999)
- Amershi et al., *Guidelines for Human-AI Interaction* (CHI 2019)

## clear-writing: sources

The skill paraphrases and condenses ideas from:

- William Zinsser, *On Writing Well*
- Steven Pinker, *The Sense of Style*
- Joseph M. Williams & Joseph Bizup, *Style: Lessons in Clarity and Grace*
- William Strunk Jr. & E. B. White, *The Elements of Style*
- George Orwell, *Politics and the English Language* (1946)
- George D. Gopen & Judith A. Swan, *The Science of Scientific Writing* (1990)
- Plain Language Action and Information Network, *Federal Plain Language Guidelines*
