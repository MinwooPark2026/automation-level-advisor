# Frameworks: The Grounding Behind Our Method

This file explains the research and industry thinking that our classification method
rests on. It is written for the skill itself (the orchestration brain) and for any
curious human reader. Each framework gets a plain-language summary, then a short note
on **what it contributes to our method**, tagged with its source key.

Two things to remember while reading:

1. **Our output axis is the oversight / loop level** — how much a human must stay
   involved — not economic ROI. Everything below is selected because it tells us
   *how much human involvement a task needs*, not *whether it pays off*.
2. **We use exactly four buckets, in this order, most-autonomous to most-human:**
   - **1. FULL AUTOMATION (Human-out-of-the-loop)**
   - **2. HUMAN-ON-THE-LOOP (Supervise and intervene)**
   - **3. HUMAN-IN-THE-LOOP (Approve each step)**
   - **4. INTERACTIVE / AUGMENTATION (Human leads, AI assists)**

Every framework below maps onto those four buckets and the decision factors that move a
task between them. The citation keys in brackets are the only sources we cite, and they
all live in `references/sources.md`.

---

## 1. Verifiability — the top lever [karpathy-verifiability, mindstudio-map]

**Plain summary.** Andrej Karpathy's "verifiability thesis" makes one sharp claim: the
single best predictor of whether a task can be safely automated is **how easily you can
check the result**. If you can confirm the AI got it right faster and cheaper than doing
the work yourself — and without needing expert judgment — you can hand more of it over.
If checking is slow, expensive, or requires taste, you cannot safely let go, no matter
how capable the AI looks. MindStudio turns this into a practical map with four grades:

- **V1 — instant & objective** (machine-checkable: the code compiles, the number
  reconciles, the format validates). Strong candidate for hands-off automation.
- **V2 — checkable, but you must read and judge** (a summary is accurate, an email is
  appropriate). Automatable, but a human must review.
- **V3 — verifiable only in principle** (strategy, taste, voice — you only "know" it was
  right much later, or it is a matter of judgment). Augment; do not auto-run.
- **J — not really verifiable** (open-ended judgment with no clear right answer). Keep a
  human firmly in charge.

MindStudio adds a second axis we use directly: **consumption** — does a human have to
*read and understand* the output before anything happens next (human-consume), or does it
flow straight into the next machine step (auto-consume)? Human-consume forces a review
checkpoint even when the output is otherwise verifiable. If the read must happen before
an action takes effect, that action stage is **HUMAN-IN-THE-LOOP**; if after-the-fact
audit, sample review, or a veto/recall window is enough, it can remain
**HUMAN-ON-THE-LOOP**.

**What it contributes to our method.** This is the **primary lever** behind our whole
scoring spine. Our core question Q1 *is* the V1/V2/V3/J ladder, and Q2 *is* the
consumption axis. The mapping is direct: V1 + low stakes + high volume pushes toward
**FULL AUTOMATION**; V2 pushes toward **HUMAN-ON-THE-LOOP** or a review checkpoint;
V3 and J push toward **INTERACTIVE / AUGMENTATION** or **HUMAN-IN-THE-LOOP**. When in
doubt, we ask "can you cheaply check this?" before anything else.

---

## 2. Sheridan & Verplank — the 10 levels of automation [sheridan-verplank]

**Plain summary.** Long before modern AI, Sheridan and Verplank (1978) laid out a
**10-level ladder** describing how much a machine does versus how much it leaves to the
human. The middle rungs are the ones that matter most for us because they pin down the
exact moment of "who gets the final say":

- **Level 5 — approve before acting:** the machine suggests one action and waits for human
  approval before doing it. This is the textbook **HUMAN-IN-THE-LOOP** gate.
- **Level 6 — the veto window:** the machine will act on its own *unless* the human stops
  it within a set time. A timed safety valve.
- **Level 7 — act, then notify:** the machine acts automatically and tells the human
  afterward. This is the boundary into **HUMAN-ON-THE-LOOP** / supervisory territory.

**What it contributes to our method.** It gives us crisp, defensible boundaries between
our buckets. "Approve each step" (bucket 3) = L5. "Supervise and intervene" (bucket 2)
lives around L6–L7: the AI acts first, and the human watches, vetoes, recalls, audits,
overrides, or aborts. If the action waits for a human yes first, it is bucket 3, not
bucket 2. Full automation (bucket 1) sits above this, where notification and override
exist at the *system* level (human-in-command) but not at the per-run level. When we
recommend guardrails like "set a veto window" or "act-then-log," we are choosing a
specific rung on this ladder on purpose.

---

## 3. Parasuraman, Sheridan & Wickens — automate by stage [parasuraman-2000]

**Plain summary.** This influential model (2000) says automation is not one decision. Any
task can be split into **four stages**:

1. **Gather information**
2. **Analyze / draft** (process the information, form options)
3. **Decide** (choose what to do)
4. **Act / execute** (carry it out)

Each stage can sit at a *different* level of automation. You can fully automate gathering
and drafting while keeping a human firmly on the deciding and acting. The authors also
stress that the right level depends on consequences — especially **reliability of the
automation** and the **cost of errors**.

**What it contributes to our method.** This is the backbone of our **stage-splitting
rule**. We decompose the user's task into gather / analyze / decide / act, and we surface
where it can split. Our standard best-pattern recommendation comes straight from here:
**automate gather + draft (bucket 1/2), keep approval on the decide / act stage (bucket
3).** Crucially, our governing rule — *classify the OVERALL task by its highest-stakes
stage* — is grounded here: a task is only as hands-off as its riskiest stage allows, even
if the earlier stages are trivially automatable.

---

## 4. SAE J3016 — graded autonomy and the "Level-3 trap" [sae-j3016]

**Plain summary.** SAE J3016 is the driving-automation standard (the famous "Level 0–5"
of self-driving cars). Two ideas transfer cleanly to AI tasks:

- **Autonomy is graded and domain-bounded.** A system is only autonomous *within a defined
  operating domain*. Push it outside that domain and the autonomy stops being valid. AI is
  the same: reliable inside a narrow, well-bounded task, fragile outside it.
- **The Level-3 trap.** Level 3 is "the car drives, but the human must be ready to take
  over instantly when asked." This is the worst of both worlds: the human relaxes
  (because the machine is driving) yet is still expected to catch failures in real time —
  which humans are bad at. It is an **unstable middle**.

**What it contributes to our method.** This is the source of our **supervisability**
factor and our explicit warning against the unstable middle. If a human *cannot
meaningfully monitor and intervene in time*, the "AI acts and you'll catch it" arrangement
(a naive bucket 2) is a Level-3 trap and will fail silently. Our rule: when real-time
supervision is not realistic, **don't sit in the trap** — either move down to
**HUMAN-IN-THE-LOOP** (approve first, bucket 3) or commit to genuine **FULL AUTOMATION**
with strong guardrails (bucket 1). The "domain-bounded" idea also feeds our guidance that
full automation requires a *well-bounded* domain.

---

## 5. The automation–augmentation paradox & why creative work resists full automation [augmentation-paradox, zwingmann-aug]

**This is the section that speaks directly to the user's main concern.**

**Plain summary.** Raisch & Krakowski describe a real tension: organizations feel pulled to
**automate** (replace the human to gain speed and scale) but the most valuable knowledge
work often depends on **augmentation** (human and AI working together, human in the lead).
Treat everything as automation and you hollow out exactly the judgment, taste, and
ownership that made the work valuable. Zwingmann sharpens the practical line:
**automation = AI does the task instead of you; augmentation = AI does the task *with*
you**, expanding what you can do while you stay the decider.

**Why naive full-automation of creative work fails — explained plainly.** Bring this
together with the verifiability thesis [karpathy-verifiability] and it becomes obvious:

- **Creative/taste work is low-verifiability (V3 or J).** "Is this on-brand?" "Is this the
  right strategic angle?" "Does this sound like *me*?" There is no cheap, objective check —
  the only real check is an expert reading it with judgment. By the verifiability rule,
  that alone disqualifies hands-off automation.
- **Success depends on voice, originality, and identity.** When the output *is* the
  person's signature — their writing, design, brand, point of view — averaging toward the
  most-likely next word produces something competent but generic. The very thing that made
  it good (a specific human taste) is what an unattended model cannot reliably supply.
- **The cost of a miss is high and not obvious.** A subtly off-brand or off-key piece often
  passes a quick glance and only reveals its damage later (reputation, trust). Low
  verifiability + delayed, costly errors is the worst profile for letting go.
- **Ownership matters.** If the person *wants* to own this — it is identity-defining or the
  part of the job they care about — capability is beside the point. Forcing automation here
  removes meaning, not just labor.

**What augmentation looks like instead.** Don't aim the AI at the whole creative act. Aim
it at the *supporting* stages:

- AI for the **gather and draft** stages — research, outlines, first drafts, variations,
  "give me 10 angles," "find the holes in this," "rewrite for length" — while the human
  **chooses, shapes, and owns** the final voice and the decision.
- The human stays the author and editor; the AI is a tireless collaborator and
  brainstorming partner, never the final signature.

**What it contributes to our method.** This is the entire rationale for **bucket 4,
INTERACTIVE / AUGMENTATION**, and the reason we treat creativity/taste/voice as a factor
that can override apparent automatability. It is also why our stage-splitting advice for
creatives is: automate the scaffolding, keep the human on the part that carries their
voice.

**People-impact exception.** If the same creative or ownership-heavy work also makes or
strongly influences a consequential decision about a specific person, the regulatory /
ethical floor wins: the exact verdict is **HUMAN-IN-THE-LOOP**, with an augmentation note
explaining that AI may assist with drafting or brainstorming but a human must decide,
approve, and own the action [gdpr-22, eu-ai-act-14].

---

## 6. Anthropic — task → workflow → agent, and autonomy × risk [anthropic-agents, anthropic-autonomy]

**Plain summary.**

- **Building Effective Agents [anthropic-agents]** offers a "use the simplest thing that
  works" ladder for *how* to build the solution:
  - a **single well-crafted prompt** (one shot, no orchestration) for simple, specifiable
    tasks;
  - a **predefined workflow** (fixed, mappable steps chained together) when you can write
    the steps as a flowchart;
  - an **autonomous agent** (the model decides its own steps and uses tools) only when the
    path genuinely can't be pre-scripted.
  It also champions **checkpoints** and **starting simple**, adding autonomy only when
  needed.
- **Measuring AI Agent Autonomy in Practice [anthropic-autonomy]** argues autonomy is not a
  fixed property of a model — it is an **emergent property of a specific deployment**, and
  it should be paired with **risk**. More autonomy is only appropriate where the risk per
  action is acceptable.

**What it contributes to our method.** The task → workflow → agent ladder is exactly how
we answer "what should you actually build?" in the **Recommended setup** part of every
report. It pairs with our **specifiability** factor: mappable steps → predefined workflow;
ambiguous, judgment-per-case → agent or human. The autonomy-×-risk framing reinforces our
core stance — autonomy is granted per deployment, calibrated to stakes — and supports
classifying by the highest-stakes stage rather than the average one.

---

## 7. OpenAI — agent-fit signals and human-in-the-loop triggers [openai-agents-guide]

**Plain summary.** OpenAI's practical guide gives concrete signals for **when an agent
fits** (complex, judgment-heavy, hard-to-specify workflows where simpler automation
already struggles) versus when a plain workflow is enough. It also names explicit
**human-in-the-loop triggers** — situations that should *force* a human approval gate,
especially **high-risk or irreversible actions** (money moving, messages sent on the
user's behalf, anything costly to undo) — recommending **risk-based gating** so the
riskier the action, the more human sign-off it needs.

**What it contributes to our method.** This is industry confirmation of our
**reversibility / cost-of-error** and **stakes** factors, and it directly supports our
rule that irreversible or high-stakes actions land in **HUMAN-IN-THE-LOOP** (bucket 3,
approve each step). It also informs our guardrail recommendations: gate the specific
high-risk *action*, not necessarily the whole task — which dovetails with stage-splitting.

---

## 8. Lubars & Tan — task delegability [lubars-tan]

**Plain summary.** Lubars & Tan (NeurIPS 2019) studied *how willing people are to delegate
a task to AI* and found it turns on a handful of factors: **motivation** (do I want to do
this myself?), **difficulty**, **risk**, and **trust** in the machine. Notably,
**motivation** is independent of capability — people decline to delegate work they value
even when the AI could do it.

**What it contributes to our method.** This grounds our **motivation / ownership** factor.
If the task is identity-defining or simply something the person wants to own, we keep it
human (**bucket 4**) regardless of how automatable it looks on the other factors. Risk and
trust here also reinforce the stakes and AI-reliability levers.

---

## 9. The regulatory / ethical floor — GDPR Art 22 & EU AI Act Art 14 [gdpr-22, eu-ai-act-14]

**Plain summary.**

- **GDPR Article 22 [gdpr-22]** gives people the right *not* to be subject to a decision
  based **solely on automated processing** when it has legal or similarly significant
  effects on them — and the right to **human intervention**. Think hiring, credit,
  insurance, benefits, discipline.
- **EU AI Act Article 14 [eu-ai-act-14]** requires **human oversight** of higher-risk AI,
  **proportionate to risk**, including a real ability to **monitor, intervene, override,
  and stop** the system.

**What it contributes to our method.** These create a **hard floor** that can **override
every other factor**. Our core question Q7 ("does this make or strongly influence a
decision about a specific person?") encodes it: a *yes* forces **at least
HUMAN-IN-THE-LOOP** (bucket 3), no matter how verifiable, repetitive, or low-effort the
task otherwise looks. EU AI Act Art 14 also underwrites our insistence on a real
stop/override capability even in bucket 1 (human-in-command).
When this floor collides with creativity or ownership, keep the verdict at
**HUMAN-IN-THE-LOOP** and add an augmentation note rather than changing the overall label
to INTERACTIVE / AUGMENTATION.

---

## 10. HITL → HOTL — the autonomy maturity path [hitl-hotl]

**Plain summary.** This piece describes autonomy as a **maturity journey**, not a one-time
setting: start with the human **in** the loop (approve each step), and as the system
proves itself reliable on real data, **graduate** to the human **on** the loop
(supervise and intervene), and only then toward more hands-off operation. Autonomy is
**earned over time**, not assumed on day one.

**What it contributes to our method.** This is the source of our **START-SMALL graduation
plan** — a phased ladder in every report. We deliberately recommend starting one bucket
more cautious than the "final" classification, with explicit criteria for promotion (error
rate, volume of clean runs, confidence). It also encodes our tone: *biased to caution;
autonomy is earned, not assumed; invite re-evaluation as data accrues.*

---

## 11. The reachability limit — what AI cannot generate, no matter the prompt or the reasoning [chollet-measure, arc-agi, boden-creativity, doshi-hauser, wenger-kenett, cot-mirage, lecun-jepa, mollick-jagged, karpathy-llm-talk]

**Plain summary.** Every other framework above is, in one way or another, about *control*
— how much a human should stay in the loop. This one is about a different and prior
question: **can the AI even produce the thing you want in the first place?** It is worth
naming carefully because it is easy to confuse with verifiability, and it is not the same
axis. **Verifiability asks: once you have an output, can you cheaply CHECK that it is
right?** **Reachability asks: is the answer you want even inside the space the AI can
GENERATE from?** These two axes are **independent**. A target can be trivially easy to
check yet impossible for the model to originate — and, less often, hard to check yet
perfectly reachable. Because they are independent, **either one alone** can be the reason a
task belongs with a human in the lead.

**Why an unreachable region exists.** A language model produces text by sampling within
the distribution it learned during training — Karpathy's intuition for pretraining is a
**"lossy compression of the internet"** [karpathy-llm-talk]: the model has squeezed a vast
amount of existing human writing into its weights and, at generation time, recombines and
interpolates within that compressed space. That makes it genuinely powerful at expressing,
rephrasing, and *connecting things that already exist somewhere in its data* — but it also
means there is a region it cannot reliably reach: ideas that are not, in some recombined
form, already represented. Chollet sharpens why this matters. His thesis defines
intelligence as **skill-acquisition efficiency on genuinely novel tasks** — how well a
system generalizes to problems unlike those it has seen — and argues that today's systems
excel at interpolating within their experienced range while struggling to generalize to
true novelty [chollet-measure]. (To be precise about attribution: the
skill-acquisition-efficiency and generalization-to-novelty thesis is Chollet's; the
"lossy compression" phrasing is Karpathy's; do not blur the two.) The **ARC-AGI
benchmark** is the concrete evidence — a set of out-of-distribution reasoning puzzles that
humans find easy but on which frontier systems have long underperformed, demonstrating
that the unreachable region is real and not merely a prompting failure [arc-agi].

**The general principle: interpolation versus extrapolation.** The clean way to state the
limit: AI is strong at **interpolation** — generating within the range of what it has
learned — and weak at **extrapolation**, producing something genuinely *outside* that
range (an out-of-distribution target the data gives it no basis for). What counts as
"outside" takes many forms, and an original cross-disciplinary leap is only **one
example** — not the defining case. Others include a genuinely new creative voice or style,
a paradigm shift, a brand-new method or problem framing, and deeply idiosyncratic personal
or situational knowledge the model never saw. (The precise geometric boundary between
interpolation and extrapolation is itself debated in the literature; we mean it in the
practical sense — a target the model has no basis in its data to produce.) Margaret
Boden's taxonomy gives a useful lens on the *creative* cases [boden-creativity]:
**exploratory** creativity (new moves inside known rules) is in effect interpolation and
AI does it well, while **combinational** creativity (a genuinely new combination of
familiar ideas — a real cross-domain synthesis is one instance) and **transformational**
creativity (changing the conceptual space itself — a paradigm shift) are the hard,
extrapolative cases. **The crucial nuance — do not overclaim:** most of what people call
"novel" is really recombination of links that already exist somewhere in the data, and
surfacing those is exactly what AI is good at. The genuinely unreachable region is
narrower — the frontier output that is not, in any recombined form, already represented.
So a task is not out of reach because it is "creative" or "interdisciplinary"; it is out
of reach only to the extent it requires extrapolating past what the model has seen, in
**any** domain.

**The regression-to-the-average evidence.** Even when an answer *is* reachable in
principle, fully automating its generation tends to pull it toward the center. Doshi &
Hauser ran a pre-registered experiment in which AI assistance made *individual* stories
more creative — but made the stories **more similar to one another**, shrinking the
**collective** diversity of what people produced [doshi-hauser]. Wenger & Kenett find the
same shape from the model side: LLM creative output **clusters together far more tightly
than human output does**, and switching to a different model does not escape the pull —
the regression toward a shared center appears to be intrinsic to the models, not a quirk
of one of them [wenger-kenett]. The practical reading: a task can be reachable yet, if left
fully automated, reliably produce something competent-but-generic. That is a softer
version of the limit, and it calls for a human to shape the output rather than for the
human to take over entirely.

**"But what if it just reasons harder?"** This is the honest objection, and it deserves an
honest answer. The hope is that giving the model more inference-time reasoning — long
chains of thought — lets it think its way out to novel answers. There is a **growing body
of evidence that suggests this does not reliably happen**: work viewing chain-of-thought
through a data-distribution lens finds that the reasoning traces largely reflect
**in-distribution structure** and become brittle under distribution shift, i.e. more
step-by-step reasoning does not by itself reach genuinely out-of-distribution answers
[cot-mirage]. **This is an active and contested debate, not settled fact** — the related
"Illusion of Thinking" line of work drew methodological rebuttals — so we frame it as
*growing evidence*, never as proof. Pointing in a compatible direction from an
architectural angle, LeCun argues that scaling autoregressive next-token prediction is not
enough for human-level reasoning and planning, and proposes **world-model** architectures
instead [lecun-jepa]. (Attribution caveat: cite this 2022 paper only for the
world-models / limits-of-the-current-paradigm thesis; the sharper "autoregressive LLMs
cannot go beyond their training data" line comes from LeCun's later talks and interviews,
not from this paper.) The upshot for us is conservative: we **do not assume** that "just
let it reason longer" converts an unreachable target into a reachable one.

**Why nobody can see the boundary.** Dell'Acqua, Mollick and colleagues describe AI
capability as a **jagged technological frontier** [mollick-jagged]: the model is strong
inside an invisible, irregular boundary and noticeably worse just outside it — and, in
their study, people **could not reliably tell which side of the line a given task was on**,
sometimes trusting the AI exactly where it was weakest. Mollick's ongoing writing at *One
Useful Thing* (https://www.oneusefulthing.org/) makes the same practical point: the
boundary is real, it is uneven, and it is not obvious from the outside. This is why
reachability has to be asked about *explicitly* — you cannot eyeball whether a task is on
the reachable side.

**What it contributes to our method.** This grounds a **new decision factor —
Reachability (can AI even generate this?)** — with three grades that mirror the
verifiability ladder: **R1**, the output is mostly recombining and expressing things
already well-represented in the data (existing cross-domain links included) — AI reaches it
well and reachability does **not** block automation; **R2**, a distinctive or original take
that is reachable in principle but where the model regresses toward the average — reachable,
but fully automated output will be homogenized unless a human shapes it; **R3**, genuine
frontier novelty (an original cross-disciplinary synthesis, a paradigm shift,
transformational creativity) that the user specifically wants — the AI cannot reliably
originate it, and neither a single conversation nor extended reasoning gets there. It also
adds the interview question **Q8** and a **reachability gate** in the scoring spine, placed
right after the creativity/ownership gate: **if Q8 = R3 and the user wants that frontier
output → INTERACTIVE / AUGMENTATION**, with the human as the generator and the AI assisting
on the legwork (surfacing existing cross-domain links, generating raw material to react
against, stress-testing) [chollet-measure, boden-creativity, cot-mirage]; **if Q8 = R2**,
do not force bucket 4, but warn that fully automated output will regress toward the average
and add a human-shaping step [doshi-hauser, wenger-kenett]. The single most important thing
this factor buys us: **the gate can fire even when the output is perfectly verifiable** —
reachability is independent of verifiability, so a task that is easy to check can still
need a human in the lead because the AI cannot originate the answer. And it names a common,
costly mistake: **trying to fully automate frontier-novel work, getting something generic
back, and misreading that as a prompting problem** — chasing better prompts or more
reasoning for an output that was never inside the model's reach in the first place.

---

## Related frameworks (brief notes)

These two shape our vocabulary and humility, though we don't lean on them for the core
scoring.

- **Levels of Autonomy for AI Agents — user roles [anthropic-levels-roles].** Frames the
  human's *role* across a spectrum: **operator → collaborator → consultant → approver →
  observer**. This is a useful complement to our four buckets: in bucket 4 the human is an
  operator/collaborator; in bucket 3 an approver; in bucket 2 an observer who can
  intervene; in bucket 1 the human steps back to system-owner. We borrow this language to
  describe *what the human actually does* at each level.

- **Future of Work with AI Agents — Human Agency Scale [has].** A large study mapping, at
  the task level, **how much human involvement people actually want** — not just what is
  technically possible. It validates our central design choice: the right answer is a
  *desired* level of human involvement per task, and it often differs from the maximally
  automatable level. It reinforces that we should ask the person, factor in their
  preferences (motivation/ownership), and not push autonomy past what they want.

---

## How these map onto our decision factors (quick index)

| Factor (lever) | Grounded in |
| --- | --- |
| Verifiability (top lever) | karpathy-verifiability, mindstudio-map |
| Reachability R1/R2/R3 (can AI generate it?) | chollet-measure, arc-agi, boden-creativity |
| Homogenization / regression to the average | doshi-hauser, wenger-kenett |
| Reasoning does not escape the distribution | cot-mirage, lecun-jepa |
| Invisible jagged capability boundary | mollick-jagged |
| AI as lossy recombination of existing data | karpathy-llm-talk |
| Consumption (read before acting?) | mindstudio-map |
| Reversibility / cost of error | parasuraman-2000, openai-agents-guide |
| Stakes / risk | anthropic-autonomy, openai-agents-guide |
| Regulatory / ethical floor | gdpr-22, eu-ai-act-14 |
| Ambiguity / specifiability | anthropic-agents |
| Creativity / taste / voice | zwingmann-aug, augmentation-paradox |
| Volume / frequency | zwingmann-aug |
| AI reliability on this task type | parasuraman-2000 |
| Supervisability (Level-3 trap) | sae-j3016 |
| Motivation / ownership | lubars-tan |
| Stage-splitting (gather/analyze/decide/act) | parasuraman-2000 |
| Setup ladder (prompt/workflow/agent) | anthropic-agents |
| Approve / veto / notify boundaries | sheridan-verplank |
| Start-small graduation | hitl-hotl |
| Human role across the spectrum (context) | anthropic-levels-roles |
| Desired human involvement per task (context) | has |

Every runtime judgment the skill makes must name its factor **and** cite the matching
source key from this index.
