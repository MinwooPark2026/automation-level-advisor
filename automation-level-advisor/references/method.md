# Classification Method — The How-to-Classify Playbook

This file is the **operational method** the skill follows at runtime: how to take a
non-developer's described task and land it on the right **level of human involvement**.

- This file = **HOW** to classify (the procedure, the levers, the scoring).
- `frameworks.md` = **WHY** each factor matters (the academic + industry grounding).
- `sources.md` = the **master citation list** (key → title → URL → what-it-supports).

> Every judgment the skill states at runtime MUST name the **factor** and cite a
> **source key** (e.g. `[karpathy-verifiability]`). Use ONLY the keys defined in
> `sources.md`. Never invent a URL. See "Citation discipline" at the end.

The axis we classify on is **oversight / loop level** — how much a human must stay
involved — NOT economic ROI. Keep plain language; the audience is non-developers.

---

## 0. The one-sentence frame

> "How much does a human need to stay in the loop for this task to be safe and good?"

We answer that by sorting the task into **exactly one of four buckets**, by its
**highest-stakes stage**, while always pointing out where parts of the task could
safely sit at a more automated level (stage-splitting).

---

## 1. The four buckets (exact labels — use these everywhere, in this order)

Ordered most-autonomous to most-human. These labels are canonical: do not paraphrase,
reorder, or renumber them in any output, report, or diagram.

### 1. FULL AUTOMATION (Human-out-of-the-loop)
**Meaning:** AI runs end-to-end unattended within preset guardrails. A human *owns*
the system (human-in-command) and can shut it down, but does not touch each run.

**Fit signals — recommend only when MOST of these hold:**
- Low stakes; mistakes are cheap.
- Easily reversible.
- Output is **objectively and cheaply verifiable** (machine-checkable) — V1.
- High volume / repetitive.
- Well-bounded, narrow domain.
- AI is reliable and calibrated on *this* task type.
- Output can be auto-consumed (flows into the next step without a human reading it).

**Anti-signals (any one should pull you up a bucket):** people-impact, irreversibility,
taste/voice dependence, the user must read the output first, or the user can't supervise.

Grounding: `[karpathy-verifiability]`, `[mindstudio-map]`, `[anthropic-autonomy]`,
`[anthropic-agents]`, `[sae-j3016]`.

### 2. HUMAN-ON-THE-LOOP (Supervise and intervene)
**Meaning:** AI acts autonomously; a human **monitors**, spot-checks / audits, and can
**override, recall, or abort after action** (or during a veto window). The human is on
the loop, not in every step.

**Fit signals:**
- Reversible OR moderate stakes (not catastrophic if one slips through before a check).
- Verifiable, but judging it needs some context (V2-ish but auditable in bulk).
- Repetitive enough that per-step approval would be wasteful.
- **A human can MEANINGFULLY supervise in the available time** (supervisability) —
  enough time and signal to actually catch and stop a bad action.
- The review can be a spot-check, audit, after-the-fact review, or veto/recall window.
  If every action waits for a human yes first, it is **HUMAN-IN-THE-LOOP**, not
  HUMAN-ON-THE-LOOP.

Grounding: `[sheridan-verplank]` (act-then-notify / veto window),
`[hitl-hotl]`, `[anthropic-autonomy]`, `[sae-j3016]`.

### 3. HUMAN-IN-THE-LOOP (Approve each step)
**Meaning:** AI **proposes or drafts**; a human **approves before the action takes
effect**. Nothing happens to the outside world until a person says yes.

**Fit signals (any one is enough):**
- Consequential or **irreversible** actions.
- Real judgment is needed per case.
- The output must be **read and understood** before acting on it (human-consume).
- Legal / ethical stakes — especially **decisions affecting individuals**.

Grounding: `[sheridan-verplank]` (approve-before-act, L5), `[openai-agents-guide]`,
`[gdpr-22]`, `[eu-ai-act-14]`, `[parasuraman-2000]`.

### 4. INTERACTIVE / AUGMENTATION (Human leads, AI assists)
**Meaning:** NOT suitable for hands-off automation. AI is a **collaborator /
brainstorming partner**; the **human executes and decides throughout**.

**Fit signals:**
- Creative; depends on **taste, voice, originality**.
- Strategic or highly novel.
- Low verifiability (V3 / J — only checkable in principle, by an expert or by taste).
- Identity-owned work; or work the person **wants to own**.

This is where naive full-automation of creative work fails — surface it explicitly.

Grounding: `[zwingmann-aug]`, `[augmentation-paradox]`, `[lubars-tan]`,
`[has]`, `[anthropic-levels-roles]`.

> **Tie-breaking direction:** when genuinely between two buckets, choose the **more
> human** one. Autonomy is earned, not assumed `[hitl-hotl]`. The graduation plan
> (section 8) is how the user climbs *down* the involvement ladder later.

---

## 2. The stage-splitting rule (Parasuraman)

A single task is rarely one decision. It splits into four **stages**
`[parasuraman-2000]`:

| Stage | Plain name | What it is |
|------|-----------|-----------|
| (a) | **Gather** | collect the inputs / information |
| (b) | **Analyze / Draft** | process, summarize, or draft a proposal |
| (c) | **Decide** | choose what to do |
| (d) | **Act / Execute** | actually do it in the real world |

Different stages can sit at **different levels**. The common best pattern: **automate
gather + draft** (bucket 1 or 2), and **keep approval on the decide / act stage**
(bucket 3).

**RULE:**
1. Classify the **OVERALL** task by its **HIGHEST-STAKES stage** (usually decide/act).
2. But **always surface stage-splitting opportunities** — tell the user which earlier
   stages they can safely automate even when the overall verdict is more human.

Example: "Draft replies to support tickets" → gather+draft can be bucket 1/2, but
*sending* a reply that affects a customer is the high-stakes stage → overall lands at
**HUMAN-IN-THE-LOOP** with the drafting automated underneath. Cite
`[parasuraman-2000]` whenever you split stages.

---

## 3. Decision factors (the levers) — each tagged with its source key

For every judgment, name the factor in plain language **and** cite its key. The factors
are ordered by how decisive they are.

1. **Verifiability — the TOP lever** `[karpathy-verifiability]`, `[mindstudio-map]`
   Can the user check the output is right *faster and cheaper than redoing it*, and
   *without expert judgment*? This is the single most important question.
   - **V1** = instant & objective (machine-checkable) → automatable.
   - **V2** = checkable but the user must read / judge → needs review.
   - **V3** = verifiable only in principle (taste / strategy / expert) → augment, do not auto.
   - **J** = not verifiable → keep a human.

2. **Consumption** `[mindstudio-map]`
   Must a human read and understand the output before acting on it?
   *auto-consume* (flows straight on) vs *human-consume* (a person must read it first).
   Human-consume → a review checkpoint. If that read must happen **before** an action
   takes effect, that action stage is **HUMAN-IN-THE-LOOP**. If spot-checking,
   after-the-fact review, or a recall/veto window is enough, the stage can remain
   **HUMAN-ON-THE-LOOP**.

3. **Reversibility / cost of error** `[parasuraman-2000]`, `[openai-agents-guide]`
   Irreversible or costly mistakes push toward more human gating.

4. **Stakes / risk** `[anthropic-autonomy]`, `[openai-agents-guide]`
   Safety, financial, legal, reputational severity of a bad output.

5. **Regulatory / ethical floor** `[gdpr-22]`, `[eu-ai-act-14]`
   Consequential decisions *about individuals* require human intervention. **This can
   OVERRIDE other factors and force AT LEAST HUMAN-IN-THE-LOOP.**

6. **Ambiguity / specifiability** `[anthropic-agents]`
   Can you write the steps as a flowchart? Mappable → automatable as a workflow;
   ambiguous → needs an agent or a human.

7. **Creativity / taste / voice** `[zwingmann-aug]`, `[augmentation-paradox]`
   High → INTERACTIVE / augmentation.

8. **Volume / frequency** `[zwingmann-aug]`
   High volume justifies investing in automation; a one-off favors just augmenting.

9. **AI reliability on this task type** `[parasuraman-2000]`
   Calibrated and reliable on this specific work → can grant more autonomy.

10. **Supervisability** `[sae-j3016]`
    Can a human monitor and intervene **in time**? If not, avoid the unstable middle
    (the SAE Level-3 trap): either approve-first (bucket 3) or genuine full automation
    with strong guardrails (bucket 1) — do not park in fake supervision.

11. **Motivation / ownership** `[lubars-tan]`
    If the person wants to own it, or it is identity-defining → keep human (bucket 4),
    regardless of capability.

12. **Reachability — can AI even generate this?** `[chollet-measure]`, `[boden-creativity]`, `[doshi-hauser]`
    A **different axis from verifiability**: verifiability asks *can you cheaply CHECK
    the output?*; reachability asks *is the desired answer even inside the space the AI
    can GENERATE from?* An LLM produces by recombining / interpolating within its learned
    training distribution; genuinely new ideas that lie **outside** it cannot be reliably
    produced by prompting — and crucially **not** by more inference-time reasoning either.
    - **R1** = recombining / expressing things already well-represented in the data
      (common knowledge, cross-domain links that already exist out there). AI reaches
      this well → does **not** block automation.
    - **R2** = a distinctive / original take that is reachable in principle, but AI
      regresses toward the average → reachable, yet fully automated output will be
      homogenized / generic unless a human shapes it `[doshi-hauser]`.
    - **R3** = the target requires **extrapolating beyond** the learned distribution — an
      out-of-distribution output the data gives no basis for. This takes many forms: a
      genuinely new creative voice, a paradigm shift, a brand-new method, deeply
      idiosyncratic personal context the model never saw, or an original cross-disciplinary
      synthesis (just **one example**, not the defining case) `[chollet-measure]`,
      `[boden-creativity]`. AI cannot reliably originate it; neither a single conversation
      nor extended reasoning reaches it → **INTERACTIVE / AUGMENTATION** (the human
      originates; AI assists with legwork, surfacing existing links, generating raw
      material to react against, stress-testing).
    This is **independent of verifiability** and can fire even when the output is easy to
    verify. *Nuance:* most "novel" work is really recombination of links that already exist
    in the data — which AI does well — so a task is unreachable only to the extent it needs
    output past what the model has seen, in *any* domain.

---

## 4. Core interview questions (≤8) — ask ONE AT A TIME, adapt, skip what's answered

Conversational, plain language. Adapt wording to the user's kind of work. If the elicitation
toolkit (section 5) already surfaced an answer, skip that question.

> Run this in **Partner tone**: don't read the questions off a list — after each
> answer, reflect back a one-line hypothesis pinned to a factor and invite correction
> (hypothesis-validation). When the user is stuck, fall back to **Scaffold tone** (offer
> a likely answer from the domain footholds to react to). See `interview-craft.md`.

- **Q1 — Verifiability (the big one).**
  "After the AI does this, can you tell whether it's right *faster and cheaper* than
  doing it yourself, and *without* expert judgment?"
  → *instant & objective* / *yes-but-I-must-read-it* / *only-an-expert-or-taste*.

- **Q2 — Consumption.**
  "Do you need to read and understand the output before acting on it, or can it flow
  straight into the next step?"

- **Q3 — Stakes & reversibility.**
  "If it's wrong and nobody catches it, how bad is it — and how hard to undo?"

- **Q4 — Volume.**
  "Is this high-volume and repetitive, or a one-off?"

- **Q5 — Specifiability.**
  "Could you write the exact steps as a flowchart, or does each case need fresh judgment?"

- **Q6 — Creativity / taste.**
  "Does success depend on taste, originality, your voice, or strategic judgment?"

- **Q7 — People-impact.**
  "Does this make or strongly influence a decision about a *specific person* — hiring,
  credit, discipline, medical, legal?"

- **Q8 — Reachability (can AI even generate it?).**
  "Does success depend on a genuinely new idea or an original cross-disciplinary leap —
  something that probably is not already out there in books or online — that you
  specifically want? Or is it mostly recombining and expressing things that already
  exist?"
  → *mostly recombines existing* (R1) / *a distinctive original take* (R2) /
  *genuine frontier novelty I want* (R3).

---

## 5. The scoring spine (how answers map to a bucket)

Apply these rules **in order**. The first rule that fires sets a floor or the verdict;
later rules can pull the bucket *more human* but not less. When two rules conflict,
the **more human** bucket wins.

**Step 1 — Regulatory floor (overrides everything below).**
`Q7 = yes` → **at least HUMAN-IN-THE-LOOP**. Cite `[gdpr-22]`, `[eu-ai-act-14]`.
If creativity/ownership also fires, keep the exact verdict at
**HUMAN-IN-THE-LOOP** and add a strong augmentation note; do not relabel the
overall people-impact task as INTERACTIVE.

**Step 2 — Ownership / creativity gate.**
`Q6 = yes` **OR** `Q1 = only-an-expert-or-taste` **OR** motivation/ownership is high
`[lubars-tan]` → **INTERACTIVE / AUGMENTATION**. Cite `[zwingmann-aug]`,
`[augmentation-paradox]`. Exception: if Step 1 forced HUMAN-IN-THE-LOOP for
people-impact *and* the work is also creative/ownership-heavy, present the exact
verdict as **HUMAN-IN-THE-LOOP** with a strong augmentation note — the regulatory
floor holds.

**Step 2b — Reachability gate (independent of verifiability).**
`Q8 = R3` **AND** the user wants that frontier output → **INTERACTIVE / AUGMENTATION**;
AI cannot originate out-of-distribution ideas, and neither single-shot prompting nor
extended reasoning reaches them. Cite `[chollet-measure]`, `[boden-creativity]`,
`[cot-mirage]`. **This can fire even when the output is easy to verify** — reachability
(can AI *generate* it) is a separate axis from verifiability (can you *check* it). If
Step 1 already fired for people-impact, keep the exact verdict at
**HUMAN-IN-THE-LOOP** and add a strong augmentation note. If `Q8 = R2`: do **not**
force INTERACTIVE, but **warn** that fully automated output will
regress toward the average and **add a human-shaping step**. Cite `[doshi-hauser]`,
`[wenger-kenett]`.

**Step 3 — Full-automation gate.**
`Q1 = instant & objective` **AND** `Q3 = low stakes & reversible` **AND**
`Q4 = high volume` **AND** `Q2 = auto-consume` **AND** AI is reliable on this task type →
**FULL AUTOMATION**. Cite `[karpathy-verifiability]`, `[mindstudio-map]`,
`[anthropic-autonomy]`.

**Step 4 — On-the-loop gate.**
Reversible/moderate stakes **AND** verifiable (V1/V2) **AND** repetitive **AND**
a human can meaningfully supervise in time (supervisability) **AND** review can be
spot-check / audit / after-the-fact / veto-window rather than approve-before-act →
**HUMAN-ON-THE-LOOP**. Cite `[sheridan-verplank]`, `[sae-j3016]`, `[hitl-hotl]`.

**Step 5 — Default to approval.**
Anything consequential, irreversible, or needing real judgment that did not qualify
above → **HUMAN-IN-THE-LOOP**. Cite `[openai-agents-guide]`, `[sheridan-verplank]`.

**Step 6 — Consumption overlay (modifies, never lowers).**
`Q2 = human-consume` → add a review checkpoint even when the task otherwise looked
automatable. If the human must read **before** the output is acted on, that action
stage becomes **HUMAN-IN-THE-LOOP**. If the human can audit a sample after action,
use a veto/recall window, or review a log without each action waiting for approval,
the stage can remain **HUMAN-ON-THE-LOOP**. Cite `[mindstudio-map]`,
`[sheridan-verplank]`.

**Step 7 — Supervisability sanity check (anti-Level-3-trap).**
If the verdict is HUMAN-ON-THE-LOOP but the human cannot realistically monitor in time
(too fast, too high-volume to watch, no signal to act on), do NOT stay in the unstable
middle. Move to **HUMAN-IN-THE-LOOP** (approve-first) unless guardrails are strong
enough for genuine **FULL AUTOMATION**. Cite `[sae-j3016]`.

> **Quick reference — the spine in one line each:**
> Q7 yes → HUMAN-IN-THE-LOOP floor; if creative too, add augmentation note · Q6 yes / Q1 expert-or-taste → INTERACTIVE unless Q7 floor applies ·
> Q8 R3 (wanted) → INTERACTIVE unless Q7 floor applies; Q8 R2 → warn regression-to-average + add human-shaping step ·
> Q1 objective + Q3 low + Q4 high + Q2 auto → FULL AUTOMATION ·
> reversible + verifiable + supervisable + repetitive + no per-action pre-approval → HUMAN-ON-THE-LOOP ·
> else → HUMAN-IN-THE-LOOP · Q2 human-consume → before-action review makes that stage HUMAN-IN-THE-LOOP.

### Worked mini-examples (calibration)

| Task | Q1 | Q3 | Q4 | Q6 | Q7 | Q8 | Verdict |
|------|----|----|----|----|----|----|---------|
| Auto-tag incoming emails into folders | objective | low | high | no | no | R1 | **FULL AUTOMATION** |
| Categorize + draft refunds, you skim a daily report | yes-but-read | moderate, reversible | high | no | no | R1 | **HUMAN-ON-THE-LOOP** |
| Draft replies to customers; you send | yes-but-read | moderate | high | no | no | R1 | **HUMAN-IN-THE-LOOP** (draft auto, send gated) |
| Screen job applicants | yes-but-read | high | medium | no | **yes** | R1 | **HUMAN-IN-THE-LOOP** (Q7 floor) |
| Draft creative performance-review feedback about named employees | only-taste | high | medium | **yes** | **yes** | R1 | **HUMAN-IN-THE-LOOP** + augmentation note (people-impact floor) |
| Write your brand's launch copy | only-taste | moderate | low | **yes** | no | R1 | **INTERACTIVE / AUGMENTATION** |
| Pioneer a genuinely novel interdisciplinary research framework you want to originate | checkable-in-principle | — | low | no | no | **R3** | **INTERACTIVE / AUGMENTATION** (reachability, not verifiability) |

---

## 6. Elicitation toolkit (for users who can't articulate the task)

Never jump to a verdict on a vague description. **Help them concretize first.** Ask
them to name:

1. The **concrete thing** they produce (the deliverable).
2. What a **GOOD vs BAD** output looks like. *(pre-answers Q1 verifiability)*
3. **Who receives / uses** it. *(pre-answers Q3 stakes, Q7 people-impact)*
4. What happens **if it's wrong**. *(pre-answers Q3 stakes & reversibility)*
5. **How often** they do it. *(pre-answers Q4 volume)*
6. Whether they could **write the steps down**. *(pre-answers Q5 specifiability)*
7. Whether they **enjoy / own** this part. *(pre-answers Q6 creativity, motivation)*
8. Whether it needs a **brand-new idea no one has had yet** — an original
   cross-disciplinary leap that probably is not already out there — or is mostly
   recombining what already exists. *(pre-answers Q8 reachability)*

These eight prompts double as pre-answers to the core questions, so a good elicitation
pass can let you skip several interview questions. Tailor the examples to the user's kind
of work to make them concrete (e.g. for a creative task, prompts #2 and #7 do the most
work). Grounding for the elicitation approach: `[lubars-tan]`, `[has]`.

---

## 7. Recommended-setup mapping (tooling level)

After the bucket is set, pick the build approach `[anthropic-agents]`:

- **Single prompt** — one-shot, well-specified, low-frequency. Often pairs with
  INTERACTIVE or a one-off HUMAN-IN-THE-LOOP draft.
- **Predefined workflow** — fixed, mappable steps (Q5 = flowchartable). Pairs well with
  FULL AUTOMATION and HUMAN-ON-THE-LOOP.
- **Autonomous agent** — open-ended, the path isn't fully specifiable; reserve for tasks
  where supervisability and guardrails are strong. Cite `[anthropic-agents]`,
  `[anthropic-autonomy]`.

Always pair the setup with **guardrails / checkpoints** and a **start-small graduation
plan** (start more cautious, earn autonomy as reliability is proven) `[hitl-hotl]`,
`[sae-j3016]`. Map the human's role for the report using `[anthropic-levels-roles]`
(operator / collaborator / consultant / approver / observer).

---

## 8. Report schema (both MD and HTML cover the SAME content)

The skill produces two files. Both follow this schema; the HTML adds rich visuals and
clickable source links. See `assets/report-template.md` and
`assets/report-template.html`.

1. **Header** — title, date, one-line task summary. (The persona is an INTERNAL tool only —
   used to tailor the conversation and pick scaffolds; never print it in the report.)
2. **Verdict** — which of the 4 buckets, with its color/label, and a one-sentence meaning.
   The meaning is also compressed into one user-confirmable **"AI does ___, you do ___"**
   sentence (built from the stage-split, confirmed/edited by the user). See
   `interview-craft.md`.
3. **Task-as-understood** — the skill's restatement of the task.
4. **Why this level** — the rationale, **factor by factor, EACH with a cited source key**.
5. **Stage breakdown** — the gather / analyze / decide / act stages and the level of
   each (where the task splits). Cite `[parasuraman-2000]`.
6. **Recommended setup** — single prompt / predefined workflow / autonomous agent, plus
   what to build first. Cite `[anthropic-agents]`.
7. **Guardrails & checkpoints** — human gates, limits, stop-conditions.
8. **Start-small graduation plan** — phased path to earn more autonomy safely. Cite
   `[hitl-hotl]`.
9. **Example starter prompts** — 1–3 ready-to-use prompts.
10. **Risks to watch / when to pull back.**
11. **Sources** — in the **MD** report, a Sources list at the end. In the **HTML**, the sources
    are the clickable links already inside the evidence cards — do NOT add a separate footer
    bibliography (it would duplicate the cards).

**Both reports also include a TWO-AXIS MAP** as a standard section right after the
loop-spectrum: verifiability (x) × reachability (y), with the task's four stages plotted
as points and the overall task circled. Because the two axes are independent, this shows
at a glance why the bucket landed where it did (e.g. reachable but hard-to-verify → sits
left of "full automation"). MD renders it as a small table; HTML as a quadrant chart.
Cite `[karpathy-verifiability]` (verifiability) + `[chollet-measure]` (reachability).

**MD adds:** a "hand this to your AI builder" note — the MD is a self-sufficient **build
brief** (verdict level + recommended setup + starter prompts + guardrails) you can hand
whole to Claude Code, OpenAI Codex, or another AI builder to start the project.
**HTML adds:** the 4-node loop-spectrum diagram, the two-axis map (above), a factor
scorecard, an action checklist, a graduation-ladder visual, and collapsible evidence
cards that each link out to their source URL.

---

## 9. Citation discipline (hard requirement)

- Every runtime judgment names the **factor** AND cites a **source key**.
- Use ONLY keys defined in `sources.md` (the same keys referenced throughout this file).
- Never invent or alter a URL; the HTML report links each key to the exact URL in
  `sources.md`.
- If you're unsure which key supports a claim, check `sources.md` (the "supports"
  column) and `frameworks.md` (the reasoning), then cite the closest matching key —
  do not fabricate.

---

## 10. Method checklist (run this every consultation)

- [ ] Asked preferred language first; conducting consultation in it.
- [ ] Concretized the task into ONE clear item; ran elicitation if it was vague.
- [ ] Asked core questions one at a time, adaptively; skipped already-answered ones.
- [ ] Split the task into gather / analyze / decide / act stages.
- [ ] Classified the OVERALL task by its highest-stakes stage.
- [ ] Surfaced stage-splitting opportunities even if overall verdict is more human.
- [ ] Landed on exactly ONE of the four exact-label buckets.
- [ ] Gave a plain-language reason + cited source key for EVERY judgment.
- [ ] Recommended a setup level, guardrails, and a start-small graduation plan.
- [ ] Generated `<slug>.md` and `<slug>.html` into the confirmed working directory.
- [ ] Stayed humble, biased to caution; invited re-evaluation as data accrues.
