# Sources — Master Citation List

This is the **evidence base** for the *Automation Level Advisor* skill. Every judgment the skill makes at runtime — which of the four levels of human involvement a task belongs to, and why — is backed by one or more of the sources below, cited by its **key**.

The four levels the skill classifies into, most-autonomous to most-human, are always labeled:

1. **FULL AUTOMATION** (Human-out-of-the-loop)
2. **HUMAN-ON-THE-LOOP** (Supervise and intervene)
3. **HUMAN-IN-THE-LOOP** (Approve each step)
4. **INTERACTIVE / AUGMENTATION** (Human leads, AI assists)

**How citations flow through the reports.** When the skill writes its two report files, the Markdown report cites each factor by its source **key** (e.g. `[karpathy-verifiability]`), and the HTML report turns every piece of evidence into a clickable hyperlink straight to the URL listed here. So this file is the single source of truth: if a key or URL appears in a report, it appears here first. Do not invent sources outside this list.

Each entry below shows: the **key** used in citations, a linked **title**, the **author/org**, and a one-line **what it supports** (the lever or rule it grounds).

---

## The citations

### `karpathy-verifiability`
[The Verifiability Thesis](https://karpathy.bearblog.dev/verifiability/) — Andrej Karpathy
**Supports:** Verifiability is the core lever for automatability — if you can check the output cheaply and objectively, it can be automated; if you cannot, keep a human involved.

### `mindstudio-map`
[Karpathy Verifiability Framework: Decide What to Automate](https://www.mindstudio.ai/blog/karpathy-verifiability-framework-decide-what-to-automate-workflow) — MindStudio
**Supports:** The practical V1 / V2 / V3 / J verifiability map plus the consumption axis (does a human need to read the output before acting on it?).

### `anthropic-agents`
[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic
**Supports:** The single-prompt → predefined-workflow → autonomous-agent ladder, building in checkpoints, and the "start simple, add complexity only when it pays off" principle.

### `anthropic-autonomy`
[Measuring AI Agent Autonomy in Practice](https://www.anthropic.com/research/measuring-agent-autonomy) — Anthropic
**Supports:** Autonomy weighed against risk; autonomy is an emergent, per-deployment property rather than a fixed model trait.

### `openai-agents-guide`
[A Practical Guide to Building Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) — OpenAI
**Supports:** Signals that a task is a good fit for an agent, triggers for adding human-in-the-loop approval, and risk-based gating of actions.

### `sheridan-verplank`
[Levels of Automation (Sheridan and Verplank, 1978)](https://petrowiki.org/Levels_of_automation) — PetroWiki
**Supports:** The classic 10 levels of automation; the distinction between approve-before-act (L5) and act-then-notify (L7), and the human veto window (L6).

### `parasuraman-2000`
[A Model for Types and Levels of Human Interaction with Automation](https://pubmed.ncbi.nlm.nih.gov/11760769/) — Parasuraman, Sheridan and Wickens (2000)
**Supports:** The four stages of a task (gather info, analyze, decide, act); automate stage by stage; classify the overall task by its highest-stakes stage.

### `lubars-tan`
[Ask Not What AI Can Do, But What AI Should Do: Towards a Framework of Task Delegability](https://arxiv.org/abs/1902.03245) — Lubars and Tan, NeurIPS 2019
**Supports:** Delegability factors — motivation/ownership, difficulty, risk, and trust — that determine how much of a task a person actually wants to hand off.

### `eu-ai-act-14`
[EU AI Act Article 14: Human Oversight](https://artificialintelligenceact.eu/article/14/) — EU
**Supports:** Human oversight must be proportionate to risk, including the ability to monitor, override, or stop a high-risk AI system.

### `gdpr-22`
[GDPR Article 22: Automated individual decision-making](https://gdpr-info.eu/art-22-gdpr/) — EU
**Supports:** The regulatory/ethical floor — a right to human intervention for consequential, solely-automated decisions about a person; can force at least HUMAN-IN-THE-LOOP.

### `sae-j3016`
[SAE Levels of Driving Automation (J3016)](https://blog.ansi.org/ansi/sae-levels-driving-automation-j-3016-2021/) — ANSI Blog
**Supports:** Graded autonomy, domain-bounded ("operational design domain") autonomy, and the Level-3 supervision trap — the unstable middle where a human must supervise but cannot react in time.

### `augmentation-paradox`
[Artificial Intelligence and Management: The Automation–Augmentation Paradox](https://journals.aom.org/doi/10.5465/amr.2018.0072) — Raisch and Krakowski (Academy of Management Review)
**Supports:** The tension between automating work and augmenting it; why pushing creative or judgment-heavy work to full automation backfires.

### `zwingmann-aug`
[AI Augmentation vs AI Automation](https://blog.tobiaszwingmann.com/p/ai-augmentation-vs-ai-automation) — Tobias Zwingmann
**Supports:** Modes of augmentation, why creative work resists full automation, and how volume/frequency justifies investing in automation versus just augmenting.

### `hitl-hotl`
[From Human-in-the-Loop to Human-on-the-Loop](https://bytebridge.medium.com/from-human-in-the-loop-to-human-on-the-loop-evolving-ai-agent-autonomy-c0ae62c3bf91) — ByteBridge
**Supports:** Autonomy maturity — start cautious with tight human gates, then graduate to more autonomy as reliability is proven (the start-small graduation plan).

### `anthropic-levels-roles`
[Levels of Autonomy for AI Agents](https://arxiv.org/abs/2506.12469) — Feng, McDonald and Zhang (arXiv 2506.12469)
**Supports:** The user-role framing — operator, collaborator, consultant, approver, observer — that maps cleanly onto the four levels of human involvement.

### `has`
[Future of Work with AI Agents (Human Agency Scale)](https://arxiv.org/abs/2506.06576) — Shao et al., Stanford (arXiv 2506.06576)
**Supports:** A task-level scale for the *desired* degree of human involvement, capturing what workers actually want automated versus augmented.

### Reachability and the limits of AI generation

These sources ground the **Reachability** factor — a second axis, independent of verifiability. Verifiability asks *can you cheaply check the output?*; reachability asks *is the desired answer even inside the space the AI can generate from?* AI recombines and interpolates within its learned distribution, so answers that require extrapolating *outside* it (out-of-distribution) cannot be reliably produced by prompting, and not by more inference-time reasoning either. That unreachable region takes many forms — a genuinely new creative voice, a paradigm shift, a brand-new method, or an original cross-disciplinary synthesis (just one example, not the defining case). When the user *wants* that out-of-distribution output (R3), a human must be the generator and AI only assists, sending the task to **INTERACTIVE / AUGMENTATION**.

### `chollet-measure`
[On the Measure of Intelligence](https://arxiv.org/abs/1911.01547) — François Chollet (2019)
**Supports:** Defines intelligence as skill-acquisition efficiency over genuinely *novel* tasks; grounds that AI excels at interpolating within its experienced distribution but struggles to generalize to true novelty.

### `arc-agi`
[ARC-AGI Benchmark](https://arcprize.org/arc-agi) — ARC Prize Foundation (Chollet et al.)
**Supports:** Concrete empirical evidence that frontier AI systems fail at out-of-distribution, novel reasoning tasks that humans find easy.

### `boden-creativity`
[Creativity and Artificial Intelligence](https://doi.org/10.1016/S0004-3702(98)00055-1) — Margaret A. Boden, *Artificial Intelligence* (1998)
**Supports:** The combinational / exploratory / transformational taxonomy of creativity — exploratory is easiest to model, while combinational (genuinely new cross-domain combinations) and transformational (changing the conceptual space itself) are hardest for AI. This is the vocabulary for interdisciplinary/fusion thinking.

### `doshi-hauser`
[Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://doi.org/10.1126/sciadv.adn5290) — Anil R. Doshi and Oliver P. Hauser, *Science Advances* (2024)
**Supports:** Pre-registered experiment — AI assistance made individual stories more creative but more *similar* to each other, shrinking collective novelty. Grounds the R2 warning that fully automated output regresses toward the average.

### `wenger-kenett`
[Large language models are homogeneously creative](https://arxiv.org/abs/2501.19361) — Emily Wenger and Yoed N. Kenett, *PNAS Nexus* 2026 / arXiv
**Supports:** LLM creative output clusters together far more than humans do, and switching models does not escape it — the regression toward a shared center is intrinsic to the models.

### `cot-mirage`
[Is Chain-of-Thought Reasoning of LLMs a Mirage? A Data Distribution Lens](https://arxiv.org/abs/2508.01191) — Zhao et al. (2025)
**Supports:** Evidence that chain-of-thought reflects in-distribution structure and is brittle under distribution shift — more inference-time reasoning does not reliably reach out-of-distribution answers. (Frame as a growing body of evidence, not settled proof.)

### `mollick-jagged`
[Navigating the Jagged Technological Frontier](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321) — Dell'Acqua, Mollick et al., Harvard Business School Working Paper 24-013 (2023)
**Supports:** AI is strong inside an invisible, jagged capability boundary and worse just outside it, and people cannot tell which side a task is on. See also Mollick's blog *One Useful Thing* (https://www.oneusefulthing.org/).

### `lecun-jepa`
[A Path Towards Autonomous Machine Intelligence](https://openreview.net/forum?id=BZ5a1r-kVsf) — Yann LeCun (2022)
**Supports:** Argues that scaling autoregressive prediction is not enough for human-level reasoning/planning, and proposes world-model architectures instead — a statement of the limits of the current paradigm.

### `karpathy-llm-talk`
[Intro to Large Language Models (1hr talk)](https://www.youtube.com/watch?v=zjkBMFhNj_g) — Andrej Karpathy (2023)
**Supports:** Describes LLM pretraining as a "lossy compression of the internet" — a plain-language intuition for why AI recombines and interpolates what already exists in its data.

---

## Notes on verification

All URLs above were checked and resolve to the intended source.

- **`anthropic-levels-roles`** — The spec attributed arXiv 2506.12469 to "Cihon et al." The paper at that URL ("Levels of Autonomy for AI Agents") is in fact authored by **K. J. Kevin Feng, David W. McDonald, and Amy X. Zhang**. The URL and title are correct; the author field has been corrected accordingly.
- **`openai-agents-guide`**, **`sae-j3016`**, **`augmentation-paradox`** — These canonical pages return an HTTP 403 to automated fetchers (publisher/CDN bot-blocking) but are live and correct in a normal browser. A direct PDF mirror of the OpenAI guide also exists at `https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf` if the HTML page is unreachable; reports may link this as a fallback for `openai-agents-guide`.
- **`augmentation-paradox`** — The URL now points to the publisher's DOI page `https://journals.aom.org/doi/10.5465/amr.2018.0072` (DOI 10.5465/amr.2018.0072), which always resolves to the Raisch & Krakowski article. This replaces the prior JSTOR stable-ID URL, whose mapping to this specific article could not be independently confirmed.
- **`sheridan-verplank`** — `https://petrowiki.org/Levels_of_automation` is the canonical, search-indexed URL for the PetroWiki "Levels of automation" article (mirrored at `petrowiki.spe.org`). Use the `.org` URL in reports.
- **`chollet-measure`** — Cite this for the skill-acquisition-efficiency / generalization-to-novelty thesis only. Do **not** attribute the exact phrase "interpolation within a captured distribution" (or the word "interpolation" as a verbatim quote) to the 2019 paper; that wording is our paraphrase, not Chollet's.
- **`cot-mirage`** — This is an **active, contested** debate, not a settled result. The related Apple "Illusion of Thinking" paper drew methodological rebuttals. Always frame this as "a growing body of evidence suggests," never as proof that reasoning cannot reach out-of-distribution answers.
- **`lecun-jepa`** — Cite this 2022 paper only for the world-models / limits-of-the-current-paradigm thesis. The sharp "autoregressive LLMs are doomed / cannot go beyond training data" line comes from LeCun's later **talks and interviews**, not this paper — do not attribute it here.
- **`doshi-hauser`**, **`mollick-jagged`**, **`boden-creativity`** — The publisher pages (science.org, hbs.edu/SSRN, sciencedirect) return HTTP 403 to automated fetchers but are real and live in a normal browser. The DOIs (`10.1126/sciadv.adn5290`, `10.1016/S0004-3702(98)00055-1`) and the SSRN abstract page resolve normally.
- **`karpathy-llm-talk`** — The "lossy compression of the internet" wording is a solid, direct characterization from the talk. But "weak outside training data" is **our inference**, not a verbatim Karpathy quote — use `mollick-jagged` and `chollet-measure` for the capability-boundary claim itself.
