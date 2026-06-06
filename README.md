# Automation Level Advisor

A Claude Code and OpenAI Codex-compatible Skill that acts as your
**AI-automation consultant**. You describe a task in plain language; the skill
interviews you, figures out **how much a human needs to stay involved**, and
hands you a ready-to-use plan plus two report files to start your project.

Built for **non-developers**. No jargon without a one-line explanation.
Encouraging, humble, and honest about its limits.

---

## Compatibility

The skill itself lives in `automation-level-advisor/`.

- Claude Code reads `SKILL.md`.
- OpenAI Codex reads `SKILL.md` and also uses `agents/openai.yaml` for UI
  metadata.

The `README.md` and `demo-output/` folders are project documentation and examples;
they are not required inside the installed skill folder.

---

## What makes it different

Lots of advice tells you *whether automating something is worth it* (the
money/ROI question). This skill answers a different, more important question:

> **How much should a human stay in the loop?**

That is the **oversight / loop-level** axis, not the ROI axis. We help you place
a task on the spectrum from *AI runs it alone* to *you lead and AI just assists*
- and we tell you where to put the human checkpoints so things do not go wrong.

Beyond asking whether AI's output can be **checked** (verifiability), the skill
also asks whether the answer is even something AI can **generate** in the first
place (we call this **reachability**). AI is strong at recombining within what it
learned, but some answers lie *outside* its training data - they need
extrapolation, not recombination - so no amount of prompting or extra reasoning
reaches them; a human has to originate them, with AI assisting. That can be a
genuinely new creative voice, a paradigm shift, a brand-new method, or an
original cross-disciplinary synthesis (just one example). These are two
independent questions: either one can push a task toward the human-led end.

---

## The four levels

Most-autonomous to most-human:

1. **FULL AUTOMATION (Human-out-of-the-loop)** - AI runs end-to-end on its own
   inside preset guardrails. A human owns the system and can shut it down, but
   does not touch each run.
2. **HUMAN-ON-THE-LOOP (Supervise and intervene)** - AI acts on its own; a
   human watches, spot-checks, and can override or abort.
3. **HUMAN-IN-THE-LOOP (Approve each step)** - AI drafts or proposes; a human
   approves before anything takes effect.
4. **INTERACTIVE / AUGMENTATION (Human leads, AI assists)** - Not for hands-off
   automation. AI is a brainstorming partner; you execute and decide throughout.

A single task often splits into stages (gather info -> analyze/draft -> decide
-> act). Different stages can sit at different levels, so the skill always
points out where you can safely automate part of it.

---

## Install

Install the `automation-level-advisor/` folder, not the whole repository.

**Claude Code, all projects:**

```bash
cp -R automation-level-advisor ~/.claude/skills/
```

**Claude Code, one repo:**

```bash
cp -R automation-level-advisor /path/to/your-repo/.claude/skills/
```

**OpenAI Codex, all projects:**

```bash
cp -R automation-level-advisor ~/.codex/skills/
```

Restart the relevant app/session after copying so the skill list refreshes.

---

## How to use it

Talk naturally. The skill triggers when you:

- ask a **"should I automate this?"** question,
- ask **how** to use AI for a specific non-developer task, or
- **call it by name**: "use the automation level advisor".

Then it will:

1. Ask your preferred language and run the whole consultation in it.
2. Concretize the task if your description is vague.
3. Walk through a short, friendly interview one question at a time.
4. Classify your task into exactly one of the four levels, explaining every
   judgment in plain language and citing the source behind it.
5. Recommend the setup, guardrails, a start-small graduation plan, and example
   prompts.

---

## What you get

When the consultation wraps up, the skill saves two report files into the
confirmed output directory:

- `<task>.md` - a project-starter report you can keep, edit, and act on.
- `<task>.html` - a friendly, visual report with a loop-spectrum diagram, a
  factor scorecard, an action checklist, a graduation ladder, and linked
  evidence.

Both cover the same content: verdict, task as understood, factor-by-factor
reasoning, stage breakdown, recommended setup, guardrails, graduation plan,
starter prompts, risks to watch, and sources.

---

## See it in action

The `demo-output/` folder has example reports in Markdown and HTML for all four
levels. Open the `.html` files in a browser for the visual version.

| Example | Level | Language |
| --- | --- | --- |
| Invoice fields -> accounting sheet | **FULL AUTOMATION** | Korean |
| Deal and listing monitoring with curated alerts | **HUMAN-ON-THE-LOOP** | Korean |
| Auto-triage and route inbound support tickets | **HUMAN-ON-THE-LOOP** | English |
| Research papers -> easy-to-scan HTML summaries | **HUMAN-IN-THE-LOOP** | Korean |
| Pioneering a novel interdisciplinary framework | **INTERACTIVE / AUGMENTATION** | Korean |

---

## Evidence base

Every recommendation is grounded in published research and industry guidance.
The full citation list lives in
`automation-level-advisor/references/sources.md`, and the reasoning behind each
decision factor lives in `automation-level-advisor/references/frameworks.md`.

---

## License

Released under the [MIT License](LICENSE). You are free to use, modify, and
redistribute it; please keep the copyright and license notice.
