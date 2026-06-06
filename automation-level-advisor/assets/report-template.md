# Automation Level Plan: Weekly Customer-Feedback Summary Email

> **This file starts your automation project.** It captures what you want AI to do, how much you should stay involved, and the first concrete steps to build it. Keep it in your project folder and update it as you learn.

**Date:** 2026-06-06
**Task (one line):** Every week, turn the past week of customer feedback into a short summary email for the team.

---

## Verdict

### 🔵 HUMAN-ON-THE-LOOP (Supervise and intervene)

**What this means in one sentence:** The AI drafts and sends the weekly summary on a schedule, while you audit samples, use a short recall window, and can pause the workflow any time.

> The four levels, most-autonomous to most-human, are:
> **1. FULL AUTOMATION (Human-out-of-the-loop)** · **2. HUMAN-ON-THE-LOOP (Supervise and intervene)** · **3. HUMAN-IN-THE-LOOP (Approve each step)** · **4. INTERACTIVE / AUGMENTATION (Human leads, AI assists)**
> Your task sits at level **2**.

---

## The two axes — verifiability × reachability

We judge with two *independent* questions — **Verifiability** (can you cheaply check the output?) and **Reachability** (can AI even generate it at all?). Top-right (both high) is the automation zone. The HTML report draws this as a quadrant chart with each stage plotted; here is the same thing as a table.

| Stage | Verifiability | Reachability | Where it sits |
| --- | --- | --- | --- |
| (a) Gather | High (objective) | High (R1) | Automation zone |
| (b) Analyze / draft | Medium (sample-read) | High (R1) | AI drafts; human audits samples |
| (c) Decide | Medium (auditable) | High (R1) | AI decides routine weeks; human reviews the log |
| (d) Send | Medium (recallable) | High (R1) | AI sends with recall/pause controls |

Every stage is **reachable** (AI can produce it), but verifiability is only medium (the summary must be read), so the task lands just left of "full automation" → **HUMAN-ON-THE-LOOP** ([karpathy-verifiability], [chollet-measure]).

---

## Task as understood

You collect customer feedback through the week (support tickets, survey replies, app-store reviews, and a shared inbox). Once a week you read through it, pull out the main themes and any urgent complaints, and write a short email to your team so everyone knows what customers are saying. It is the same shape of job every week, it goes to an internal audience (not to customers), and getting a detail slightly wrong is annoying but fixable — you would notice and send a correction.

If that restatement is off in any way, tell the advisor and we will re-run the classification.

---

## Why this level

Each reason below names the **factor** that drove it and the **source** that backs it. Full links are in [Sources](#sources).

- **Verifiability — the top lever (V2: checkable, but you must read it).** You *can* tell whether a weekly summary is fair and accurate, but only by skimming it against the actual feedback — it is not something a machine can score as simply right or wrong. That "yes, but you have to read it" level points to *supervise*, not fully hands-off ([karpathy-verifiability], [mindstudio-map]).
- **Consumption — humans read this, but post-send audit is enough for the sample task.** The team reads the email, so the workflow needs review, but because the audience is internal and mistakes are easy to correct, that review can be a sample audit plus a recall window rather than pre-send approval. If the user says they must read every email before it leaves, Stage D becomes HUMAN-IN-THE-LOOP instead ([mindstudio-map], [sheridan-verplank]).
- **Reversibility / cost of error — low and recoverable.** If a summary misses a theme or overstates one, you send a quick follow-up. Nothing irreversible happens, which is what keeps this out of "approve every step" territory ([parasuraman-2000], [openai-agents-guide]).
- **Stakes / risk — low to moderate, internal only.** The audience is your own team, not customers or regulators. The downside of a mistake is a moment of confusion, not financial or legal harm ([anthropic-autonomy], [openai-agents-guide]).
- **People-impact — none.** This summary does not decide anything about a specific individual (no hiring, credit, discipline, medical, or legal call), so the regulatory floor that would force human approval does not apply here ([gdpr-22], [eu-ai-act-14]).
- **Specifiability — mostly mappable.** "Read this week's feedback, group it into themes, flag anything urgent, write 5–8 bullet points" is close to a flowchart. A clearly specifiable, repeatable job is a strong fit for an automated workflow ([anthropic-agents]).
- **Volume / frequency — recurring, every week.** Because it happens on a regular cadence, it is worth investing in automation rather than just brainstorming with AI ad hoc ([zwingmann-aug]).
- **Creativity / taste — low.** A faithful, readable summary is the goal; it does not depend on your personal voice or original ideas, so it does not need to stay a hands-on creative task ([zwingmann-aug], [augmentation-paradox]).
- **Reachability — can AI even generate this? (R1: recombining existing info).** This summary just recombines and re-expresses feedback that already exists; it needs no brand-new idea that lies outside what AI has already seen, so it sits well inside what AI can actually generate ([chollet-measure]). (Aside: reachability is a *separate* axis from verifiability — it asks whether the target answer is even inside what AI can produce, not whether you can check it. If a task ever needed genuinely novel, out-of-distribution output — a real R3 leap, of which an original cross-disciplinary synthesis is just one example — that part would have to be human-originated no matter how easy the result is to check.)
- **Supervisability — strong.** Weekly cadence means you have ample time to monitor and step in. You are not stuck in the unstable middle where an alert demands an instant human reaction ([sae-j3016]).
- **AI reliability on this task type — good.** Summarizing and theme-grouping text is one of the things current AI does reliably, which supports granting it real autonomy here ([parasuraman-2000]).
- **Motivation / ownership — low (happy to delegate).** This is a routine reporting chore, not identity-defining work you want to keep your hands on, so there is no ownership reason to hold it back at the human-led level ([lubars-tan]).

**The one factor that keeps you on the loop:** verifiability is V2 and the output is human-consumed — so the AI can run the job, but you keep sample audits, a recall window, and a stop switch. That is exactly HUMAN-ON-THE-LOOP. If you require a read-before-send gate, use HUMAN-IN-THE-LOOP for the send stage instead.

---

## Stage breakdown

Most tasks split into stages, and the stages can sit at different levels. Classify the **overall** task by its **highest-stakes stage**, but automate the easy stages aggressively ([parasuraman-2000]).

| Stage | What happens | Level for this stage | Notes |
| --- | --- | --- | --- |
| **(a) Gather info** | Pull the week's feedback from tickets, surveys, reviews, inbox | **FULL AUTOMATION** | Mechanical collection; let it run unattended ([anthropic-agents]). |
| **(b) Analyze / draft** | Group into themes, flag urgent items, write the email draft | **HUMAN-ON-THE-LOOP** | AI drafts on its own; you spot-check ([karpathy-verifiability]). |
| **(c) Decide** | Decide whether routine content is ready to share | **HUMAN-ON-THE-LOOP** | AI applies the rule; you audit the log and recall if needed ([sheridan-verplank]). |
| **(d) Act / execute** | Send the email to the team | **HUMAN-ON-THE-LOOP** | Low stakes + internal, so auto-send with a short recall window and sample audit is enough ([sae-j3016]). |

**Stage-splitting opportunity:** automate gather + draft completely, and let routine internal sends run with recall/audit. If you require pre-send reading, or if you ever start sending **externally to customers**, the act stage jumps to HUMAN-IN-THE-LOOP (approve each one) because the stakes rise.

---

## Recommended setup

**Tooling level: a predefined workflow** (not just a one-off prompt, not yet a fully autonomous agent).

A *predefined workflow* means a fixed, repeatable sequence of steps you set up once and reuse, versus a single chat prompt (too manual for a weekly job) or an autonomous agent that decides its own steps (more power than this needs) ([anthropic-agents]).

**Build this first (smallest useful version):**
1. One place to drop or auto-collect the week's feedback (a folder, sheet, or shared doc).
2. One saved, reusable prompt that turns that feedback into the summary email (see starter prompts below).
3. A habit: audit the weekly log and recall or pause when the sample check fails.

Get that loop working by hand for a couple of weeks before you connect any pieces on a schedule.

---

## Guardrails & checkpoints

- **Recall/audit gate:** after send, skim 3-5 source items against the summary and use the recall/pause path if it missed something.
- **Urgent-flag rule:** the prompt must surface anything that looks like an urgent complaint or a churn risk at the top, so a fast skim still catches the important things.
- **Source-grounding rule:** instruct the AI to summarize *only* from the feedback provided and to say "no clear signal" rather than invent themes.
- **Stop condition:** if two summaries in a row miss something you caught, pause the automation and tighten the prompt before continuing.
- **Scope limit:** internal team audience only. Sending to customers is out of scope for this plan.

---

## Start-small graduation plan

Autonomy is earned, not assumed. Start cautious and let the AI prove itself before you loosen the reins ([hitl-hotl]).

- **Phase 1 — Draft & approve (calibration only).** Start at HUMAN-IN-THE-LOOP: you trigger the run, read the whole draft, edit if needed, then send. Goal: confirm the summaries are consistently accurate.
- **Phase 2 — Scheduled with recall.** Move to HUMAN-ON-THE-LOOP: let it send on a schedule with a delay/recall window, then sample-check the result.
- **Phase 3 — Audit rhythm.** Keep the scheduled run, review the log and a small sample each week, and pause if quality drops. This is the comfortable home for HUMAN-ON-THE-LOOP.
- **Phase 4 — Fuller automation (optional).** If after months it is reliably accurate and the stakes stay low, you could let routine weeks send automatically while you audit periodically — moving the *act* stage toward FULL AUTOMATION. Revisit this only with real track record ([anthropic-autonomy]).

Re-evaluate whenever the inputs, audience, or stakes change.

---

## Example starter prompts

**Prompt 1 — The weekly summary (main workhorse):**

```text
You are helping an operations lead write an internal weekly customer-feedback summary. Below is all the customer feedback from the past week (support tickets, survey replies, reviews, inbox messages). Group it into 4–7 clear themes ordered by how often they came up. For each theme give a one-line description and a rough count or "several / many." Put any urgent complaints or churn risks in a separate "Needs attention" section at the very top. Use only what is in the feedback — if a theme is unclear, say so instead of guessing. Keep it skimmable: short bullets, plain language, no jargon. End with a one-sentence overall mood read. Feedback: [paste here]
```

**Prompt 2 — Turn the summary into the email:**

```text
Take the summary below and format it as a short internal team email. Friendly, professional subject line. Lead with anything urgent. Keep the whole email under 200 words so people actually read it. Summary: [paste Prompt 1 output here]
```

**Prompt 3 — Self-check before you send:**

```text
Review this draft summary against the raw feedback. List anything important in the feedback that the summary left out or overstated. If nothing is missing, say "Looks faithful." Draft: [paste] Raw feedback: [paste]
```

---

## Risks to watch / when to pull back

- **Invented or softened themes.** AI can smooth over a sharp complaint. Prompt 3 helps catch this; keep using it until you trust the drafts.
- **Missed urgent items.** A buried angry customer is the costliest miss. The "Needs attention" section is your safety net — verify it each week early on.
- **Drift over time.** If your feedback channels or audience change, the old prompt may quietly underperform. Re-run this advisor when the inputs change.
- **Pull back to HUMAN-IN-THE-LOOP (approve each step) if:** the email ever goes to customers, starts driving real decisions, or you notice repeated factual slips. Rising stakes mean more human gating ([openai-agents-guide], [parasuraman-2000]).

---

## Sources

- [karpathy-verifiability] — Andrej Karpathy, *The Verifiability Thesis* — https://karpathy.bearblog.dev/verifiability/
- [mindstudio-map] — MindStudio, *Karpathy Verifiability Framework: Decide What to Automate* — https://www.mindstudio.ai/blog/karpathy-verifiability-framework-decide-what-to-automate-workflow
- [anthropic-agents] — Anthropic, *Building Effective Agents* — https://www.anthropic.com/research/building-effective-agents
- [anthropic-autonomy] — Anthropic, *Measuring AI Agent Autonomy in Practice* — https://www.anthropic.com/research/measuring-agent-autonomy
- [openai-agents-guide] — OpenAI, *A Practical Guide to Building Agents* — https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
- [sheridan-verplank] — Sheridan and Verplank, *Levels of Automation* — https://petrowiki.org/Levels_of_automation
- [parasuraman-2000] — Parasuraman, Sheridan & Wickens (2000), *A Model for Types and Levels of Human Interaction with Automation* — https://pubmed.ncbi.nlm.nih.gov/11760769/
- [lubars-tan] — Lubars & Tan, NeurIPS 2019, *Towards a Framework of Task Delegability* — https://arxiv.org/abs/1902.03245
- [gdpr-22] — EU, *GDPR Article 22: Automated individual decision-making* — https://gdpr-info.eu/art-22-gdpr/
- [eu-ai-act-14] — EU, *EU AI Act Article 14: Human Oversight* — https://artificialintelligenceact.eu/article/14/
- [sae-j3016] — ANSI Blog, *SAE Levels of Driving Automation (J3016)* — https://blog.ansi.org/ansi/sae-levels-driving-automation-j-3016-2021/
- [zwingmann-aug] — Tobias Zwingmann, *AI Augmentation vs AI Automation* — https://blog.tobiaszwingmann.com/p/ai-augmentation-vs-ai-automation
- [augmentation-paradox] — Raisch & Krakowski, *The Automation-Augmentation Paradox* — https://journals.aom.org/doi/10.5465/amr.2018.0072
- [hitl-hotl] — ByteBridge, *From Human-in-the-Loop to Human-on-the-Loop* — https://bytebridge.medium.com/from-human-in-the-loop-to-human-on-the-loop-evolving-ai-agent-autonomy-c0ae62c3bf91
- [chollet-measure] — François Chollet (2019), *On the Measure of Intelligence* — https://arxiv.org/abs/1911.01547

---

## How to use this file

This is a **project brief, not just a summary.** Hand the whole file to Claude Code, OpenAI Codex, or any AI builder and say *"build this automation, following the plan."* Everything it needs is here:

- **What to build** — the Recommended setup (tooling level + what to build first).
- **The working parts** — the Example starter prompts, ready to paste.
- **The limits to respect** — the Guardrails & checkpoints, plus the verdict level (how much the AI may do on its own vs. where you stay in the loop).
- **How to grow it** — the Start-small graduation plan.

Keep it in your project folder and update it as you learn; re-run the advisor if the task's stakes, audience, or nature change.

---

# How to adapt this template

**This is a project-starter file.** The example above is a fully filled sample for the task *"Weekly customer-feedback summary email for the team."* When the advisor generates a real report, it replaces the example content but keeps the same sections, in the same order. Use this section as the checklist.

**Replace, in this order:**

1. **Title + intro blockquote** — name the user's actual task; keep the "this file starts your automation project" framing.
2. **Header fields** — Date and the one-line task summary. (The persona is INTERNAL only — infer it to tailor the conversation and pick scaffolds, but do NOT print it in the report.)
3. **Verdict** — exactly one of the four buckets, with its color/label and a one-sentence plain meaning. Use the exact labels: **FULL AUTOMATION (Human-out-of-the-loop)**, **HUMAN-ON-THE-LOOP (Supervise and intervene)**, **HUMAN-IN-THE-LOOP (Approve each step)**, **INTERACTIVE / AUGMENTATION (Human leads, AI assists)**. Suggested colors: green / blue / amber / purple respectively. A **Two-axis map** section follows the Verdict — fill its small table (verifiability × reachability per stage); the HTML renders the same thing as a quadrant chart.
4. **Task as understood** — restate the task in plain language and invite correction.
5. **Why this level** — go factor by factor. **Every** reason must name the factor and cite at least one source key in [brackets]. Use only the keys listed in Sources. The factor list now also includes **Reachability (R1/R2/R3)** — can AI even *generate* the desired answer, or does it lie outside what the model can produce? — which is captured by interview question **Q8** and is independent of verifiability. R3 (genuine frontier novelty the user wants) pushes a task to INTERACTIVE / AUGMENTATION unless the people-impact floor applies; in that case, use HUMAN-IN-THE-LOOP plus an augmentation note. R2 keeps automation possible but warns the output will regress toward the average unless a human shapes it.
6. **Stage breakdown** — fill the gather / analyze / decide / act rows; mark where the task splits across levels; classify the overall task by its highest-stakes stage.
7. **Recommended setup** — pick the tooling level (single prompt / predefined workflow / autonomous agent) and say what to build first.
8. **Guardrails & checkpoints** — the human gates, limits, and stop-conditions for this specific task.
9. **Start-small graduation plan** — phased path from cautious to more autonomous, biased to caution.
10. **Example starter prompts** — 1–3 ready-to-paste prompts tailored to the task. Put each in a fenced code block (```), so MD viewers (and the HTML's click-to-copy) make them easy to copy.
11. **Risks to watch / when to pull back** — what could go wrong and the trigger to add more human oversight.
12. **Sources** — list only the citation keys actually used, each as [key] — Author/Org, *Title* — URL. Do not invent URLs.

**Rules to keep:**
- Use the **exact** four bucket labels everywhere — never paraphrase them.
- Every judgment in *Why this level* and the *Stage breakdown* carries a cited source key.
- Plain language for non-developers; explain any term in one line.
- Bias to caution: autonomy is earned, and the report should invite re-evaluation as data accrues.
- Keep the same section order as above so the matching HTML report lines up one-to-one.
