# Automation Level Plan: Auto-triage & route inbound support tickets

> **This file starts your automation project.** It captures what you want AI to do, how much you should stay involved, and the first concrete steps to build it. Keep it in your project folder and update it as you learn.

**Date:** 2026-06-06
**Task (one line):** Automatically read, tag, prioritize, and route every incoming support ticket — and auto-close obvious spam and duplicates — so your team only handles real, correctly-sorted tickets.

---

## Verdict

### 🔵 HUMAN-ON-THE-LOOP (Supervise and intervene)

**What this means in one sentence:** The AI sorts, prioritizes, routes, and auto-closes the obvious-junk tickets on its own; you skim a daily audit log, spot-check a sample, and can reopen or re-route anything in seconds.

> The four levels, most-autonomous to most-human, are:
> **1. FULL AUTOMATION (Human-out-of-the-loop)** · **2. HUMAN-ON-THE-LOOP (Supervise and intervene)** · **3. HUMAN-IN-THE-LOOP (Approve each step)** · **4. INTERACTIVE / AUGMENTATION (Human leads, AI assists)**
> Your task sits at level **2**.

---

## The two axes — verifiability × reachability

We judge with two *independent* questions — **Verifiability** (can you cheaply check the output?) and **Reachability** (can AI even generate it at all?). Top-right (both high) is the automation zone. The HTML report draws this as a quadrant chart with each stage plotted; here is the same thing as a table.

| Stage | Verifiability | Reachability | Where it sits |
| --- | --- | --- | --- |
| (a) Gather (ingest the ticket) | High (objective) | High (R1) | Automation zone |
| (b) Analyze / classify (topic, priority, tags) | Medium (must read to confirm) | High (R1) | AI acts, human audits |
| (c) Decide (which queue / auto-close?) | Medium (must read to confirm) | High (R1) | AI acts, human audits |
| (d) Act (move to queue / close) | Medium (reversible) | High (R1) | AI acts, human audits |

Every stage is **reachable** (sorting existing text is exactly what AI does well — R1), but classification is only checkable *after reading* (V2), so the task lands one notch left of "full automation" → **HUMAN-ON-THE-LOOP** ([karpathy-verifiability], [chollet-measure]).

---

## Task as understood

Tickets arrive all day from several channels (email, web form, in-app). Right now a person reads each one, decides what it's about and how urgent it is, tags it, and drops it into the right queue — and deletes the spam and duplicates. You want AI to do that sorting automatically and at volume: read every ticket, classify topic and priority, apply tags, route it to the correct team, and auto-close the obvious junk. Your team then works only real, pre-sorted tickets. A misroute is annoying but cheap — you (or the receiving agent) just re-route it. The AI does *not* reply to customers; humans still write the answers.

If that restatement is off in any way, tell the advisor and we will re-run the classification.

---

## Why this level

Each reason below names the **factor** that drove it and the **source** that backs it. Full links are in [Sources](#sources).

- **Verifiability — the top lever (V2: checkable, but you must read it).** You *can* tell whether a ticket was routed correctly, but only by reading it — categories aren't a single machine-scored right/wrong. That "yes, but you have to read it" level argues for *supervise*, not hands-off ([karpathy-verifiability], [mindstudio-map]).
- **Consumption — mostly auto-consumed, with a human audit.** Routed tickets flow straight into team queues without a human reading each one, which is what *allows* autonomy. But you read a daily audit log, so a person still lays eyes on the aggregate ([mindstudio-map]).
- **Reversibility / cost of error — low and recoverable.** A misrouted or wrongly-closed ticket is reopened or re-routed in seconds. Nothing irreversible happens, which is exactly what keeps this out of "approve every step" territory ([parasuraman-2000], [openai-agents-guide]).
- **Act-then-notify with a veto window.** The AI acts first (routes/closes) and you can override after the fact via the audit log — the classic supervise-and-intervene shape, distinct from approve-before-act ([sheridan-verplank]).
- **Stakes / risk — low to moderate.** The worst routine case is a slow first response, not financial or legal harm — as long as urgent/safety/legal tickets are escalated, never auto-closed (see guardrails) ([anthropic-autonomy], [openai-agents-guide]).
- **People-impact — none (as scoped).** Routing a ticket is a decision about *content*, not a consequential decision *about a person*. The regulatory floor that would force human approval is not triggered — but it *would* be if the AI started denying refunds or flagging users for bans (see Risks) ([gdpr-22], [eu-ai-act-14]).
- **Specifiability — mostly mappable.** "Read ticket → classify topic & priority → tag → route → close if spam/dupe" is close to a flowchart, a strong fit for a fixed workflow ([anthropic-agents]).
- **Volume / frequency — high and continuous.** Many tickets a day make this clearly worth automating rather than handling ad hoc ([zwingmann-aug]).
- **Creativity / taste — none.** Correct, consistent sorting is the goal; it depends on no personal voice or originality ([zwingmann-aug]).
- **Reachability — can AI even generate this? (R1: recombining existing info).** Classifying and tagging text that already exists is squarely inside what AI can produce; it needs no brand-new, out-of-distribution idea ([chollet-measure]). (Aside: reachability is a *separate* axis from verifiability — it asks whether the answer is even inside what AI can generate. Work needing genuine novelty — a new method, a paradigm shift, an original cross-field synthesis — would have to be human-originated no matter how easy it is to check.)
- **Supervisability — strong.** Tickets are async and reviewable in bulk; you have time to audit and step in before harm spreads. You are not stuck in the unstable middle where a human must react instantly ([sae-j3016]).
- **AI reliability on this task type — good.** Text classification and routing is something current AI does reliably, which supports granting it real autonomy here ([parasuraman-2000]).
- **Motivation / ownership — low (happy to delegate).** Triage is a chore, not identity-defining work, so there is no ownership reason to keep it hands-on ([lubars-tan]).

**The one factor that keeps you on the loop (not hands-off):** verifiability is V2 — routing is only checkable after reading — and a wrong auto-close could bury a real issue. So the AI can run the whole pipeline, but a daily human audit (and escalation rules) stays in place. That is exactly HUMAN-ON-THE-LOOP.

---

## Stage breakdown

Most tasks split into stages, and the stages can sit at different levels. Classify the **overall** task by its **highest-stakes stage**, but automate the easy stages aggressively ([parasuraman-2000]).

| Stage | What happens | Level for this stage | Notes |
| --- | --- | --- | --- |
| **(a) Gather info** | Ingest tickets from email / form / in-app | **FULL AUTOMATION** | Mechanical collection; let it run unattended ([anthropic-agents]). |
| **(b) Analyze / draft** | Classify topic & priority, apply tags | **HUMAN-ON-THE-LOOP** | AI labels on its own; you audit a sample ([karpathy-verifiability]). |
| **(c) Decide** | Pick the queue; decide spam/duplicate | **HUMAN-ON-THE-LOOP** | AI decides; low-confidence cases divert to a human queue. |
| **(d) Act / execute** | Move to the queue; auto-close junk | **HUMAN-ON-THE-LOOP** | Acts then notifies; everything reversible via the audit log. |

**Stage-splitting opportunity:** start more cautious by keeping **auto-close OFF** (flag-only) — the AI proposes "spam/duplicate" and *you* confirm closes (that one stage runs at **HUMAN-IN-THE-LOOP**) until you trust it. Routing can run on-the-loop from day one because it's so easily reversed. And certain categories (legal, safety, security, VIP) should **never** auto-close and always escalate to a human — see guardrails.

---

## Recommended setup

**Tooling level: a predefined workflow** (a fixed classify-and-route pipeline), not a free-roaming agent.

A *predefined workflow* is a fixed, repeatable sequence you set up once and reuse — the right fit because your steps are stable and writable as a flowchart. Reserve a fully autonomous agent for tasks whose steps change each time ([anthropic-agents]).

**Build this first (smallest useful version):**
1. One inbox/intake that collects all incoming tickets into a single stream.
2. One classifier prompt that returns: topic, priority, tags, suggested queue, a spam/duplicate flag, **and a confidence score** (see starter prompts below).
3. A routing rule: high-confidence → auto-route; low-confidence → a "needs human" queue.
4. A daily audit digest dropped in front of you each morning.

Run it in "flag-only" mode (it suggests, you confirm) for a week or two before letting it route and close on its own.

---

## Guardrails & checkpoints

- **Confidence threshold:** below a set confidence, the ticket is *not* auto-handled — it diverts to a human queue instead of being guessed.
- **Hard-escalation rules:** anything tagged legal, safety, security, payment dispute, or VIP is **never** auto-closed and is routed to a human immediately, regardless of confidence.
- **Daily audit log:** every auto-action is logged with a one-click reopen / re-route. You skim it each morning.
- **Sample audit:** review a random small percentage of auto-routed tickets weekly to measure accuracy, even when nothing looks wrong.
- **No auto-reply to customers:** the AI sorts; it does not answer. Sending a customer-facing reply would raise the stakes to HUMAN-IN-THE-LOOP.
- **Stop switch:** one obvious way to pause the whole pipeline — you stay in command and can shut it down ([eu-ai-act-14]).

---

## Start-small graduation plan

Autonomy is earned, not assumed. Start cautious and let the AI prove itself before you loosen the reins ([hitl-hotl]).

- **Phase 1 — Flag-only (start here).** AI suggests topic/priority/queue and a spam flag; a human confirms every routing and close. Goal: confirm the labels are consistently accurate. *(This phase runs at HUMAN-IN-THE-LOOP.)*
- **Phase 2 — Auto-route, audit daily.** Once labels are reliably right, let it route automatically with a daily audit log and reopen button. Keep closes manual. *(This is your recommended steady state — HUMAN-ON-THE-LOOP.)*
- **Phase 3 — Auto-close the obvious junk.** Add auto-close for high-confidence spam/duplicates only; widen the audit interval as accuracy holds. Keep the escalation rules and stop switch forever.
- **Phase 4 — Lighter audits (optional).** After a long clean track record, move from daily to periodic audits — but never remove the escalation rules or the human queue for low-confidence tickets ([anthropic-autonomy]).

Re-evaluate whenever your channels, ticket mix, or stakes change.

---

## Example starter prompts

**Prompt 1 — Classify & route a ticket (the workhorse):**

```text
You are a support-ticket triage assistant. Read the ticket below and return JSON only:
{
  "topic": one of [billing, bug, how-to, account, feature-request, abuse, other],
  "priority": one of [urgent, normal, low],
  "tags": [short keywords],
  "suggested_queue": which team should handle it,
  "spam_or_duplicate": true/false,
  "confidence": 0.0-1.0,
  "escalate": true/false  // true if legal, safety, security, payment dispute, or VIP
}
Rules: If you are not confident (confidence < 0.8), set suggested_queue to "needs-human".
Never mark a ticket spam_or_duplicate if escalate is true. Use only what the ticket says.

TICKET:
[paste the ticket here]
```

**Prompt 2 — Daily audit digest (your supervision view):**

```text
Below is everything the triage workflow did automatically in the last 24 hours.
Produce a short audit digest:
1. Counts by topic, priority, and queue.
2. A list of every ticket it AUTO-CLOSED, with one line each, so I can scan for mistakes.
3. A list of low-confidence (<0.8) tickets sent to "needs-human".
4. Anything that looks like a possible misroute or a buried urgent issue.
Keep it skimmable.

ACTIONS LOG:
[paste the day's triage actions here]
```

**Prompt 3 — Spot-check helper (measure accuracy):**

```text
Here are 20 randomly sampled tickets and the queue/priority the workflow assigned each.
For each, say AGREE or DISAGREE with the routing and priority, and if you disagree, give
the correct one in a few words. End with an accuracy percentage. Be strict.

SAMPLE:
[paste sampled tickets + their assigned routing here]
```

---

## Risks to watch / when to pull back

- **A buried urgent ticket.** The costliest miss is an urgent or safety issue auto-closed or mis-prioritized. The hard-escalation rules and the daily auto-close review are your safety net — test them monthly with a planted example ([openai-agents-guide]).
- **Over-aggressive auto-close.** If real tickets get closed as "duplicate," tighten the confidence threshold and keep closes manual longer. Reopening is cheap, but only if you catch it in the audit ([karpathy-verifiability]).
- **Drift over time.** As your product or customer mix changes, old categories quietly underperform. Re-run a spot-check (Prompt 3) monthly and re-tune ([parasuraman-2000]).
- **Pull back to HUMAN-IN-THE-LOOP (approve each step) if:** the workflow starts taking customer-facing actions (auto-replies, refund approvals) or decisions *about people* (flagging users for bans) — that crosses the people-impact floor and the stakes rise ([gdpr-22], [openai-agents-guide]).

---

## Sources

- [karpathy-verifiability] — Andrej Karpathy, *The Verifiability Thesis* — https://karpathy.bearblog.dev/verifiability/
- [mindstudio-map] — MindStudio, *Karpathy Verifiability Framework: Decide What to Automate* — https://www.mindstudio.ai/blog/karpathy-verifiability-framework-decide-what-to-automate-workflow
- [anthropic-agents] — Anthropic, *Building Effective Agents* — https://www.anthropic.com/research/building-effective-agents
- [anthropic-autonomy] — Anthropic, *Measuring AI Agent Autonomy in Practice* — https://www.anthropic.com/research/measuring-agent-autonomy
- [openai-agents-guide] — OpenAI, *A Practical Guide to Building Agents* — https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
- [parasuraman-2000] — Parasuraman, Sheridan & Wickens (2000), *A Model for Types and Levels of Human Interaction with Automation* — https://pubmed.ncbi.nlm.nih.gov/11760769/
- [sheridan-verplank] — Sheridan & Verplank (1978), *Levels of Automation* — https://petrowiki.org/Levels_of_automation
- [sae-j3016] — ANSI Blog, *SAE Levels of Driving Automation (J3016)* — https://blog.ansi.org/ansi/sae-levels-driving-automation-j-3016-2021/
- [zwingmann-aug] — Tobias Zwingmann, *AI Augmentation vs AI Automation* — https://blog.tobiaszwingmann.com/p/ai-augmentation-vs-ai-automation
- [lubars-tan] — Lubars & Tan, NeurIPS 2019, *Towards a Framework of Task Delegability* — https://arxiv.org/abs/1902.03245
- [gdpr-22] — EU, *GDPR Article 22: Automated individual decision-making* — https://gdpr-info.eu/art-22-gdpr/
- [eu-ai-act-14] — EU, *EU AI Act Article 14: Human Oversight* — https://artificialintelligenceact.eu/article/14/
- [hitl-hotl] — ByteBridge, *From Human-in-the-Loop to Human-on-the-Loop* — https://bytebridge.medium.com/from-human-in-the-loop-to-human-on-the-loop-evolving-ai-agent-autonomy-c0ae62c3bf91
- [chollet-measure] — François Chollet (2019), *On the Measure of Intelligence* — https://arxiv.org/abs/1911.01547

---

## How to use this file

This is a **project brief, not just a summary.** Hand the whole file to Claude Code (or any AI builder) and say *"build this automation, following the plan."* Everything it needs is here:

- **What to build** — the Recommended setup (tooling level + what to build first).
- **The working parts** — the Example starter prompts, ready to paste.
- **The limits to respect** — the Guardrails & checkpoints, plus the verdict level (how much the AI may do on its own vs. where you stay in the loop).
- **How to grow it** — the Start-small graduation plan.

Keep it in your project folder and update it as you learn; re-run the advisor if the task's stakes, audience, or nature change.
