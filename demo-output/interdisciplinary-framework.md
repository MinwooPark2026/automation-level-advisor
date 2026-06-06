# 자동화 수준 플랜: 신경과학 × 도시계획 융합 — 독창적 설계 방법론 창안

> **이 파일은 당신의 프로젝트 출발점입니다.** AI에게 무엇을 맡길지, 당신이 어디에 반드시 개입해야 하는지, 첫 단계는 무엇인지를 담았습니다. 프로젝트 폴더에 두고 배우면서 갱신하세요.

**날짜:** 2026-06-06
**과제(한 줄):** 신경과학과 도시계획을 융합한, 아직 세상에 없는 독창적 도시 설계 방법론의 *핵심 아이디어*를 만들어내기.

---

## 판정

### 🟣 INTERACTIVE / AUGMENTATION (인간이 주도, AI는 보조)

**한 문장 의미:** 이 일의 핵심(진짜 새로운 융합의 *창안*)은 AI가 생성할 수 없는 영역에 있습니다. 따라서 *당신이* 통찰을 만들어내고, AI는 자료·재료·반론을 대는 협업자로만 씁니다.

> 4단계(자율 → 인간 주도): **1. FULL AUTOMATION** · **2. HUMAN-ON-THE-LOOP** · **3. HUMAN-IN-THE-LOOP** · **4. INTERACTIVE / AUGMENTATION**
> 당신의 과제는 **4단계**에 있습니다.

---

## 과제 이해

당신은 신경과학과 도시계획이라는 두 분야를 잇는 *기존에 없던* 도시 설계 방법론을 만들고, 그것을 연구·창업의 핵심 컨셉으로 삼으려 합니다. 원하는 결과물은 잘 정리된 문서가 아니라 **방법론의 원천적 골자(아무도 아직 제시하지 않은 융합의 핵심)** 그 자체입니다. 이미 AI에게 직접 시켜 봤지만 뻔한 짜깁기만 돌아왔습니다.

이 이해가 틀렸다면 알려주세요 — 다시 분류하겠습니다.

---

## 왜 이 수준인가 (요인별 + 출처)

각 이유는 **요인**과 그것을 뒷받침하는 **출처**를 함께 답니다. 링크는 아래 [출처](#출처)에.

- **도달가능성 — AI가 *생성*할 수 있는 영역인가? (R3: 학습 분포 *바깥*).** 핵심은 "학제간 융합"이라는 점이 아니라, 당신이 원하는 답이 **AI가 학습한 데이터의 바깥(외삽/out-of-distribution)** 에 있다는 점입니다 — 학제간 융합은 그 여러 경우 중 *하나*일 뿐이고, 새로운 화풍·패러다임 전환·완전히 새로운 방법론도 똑같이 분포 바깥입니다. AI는 *이미 있는* 연결은 잘 재조합하지만, *분포 바깥*의 진짜 새로운 것은 원천 생성하지 못합니다 ([chollet-measure], [boden-creativity]). **이것이 이 판정을 결정한 핵심 요인입니다.**
- **"더 추론시키면 되지 않나?" — 안 됩니다.** 프롬프트를 더 갈거나 사고사슬을 더 길게 해도 학습 분포 밖으로 나가지 못한다는 증거가 쌓이고 있습니다(아직 활발히 논쟁 중인 주제이므로 단정이 아닌 "증거"로 받아들이세요) ([cot-mirage]). 게다가 AI 능력의 경계는 *보이지 않아서* "조금만 더 하면 될 것 같은" 착시를 줍니다 ([mollick-jagged]). 당신이 겪은 좌절은 프롬프트 실력 문제가 아니라 **도달 불가능 영역**이었던 것입니다.
- **검증가능성 — 낮음(V2~V3).** 결과가 좋은지 즉각·객관적으로 못 정하고 전문가 판단이 필요합니다. 도달가능성과 *별개로* 이 요인만으로도 사람이 주도해야 함을 가리킵니다 ([karpathy-verifiability], [mindstudio-map]).
- **창의/취향/관점 — 매우 높음.** 성공이 당신의 독창성과 관점에 달려 있습니다. 자동화가 아니라 증강(augmentation)의 영역입니다 ([zwingmann-aug], [augmentation-paradox]).
- **소유/동기 — 높음(직접 소유하고 싶음).** 정체성을 규정하는 작업이라 능력과 무관하게 사람이 쥐고 있어야 합니다 ([lubars-tan]).
- **이해관계/가역성 — 높고 비가역.** 방향을 잘못 잡으면 수년이 날아갑니다 — 핵심 통찰에 인간 개입을 강제하는 또 하나의 이유 ([openai-agents-guide], [parasuraman-2000]).
- **개인 영향(규제 하한선) — 없음.** 특정 개인에 대한 결정이 아니므로 법적 하한선은 작동하지 않습니다 ([gdpr-22], [eu-ai-act-14]).

> **핵심:** 검증가능성과 도달가능성은 *독립된 두 축*입니다. 설령 결과를 쉽게 검증할 수 있더라도, 도달가능성(R3)만으로 이 과제는 인간 주도로 남습니다 — AI가 답을 *원천 생성*할 수 없기 때문입니다.

---

## 단계 분해 (어디서 갈라지는가)

전체는 가장 위험한 단계 기준으로 분류하되, 쉬운 단계는 과감히 자동화하세요 ([parasuraman-2000]).

| 단계 | 하는 일 | 이 단계의 수준 | 메모 |
| --- | --- | --- | --- |
| **(a) 정찰** | 선행연구·사례·데이터 수집 | **FULL AUTOMATION** | 기계적·재조합(R1). AI를 적극 활용 ([anthropic-agents]). |
| **(b) 재료 생성** | 가능한 교차연결·반례를 대량 brainstorm | **HUMAN-ON-THE-LOOP** | AI가 대량 생성, 당신이 선별 (R1~R2). 단, 그대로 쓰면 균질화 ([doshi-hauser]). |
| **(c) 핵심 창안** | *진짜 새로운 융합*의 도약 | **INTERACTIVE** | **당신이 originate (R3)** — AI 도달 불가. 전체 등급을 결정. |
| **(d) 정립·표현** | 프레임워크로 글·도식화 | **HUMAN-IN-THE-LOOP** | AI가 표현은 도와도 저자는 당신. |

**단계 분리 기회:** (a)(b)는 적극 자동화해 시간을 벌고, 그 시간을 (c) 도약에 쏟으세요. AI는 "정찰병·재료공급자·반론가"로 최고의 가치를 냅니다 — 다만 *창안자는 당신*입니다.

---

## 추천 셋업

**도구 수준: 자율 에이전트가 아니라, 단발 협업 대화(증강).** 핵심이 매번 새로운 통찰이므로 미리 짜둔 워크플로우나 자율 에이전트로 "맡길" 수 없습니다. 가장 단순한 형태 — *AI를 브레인스토밍 파트너로 두는 반복 대화* — 가 맞습니다 ([anthropic-agents], [zwingmann-aug]).

**먼저 이렇게 시작하세요:**
1. 당신의 거친 가설(직접 만든 한 문장)을 먼저 종이에 적습니다 — AI를 보기 *전에*.
2. AI로 (a) 정찰과 (b) 재료를 대량 확보합니다(아래 프롬프트).
3. 그 재료를 *당신이* 재구성해 도약을 시도하고, AI에게는 반론·약점만 시킵니다.

---

## 가드레일 & 체크포인트

- **저자는 당신:** AI 출력은 "재료"일 뿐, 핵심 통찰의 저자는 항상 당신.
- **균질화 경고:** 남들도 같은 모델로 같은 답을 받습니다. AI가 준 걸 그대로 쓰면 *차별성*이 죽습니다 ([doshi-hauser], [wenger-kenett]).
- **조기 고착 방지:** AI 아이디어를 먼저 보면 사고가 거기 갇힙니다. *당신 가설을 먼저* 적고, 그 다음에 AI로 공격하세요.
- **"더 시키면 되겠지" 함정:** 프롬프트·추론을 더 한다고 도달 불가 영역이 도달 가능해지지 않습니다 ([cot-mirage], [mollick-jagged]).

---

## 작게 시작하기 — 무엇을 위임하고 무엇을 지킬까

자율성을 점점 올리는 사다리가 아니라, *위임 경계*를 분명히 하는 것이 핵심입니다.

- **항상 위임(AI에 적극):** 문헌·사례 수집, 요약, 가능한 교차연결 나열, 반례·약점 공격, 표현·도식화 초안.
- **절대 위임 금지(당신이):** "이 융합이 진짜 새롭고 가치 있는가"의 판단과 핵심 도약 그 자체.
- **재평가 신호:** 작업하다 보니 원하는 게 사실 *기존 융합의 재조합(R1)*으로 충분하다면 — 그땐 훨씬 더 자동화 가능합니다. 다시 상담하세요.

---

## 협업 시작 프롬프트

**1 — 정찰(빈틈 찾기용):**

```text
신경과학과 도시계획을 잇는 기존의 시도·이론·논문을 가능한 한 많이 정리해줘. 각각 핵심 주장과 한계/빈틈을 함께. 내가 아직 아무도 안 한 지점을 찾으려는 거야.
```

**2 — 반론가(내 도약을 단련):**

```text
다음은 내 거친 가설이야: [당신이 직접 적은 한 문장]. 이 가설의 약점·반례·이미 존재하는 유사물을 10개로 공격해줘. 칭찬은 빼고.
```

**3 — 정반대 관점(고착 깨기):**

```text
내 접근과 정반대 전제에서 출발하면 이 문제를 어떻게 볼까? 3가지 상반된 프레이밍을 제시해줘. 나는 내 생각이 한쪽으로 굳는 걸 경계하고 있어.
```

---

## 주의할 위험 / 언제 재평가

- **뻔한 평균으로의 회귀:** AI 재료를 그대로 채택하면 결과가 competent-but-generic해집니다 ([doshi-hauser]).
- **인지적 고착:** 먼저 본 AI 안에 사고가 갇혀 더 나은 도약을 못 합니다.
- **보이지 않는 경계 오신:** "거의 다 왔다"는 느낌은 착시일 수 있습니다 ([mollick-jagged]).
- **재평가 트리거:** 결과물의 본질이 사실 재조합(R1/R2)으로 충분하다고 밝혀지면 → 더 자동화 가능, 다시 상담.

---

## 출처

- [chollet-measure] — François Chollet, *On the Measure of Intelligence* (2019) — https://arxiv.org/abs/1911.01547
- [boden-creativity] — Margaret A. Boden, *Creativity and Artificial Intelligence* (1998) — https://doi.org/10.1016/S0004-3702(98)00055-1
- [cot-mirage] — Zhao et al., *Is Chain-of-Thought Reasoning of LLMs a Mirage?* (2025) — https://arxiv.org/abs/2508.01191
- [mollick-jagged] — Dell'Acqua, Mollick et al., *Navigating the Jagged Technological Frontier*, HBS WP 24-013 (2023) — https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321
- [doshi-hauser] — Doshi & Hauser, *Science Advances* (2024) — https://doi.org/10.1126/sciadv.adn5290
- [wenger-kenett] — Wenger & Kenett, *Large language models are homogeneously creative* (2026) — https://arxiv.org/abs/2501.19361
- [zwingmann-aug] — Tobias Zwingmann, *AI Augmentation vs AI Automation* — https://blog.tobiaszwingmann.com/p/ai-augmentation-vs-ai-automation
- [augmentation-paradox] — Raisch & Krakowski, *The Automation–Augmentation Paradox* — https://journals.aom.org/doi/10.5465/amr.2018.0072
- [lubars-tan] — Lubars & Tan, *Towards a Framework of Task Delegability*, NeurIPS 2019 — https://arxiv.org/abs/1902.03245
- [anthropic-agents] — Anthropic, *Building Effective Agents* — https://www.anthropic.com/research/building-effective-agents
- [parasuraman-2000] — Parasuraman, Sheridan & Wickens (2000) — https://pubmed.ncbi.nlm.nih.gov/11760769/
- [karpathy-verifiability] — Andrej Karpathy, *The Verifiability Thesis* — https://karpathy.bearblog.dev/verifiability/
- [mindstudio-map] — MindStudio, *Karpathy Verifiability Framework* — https://www.mindstudio.ai/blog/karpathy-verifiability-framework-decide-what-to-automate-workflow
- [openai-agents-guide] — OpenAI, *A Practical Guide to Building Agents* — https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
- [gdpr-22] — EU, *GDPR Article 22* — https://gdpr-info.eu/art-22-gdpr/
- [eu-ai-act-14] — EU, *EU AI Act Article 14* — https://artificialintelligenceact.eu/article/14/

---

## 이 파일 사용법 (빌드 브리프)

이건 요약이 아니라 **프로젝트 브리프**입니다 — 이 파일을 통째로 Claude Code(또는 쓰는 AI 빌더)에 주고 *"이 계획대로 시작하자"* 라고 하면 됩니다. 다만 이 과제는 INTERACTIVE라 AI가 맡는 건 (a) 정찰·(b) 재료 생성뿐이고 **핵심 창안은 당신**입니다. (a)(b)는 지금 바로 자동화해 시간을 벌고, 그 시간을 (c) 도약에 쏟으세요. 과제의 성격(특히 도달가능성 R1/R2/R3)이 바뀌면 다시 상담해 수준을 재조정하세요. 이건 보증이 아니라 *신중함에 기운 안내*입니다.
