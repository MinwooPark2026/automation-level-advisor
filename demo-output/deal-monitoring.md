# 자동화 수준 플랜: 관심 매물·특가 자동 모니터링 & 선별 알림

> **이 파일은 당신의 자동화 프로젝트 출발점입니다.** AI에 무엇을 맡길지, 어디에 사람이 남을지, 첫 단계를 담았습니다. 프로젝트 폴더에 두고 배우면서 갱신하세요.

**날짜:** 2026-06-06
**과제(한 줄):** 내가 정한 조건(가격·지역·키워드 등)에 맞는 중고 매물/특가 딜을 AI가 여러 사이트에서 계속 수집·선별해서, 하루 한 번 추려 알려준다.

---

## 판정

### 🔵 HUMAN-ON-THE-LOOP (Supervise and intervene)

**한 문장 의미:** AI가 여러 사이트를 계속 뒤져 내 조건에 맞는 매물만 골라 하루 한 번 추려 보내고, 나는 그 추린 목록을 훑어보고 가끔 "걸러진 것"도 들춰보며 조건을 다듬는다 — 매 건을 승인하지는 않는다.

> 네 단계(자율 → 인간 주도): **1. FULL AUTOMATION** · **2. HUMAN-ON-THE-LOOP** · **3. HUMAN-IN-THE-LOOP** · **4. INTERACTIVE / AUGMENTATION**
> 당신의 과제는 **2단계**에 있습니다.

---

## 두 개의 축 — 검증 가능성 × 도달 가능성

두 개의 *독립적인* 질문으로 판단합니다 — **검증 가능성**(결과를 싸게 확인할 수 있나?)과 **도달 가능성**(AI가 애초에 만들 수 있나?). 오른쪽 위(둘 다 높음)가 자동화 구역입니다. HTML 리포트는 사분면 차트로, 여기서는 표로 보여드립니다.

| 단계 | 검증 가능성 | 도달 가능성 | 어디에 위치하나 |
| --- | --- | --- | --- |
| (a) 수집 (여러 사이트 크롤링) | 높음 (객관적) | 높음 (R1) | 자동화 구역 |
| (b) 선별 (내 조건에 맞춰 필터·점수) | 중간 (훑어봐야 함) | 높음 (R1) | AI가 실행, 사람이 감사 |
| (c) 결정 (알릴 만한 매물인가?) | 중간 (훑어봐야 함) | 높음 (R1) | AI가 실행, 사람이 감사 |
| (d) 실행 (하루치 목록 알림) | 중간 (되돌리기 쉬움) | 높음 (R1) | AI가 실행, 사람이 감사 |

모든 단계가 **도달 가능**(기존 매물을 거르는 건 AI가 잘하는 일 — R1)하지만, 선별이 맞는지는 *훑어봐야* 알 수 있어(V2) "완전 자동화"의 왼쪽 한 칸에 머뭅니다 → **HUMAN-ON-THE-LOOP** ([karpathy-verifiability], [chollet-measure]).

---

## 과제 이해

당신은 사고 싶은/관심 있는 것(중고 매물, 특가 딜 등)이 있고, 여러 사이트를 매번 직접 들여다보기엔 시간이 없습니다. 그래서 AI가 내 조건(가격대·지역·브랜드·키워드 등)을 기준으로 여러 사이트를 계속 수집·선별해, 맞는 것만 하루 한 번 추려 알려주길 원합니다. 잘못 추천된 매물은 그냥 무시하면 되고, 잘못 걸러진 매물은 조건을 다듬어 바로잡습니다. 중요한 건 — AI는 **알림까지만** 합니다. 실제로 연락하거나 구매하는 결정은 여전히 당신이 직접 합니다(이 자동화의 범위 밖).

이 정리가 어디든 틀렸으면 말씀해 주세요 — 분류를 다시 돌립니다.

---

## 왜 이 단계인가

아래 각 이유는 그것을 이끈 **요인**과 그걸 뒷받침하는 **출처**를 명시합니다. 전체 링크는 [Sources](#sources)에 있습니다.

- **검증 가능성 — 가장 중요한 레버 (V2: 확인 가능하지만 훑어봐야 함).** 추천이 내 조건에 맞는지는 알 수 있지만, 목록을 *훑어봐야* 알지 기계가 딱 맞다/틀리다로 채점하진 못합니다. 그 "되지만 봐야 함" 수준이 *감독*을 가리키지, 완전히 손 떼기를 가리키진 않습니다 ([karpathy-verifiability], [mindstudio-map]).
- **소비 형태 — 대부분 자동 흐름 + 사람 감사.** 수집·필터는 사람이 매 건을 안 봐도 흘러가지만(자율성을 *허용*), 나는 하루치 추린 목록을 읽습니다 — 사람이 집계는 본다는 뜻 ([mindstudio-map]).
- **되돌리기 / 오류 비용 — 가볍고 회복 가능.** 잘못 추천=무시, 잘못 거름=조건 수정. 되돌릴 수 없는 일은 없어, "매 건 승인" 영역에서 벗어납니다 ([parasuraman-2000], [openai-agents-guide]).
- **선 실행 후 통보(act-then-notify) + 거부 창.** AI가 먼저 거르고 추리고, 나는 사후에 목록(과 거른 것)을 검토해 뒤집을 수 있습니다 — 전형적인 supervise-and-intervene 모양, "실행 전 승인"과 구분됩니다 ([sheridan-verplank]).
- **위험/리스크 — 낮음~중간.** 나쁜 추천은 무시하면 그만이고, 최악은 좋은 매물을 놓치는 것(기회손실, 중간) — 안전·법적 손해는 아닙니다 ([anthropic-autonomy], [openai-agents-guide]).
- **사람-영향 — 없음.** 매물을 거르는 건 *콘텐츠*에 대한 판단이지 특정 *사람*에 대한 결정이 아닙니다. 사람 승인을 강제하는 규제 바닥은 발동되지 않습니다 ([gdpr-22], [eu-ai-act-14]).
- **명세 가능성 — 대체로 가능.** "수집 → 조건으로 필터·점수 → 추려서 알림"은 거의 플로우차트로 쓸 수 있어 고정 워크플로에 잘 맞습니다 ([anthropic-agents]).
- **빈도 — 계속/매일.** 늘 일어나는 일이라 즉석 처리보다 자동화에 투자할 가치가 충분합니다 ([zwingmann-aug]).
- **창의성 / 취향 — 없음.** 정확하고 일관된 선별이 목표지 당신의 목소리나 독창성이 아닙니다 ([zwingmann-aug]).
- **도달 가능성 — AI가 만들 수 있나? (R1: 기존 정보 재배치).** 이미 존재하는 매물을 분류·필터링하는 건 AI가 잘하는 영역으로, 분포 밖의 새 아이디어가 필요 없습니다 ([chollet-measure]). (참고: 도달 가능성은 검증 가능성과 *별개의* 축 — 답이 AI가 만들 수 있는 공간 안에 있는지를 묻습니다. 새 방법·패러다임 전환·독창적 학제간 종합 같은 분포 밖 출력이 필요했다면, 그건 결과가 아무리 확인하기 쉬워도 사람이 originate 해야 합니다.)
- **감독 가능성 — 충분.** 하루 한 번 검토라 시간 여유가 있고, 즉각 반응을 강요하는 불안정한 중간지대(Level-3 함정)에 빠지지 않습니다 ([sae-j3016]).
- **이 작업에 대한 AI 신뢰도 — 좋음.** 조건 기반 분류·필터는 현재 AI가 신뢰성 있게 하는 일이라 실제 자율성을 줄 근거가 됩니다 ([parasuraman-2000]).
- **동기 / 소유 — 위임 의향 높음.** 매번 사이트를 뒤지는 건 잡일이지 손에 쥐고 싶은 일이 아닙니다 ([lubars-tan]).

**손을 떼지 않고 루프에 남게 하는 한 요인:** 검증 가능성이 V2라 — 선별이 맞는지 훑어봐야 알고, 좋은 매물을 잘못 거를 수 있어 — AI가 전 과정을 돌리되 하루치 사람 감사(와 "거른 것" 표본 점검)는 남깁니다. 이것이 바로 HUMAN-ON-THE-LOOP입니다.

---

## 단계 분해

대부분의 과제는 네 개의 작은 단계로 나뉘고, 모두 같은 감독 수준이 필요한 건 아닙니다. 전체는 *가장 위험이 큰* 단계로 분류하되, 쉬운 단계는 공격적으로 자동화하세요 ([parasuraman-2000]).

| 단계 | 무슨 일이 일어나나 | 이 단계의 수준 | 메모 |
| --- | --- | --- | --- |
| **(a) 수집** | 여러 사이트에서 매물/딜 크롤링 | **FULL AUTOMATION** | 기계적 수집 — 무인으로 돌려도 됨 ([anthropic-agents]). |
| **(b) 선별** | 내 조건으로 필터·점수화 | **HUMAN-ON-THE-LOOP** | AI가 알아서 선별; 나는 표본 감사 ([karpathy-verifiability]). |
| **(c) 결정** | 알릴 만한 매물인가? 애매하면 보류 | **HUMAN-ON-THE-LOOP** | AI가 결정; 애매한 건 "확인 필요"로 포함. |
| **(d) 실행** | 하루치 추려 나에게 알림 | **HUMAN-ON-THE-LOOP** | 선 실행 후 통보 — 모두 되돌리기 쉬움. |

**단계 분리 기회:** 처음엔 더 조심스럽게 **필터를 약하게**(거의 다 보여주기) 두고 *내가* 좋음/별로를 라벨해 보정한 뒤, 신뢰가 쌓이면 필터를 강하게 거세요. 그리고 "거른 것" 표본을 주기적으로 들춰 *놓친 좋은 매물*(false negative)이 없는지 확인하세요 — 이게 이 과제의 핵심 안전장치입니다.

---

## 추천 세팅

**도구 수준: 미리 정의된 워크플로(predefined workflow)** — 매번 스스로 경로를 정하는 자율 에이전트가 아니라 한 번 만들어 재사용하는 고정 레시피. 단계가 안정적이고 플로우차트로 쓸 수 있어 가장 믿을 만합니다. 자율 에이전트는 단계가 매번 바뀌는 일에 아껴 두세요 ([anthropic-agents]).

**먼저 만들 것(가장 작은 쓸모 있는 버전):**
1. 한두 개 사이트에서 매물을 모으는 수집기.
2. 내 조건(가격·지역·키워드 등)으로 필터·점수화하고 *신뢰도*를 매기는 프롬프트(아래 스타터 프롬프트 1번).
3. 규칙: 신뢰도 높으면 추천 목록에, 애매하면 "확인 필요"로 포함.
4. 하루 한 번 추린 목록 + "거른 것" 표본을 나에게 전달.

처음 1~2주는 거의 안 거르고 다 보여주며 내가 좋음/별로를 라벨해 보정한 뒤, 필터를 켜세요.

---

## 가드레일 & 체크포인트

- **신뢰도 임계:** 애매한 매물은 거르지 말고 "확인 필요"로 포함(놓치는 것보다 한 번 더 보는 게 안전).
- **"거른 것" 로그:** 제외된 매물의 표본을 매일/매주 검토해 false negative를 측정.
- **일일 한도:** 추천이 너무 많으면 상위 N개로 제한해 검토 부담을 관리.
- **조건 변경 용이:** 조건을 쉽게 바꾸고, 바꾼 뒤 결과가 어떻게 달라지는지 보이게.
- **수집 누락 감지:** 사이트 구조 변경 등으로 0건이 며칠 지속되면 알림.
- **중단 스위치:** 워크플로 전체를 멈출 분명한 방법 — 당신이 주인으로 남아 언제든 끌 수 있음 ([eu-ai-act-14]).

---

## 시작은 작게 — 졸업 계획

자율성은 가정이 아니라 입증으로 얻습니다. 처음엔 더 조심하고, AI가 신뢰를 증명하는 만큼 감독을 푸세요 ([hitl-hotl]).

- **1단계 — 거의 안 거르기(시작).** 필터를 약하게 두고 거의 다 보여주며, 내가 좋음/별로를 라벨. 목표: 무엇이 "내 조건에 맞는지"를 AI가 학습/보정하게. *(이 단계는 사실상 HUMAN-IN-THE-LOOP에 가깝게 운영.)*
- **2단계 — 필터 켜고 일일 검토.** 선별이 믿을 만해지면 자동으로 추려 일일 목록 + "거른 것" 표본을 받기. *(추천 정상 상태 — HUMAN-ON-THE-LOOP.)*
- **3단계 — 검토 주기 늘리기.** 정확도가 유지되면 표본 검토를 덜 자주. 단 조건 드리프트 점검과 중단 스위치는 영구 유지 ([anthropic-autonomy]).

입력 사이트·관심 조건·위험이 바뀌면 다시 평가하세요.

---

## 예시 스타터 프롬프트

**프롬프트 1 — 매물 선별(메인):**

```text
너는 매물 선별 도우미다. 아래 매물 목록을, 다음 내 조건에 비추어 평가하라.
조건: [가격대], [지역], [브랜드/키워드], [상태 등]

각 매물마다 JSON으로:
{
  "title": 매물명,
  "score": 0.0-1.0,           // 내 조건과의 적합도
  "include": true/false,       // 추천 목록에 넣을지
  "reason": 한 줄 이유,
  "confidence": 0.0-1.0,
  "needs_check": true/false    // 애매하면 true (거르지 말고 확인 대상으로)
}
규칙: confidence가 낮으면(<0.7) include 대신 needs_check=true로 보내라.
목록에 있는 정보만 쓰고, 없는 내용은 지어내지 마라.

매물 목록:
[여기에 수집된 매물 붙여넣기]
```

**프롬프트 2 — 일일 브리핑(감독용):**

```text
지난 24시간 동안 수집·선별한 결과를 요약하라:
1. 추천 매물 목록(점수 높은 순, 한 줄 이유 포함).
2. "확인 필요"로 분류된 애매한 매물.
3. 가격이 평소보다 크게 낮은 "특가 후보"(사기 의심도 함께 표시).
한눈에 보이게 간결히.

선별 결과:
[오늘의 선별 결과 붙여넣기]
```

**프롬프트 3 — "거른 것" 점검(놓친 매물 찾기):**

```text
아래는 자동으로 제외된 매물 20개의 표본이다. 각 매물이 내 조건
([조건 요약])에 비추어 정말 제외돼야 했는지 판단하라. 잘못 걸러졌다고
보이는 것만 골라, 왜 포함됐어야 하는지 한 줄로 적어라. 없으면 "문제 없음".

제외된 매물 표본:
[제외된 매물 붙여넣기]
```

---

## 주의할 위험 / 언제 물러설까

- **좋은 매물을 잘못 거름(false negative).** 가장 아쉬운 실수. "거른 것" 표본 점검이 방어선 — 초반엔 자주, 정확도가 오르면 덜 자주 ([karpathy-verifiability]).
- **조건이 너무 빡세서 0건.** 며칠 0건이면 임계를 완화하거나 조건을 넓히세요 ([parasuraman-2000]).
- **수집 누락.** 사이트 구조 변경으로 조용히 빠질 수 있음 — 0건 지속 알림으로 감지 ([openai-agents-guide]).
- **사기/허위 매물을 좋은 딜로 오인.** 비정상적으로 싼 건 "특가 후보 + 사기 의심"으로 표시하게 하고, 최종 판단은 사람이(애초에 알림만 하니 안전).
- **물러설 신호:** 이 자동화가 알림을 넘어 *직접 연락·예약·결제* 같은 외부 행동을 하기 시작하면 위험이 커집니다 — 그 부분은 HUMAN-IN-THE-LOOP(매 건 승인)로 올리세요 ([gdpr-22], [openai-agents-guide]).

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

## 이 파일을 어떻게 쓰나

이건 **요약이 아니라 프로젝트 브리프**입니다. 이 파일을 통째로 Claude Code(또는 다른 AI 빌더)에게 주고 *"이 계획대로 자동화를 만들어줘"*라고 하세요. 필요한 게 다 들어 있습니다:

- **무엇을 만들지** — 추천 세팅(도구 수준 + 먼저 만들 것).
- **작동 부품** — 스타터 프롬프트, 붙여넣으면 바로 동작.
- **지켜야 할 한계** — 가드레일 & 체크포인트, 그리고 판정 수준(AI가 알아서 할 수 있는 범위 vs 사람이 남는 지점).
- **어떻게 키울지** — 시작은 작게, 졸업 계획.

프로젝트 폴더에 두고 배우는 대로 갱신하세요. 과제의 위험·범위·성격이 바뀌면 어드바이저를 다시 돌리세요.
