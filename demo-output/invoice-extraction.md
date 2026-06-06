# 자동화 수준 플랜: 송장(invoice) 필드 추출 → 회계 시트

> **이 파일은 당신의 자동화 프로젝트 출발점입니다.** AI에 무엇을 맡길지, 어디에 사람이 남을지, 첫 단계를 담았습니다.

**날짜:** 2026-06-06
**과제(한 줄):** 들어오는 송장에서 정해진 항목을 뽑아 회계 시트에 자동으로 채우기.

---

## 판정

### 🟢 FULL AUTOMATION (Human-out-of-the-loop)

**한 문장 의미:** 사람이 매 건을 보지 않고 자동으로 돌리되, 당신은 시스템의 주인으로서 표본 감사만 하고 언제든 멈출 수 있으면 됩니다.

> 4단계: **1. FULL AUTOMATION** · 2. HUMAN-ON-THE-LOOP · 3. HUMAN-IN-THE-LOOP · 4. INTERACTIVE / AUGMENTATION
> 당신의 과제는 **1단계**.

---

## 두 축 맵 — 검증가능성 × 도달가능성

우리는 두 가지 **독립된** 질문으로 판단합니다.

- **검증가능성(가로축):** 결과가 맞는지 싸게·객관적으로 확인할 수 있나? → **높음(V1)**. 합계·세액 검산으로 즉시 확인.
- **도달가능성(세로축):** AI가 애초에 생성할 수 있는 영역인가? → **높음(R1)**. 답이 송장에 이미 있음(추출/재표현).

둘 다 높으면 **우상단 = 자동화 영역**. 이 과제의 네 단계는 모두 우상단에 모입니다(HTML 리포트의 산점도 참고).

| 단계 | 검증가능성 | 도달가능성 | 사분면 |
| --- | --- | --- | --- |
| ① 수집 | 높음 | 높음 | 자동화 영역 |
| ② 추출 | 높음 | 높음 | 자동화 영역 |
| ③ 검증 | 매우 높음 | 높음 | 자동화 영역 |
| ④ 기록 | 높음 | 높음 | 자동화 영역 |

> 만약 여기에 **대금 지급**을 연결하면, 그 단계는 검증가능성은 높아도 *이해관계/비가역성*이 커져 HUMAN-IN-THE-LOOP로 빠집니다.

---

## 왜 이 수준인가 (요인별 + 출처)

- **검증가능성 — 최상위 레버(V1).** 합계·세액이 대조되고 항목은 기계 검산 가능 — 즉시·객관적으로 확인됩니다 ([karpathy-verifiability], [mindstudio-map]).
- **도달가능성 — 높음(R1).** 답이 송장에 이미 적혀 있어 AI는 추출·재표현만 하면 됩니다. 새 아이디어가 필요 없습니다 ([chollet-measure]).
- **소비 방식 — 자동 소비.** 결과가 시트로 바로 흘러가고 표본만 감사 — 매 건을 사람이 읽을 필요 없음 ([mindstudio-map]).
- **이해관계/가역성 — 낮고 가역.** 잘못된 항목은 정정 가능(지급은 범위 밖) ([parasuraman-2000], [openai-agents-guide]).
- **양/빈도 — 매일·대량.** 자동화 투자 가치 충분 ([zwingmann-aug]).
- **명세 가능성 — 높음.** 가져오기 → 인식 → 검산 → 기록의 고정 레시피 ([anthropic-agents]).
- **감독 가능성 — 충분.** 예외 큐와 표본 감사로 제때 잡힘 ([sae-j3016]).
- **개인 영향 — 없음.** 특정 개인에 대한 결정이 아님 ([gdpr-22]).

**요약:** 두 핵심 축이 모두 높고(V1 + R1) 위험·명세·감독 요인이 받쳐줘 **FULL AUTOMATION**이 적정. 단, "맡기고 잊기"는 표본 감사 + 정지 스위치 위에서만 성립합니다(human-in-command) ([anthropic-autonomy]).

---

## 단계 분해

| 단계 | 하는 일 | 수준 |
| --- | --- | --- |
| (a) 수집 | 받은 송장을 한 곳으로 | **FULL AUTOMATION** |
| (b) 추출 | 정해진 항목 인식 → 구조화 | **FULL AUTOMATION** |
| (c) 검증 | 합계·세액 자동 대조, 불일치는 예외 큐 | **FULL AUTOMATION** |
| (d) 기록 | 시트에 자동 입력 | **FULL AUTOMATION** |

**경계 주의:** *대금 지급*을 붙이면 그 단계만 **HUMAN-IN-THE-LOOP**(사람 승인 후 지급)로 떼어내세요 ([parasuraman-2000], [openai-agents-guide]).

---

## 추천 셋업

**도구 수준: 정해진 워크플로우**(자율 에이전트 아님) — 단계가 고정·명세 가능 ([anthropic-agents]).

1. 수신함/폴더에서 송장 자동 수집.
2. 추출 프롬프트 + 합계·세액 검산 규칙.
3. 검산 실패·저신뢰 항목은 **예외 큐**로 → 사람 처리.
4. 처음 몇 주는 검토 폴더에 쌓고 표본 확인 후 반영.

---

## 가드레일 & 체크포인트

- **검산 게이트:** 합계 ≠ 항목합 또는 세액 불일치 → 자동 반려.
- **신뢰도 임계:** 저신뢰 필드는 자동 통과 금지.
- **표본 감사:** 매일 N건 무작위 점검.
- **정지 스위치:** 전체를 한 번에 멈출 방법 — 당신이 주인 ([eu-ai-act-14]).
- **출처 보존:** 각 항목의 원본 위치 추적 가능.

---

## 작게 시작해 자율성 올리기

- **1~2주 — 매건 검토(HUMAN-IN-THE-LOOP):** 검토 폴더 + 사람 확인. 정확도/예외 패턴 파악.
- **3~6주 — 표본 감사(HUMAN-ON-THE-LOOP):** 자동 반영 + 예외 큐 + 매일 표본 점검.
- **2개월+ — 맡기고 잊기(FULL AUTOMATION):** 깨끗한 실적이 쌓이면 주간 감사로. 예외 규칙·정지 스위치는 영구 유지 ([hitl-hotl]).

---

## 시작 프롬프트

**1 — 송장 추출(핵심 일꾼):**

```text
너는 송장 데이터 추출기야. 아래 송장에서 { 송장번호, 발행일, 공급처, 통화, 항목[{품목,수량,단가,금액}], 소계, 세액, 합계 } 를 JSON으로 뽑아줘. 규칙: 송장에 적힌 값만 사용(없으면 null, 추정 금지); 항목합=소계, 소계+세액=합계 검산하고 안 맞으면 "needs_review":true 와 이유; 불확실 필드는 "low_confidence"에 나열. 송장: [붙여넣기]
```

**2 — 자기 검산:**

```text
방금 뽑은 JSON을 원본과 다시 대조해. 검산이 맞고 빠진 항목이 없으면 "ok":true, 하나라도 어긋나면 "needs_review":true.
```

---

## 주의할 위험 / 언제 재평가

- **새로운 양식:** 못 보던 공급처/레이아웃에서 인식 흔들림 — 예외 큐 비율 상승 시 점검 ([sae-j3016]).
- **조용한 오류:** 검산은 통과하나 공급처명 오기 등 — 표본 감사가 방어선 ([karpathy-verifiability]).
- **범위 확장(지급):** 지급을 붙이면 비가역·고이해관계 → 그 단계는 HUMAN-IN-THE-LOOP ([openai-agents-guide]).
- **통화·세율 가정:** 임의 가정 금지, 규칙 고정 또는 예외 처리.

---

## 출처

- [karpathy-verifiability] — Andrej Karpathy, *The Verifiability Thesis* — https://karpathy.bearblog.dev/verifiability/
- [mindstudio-map] — MindStudio, *Karpathy Verifiability Framework* — https://www.mindstudio.ai/blog/karpathy-verifiability-framework-decide-what-to-automate-workflow
- [chollet-measure] — François Chollet, *On the Measure of Intelligence* (2019) — https://arxiv.org/abs/1911.01547
- [anthropic-agents] — Anthropic, *Building Effective Agents* — https://www.anthropic.com/research/building-effective-agents
- [anthropic-autonomy] — Anthropic, *Measuring AI Agent Autonomy in Practice* — https://www.anthropic.com/research/measuring-agent-autonomy
- [parasuraman-2000] — Parasuraman, Sheridan & Wickens (2000) — https://pubmed.ncbi.nlm.nih.gov/11760769/
- [openai-agents-guide] — OpenAI, *A Practical Guide to Building Agents* — https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
- [zwingmann-aug] — Tobias Zwingmann, *AI Augmentation vs AI Automation* — https://blog.tobiaszwingmann.com/p/ai-augmentation-vs-ai-automation
- [sae-j3016] — ANSI, *SAE Levels of Driving Automation (J3016)* — https://blog.ansi.org/ansi/sae-levels-driving-automation-j-3016-2021/
- [hitl-hotl] — ByteBridge, *From Human-in-the-Loop to Human-on-the-Loop* — https://bytebridge.medium.com/from-human-in-the-loop-to-human-on-the-loop-evolving-ai-agent-autonomy-c0ae62c3bf91
- [eu-ai-act-14] — EU, *EU AI Act Article 14* — https://artificialintelligenceact.eu/article/14/
- [gdpr-22] — EU, *GDPR Article 22* — https://gdpr-info.eu/art-22-gdpr/

---

## 이 파일 사용법 (빌드 브리프)

이건 요약이 아니라 **프로젝트 브리프**입니다. 이 파일을 통째로 Claude Code(또는 쓰는 AI 빌더)에 주고 *"이 계획대로 만들어줘"* 라고 하면 됩니다 — 필요한 게 다 들어 있습니다:

- **무엇을 만들지** — 추천 셋업(도구 수준 + 먼저 만들 것).
- **바로 쓸 부품** — 시작 프롬프트(붙여넣기 가능).
- **지킬 한계** — 가드레일 + 판정 수준(AI가 혼자 해도 되는 범위 vs. 사람이 남는 지점).
- **키우는 법** — 작게 시작해 자율성 올리기.

과제의 이해관계·대상·성격(특히 범위에 지급이 붙는지)이 바뀌면 다시 상담해 수준을 재조정하세요.
