<a id="top"></a>

# 자동화 레벨 어드바이저 · Automation Level Advisor

🇰🇷 **한국어** &nbsp;|&nbsp; 🇬🇧 **[English ↓](#english-version)** &nbsp;|&nbsp; 🌐 **[온라인 데모 / Live demos](https://minwoopark2026.github.io/automation-level-advisor/)**

> 🇰🇷 한국어 전문이 먼저 나오고, 이어서 🇬🇧 English 전문이 이어집니다.
> Korean version first; the full English version follows below.

---

일상 언어로 작업을 설명하면, 짧은 인터뷰를 통해 **사람이 얼마나 개입해야
하는지**를 파악하고, 바로 쓸 수 있는 계획과 프로젝트 시작용 리포트 2개를
만들어 주는 **AI 자동화 컨설턴트** 역할의 Skill입니다. Claude Code와 OpenAI
Codex 모두에서 동작합니다.

**비개발자**를 위해 만들었습니다. 전문 용어는 한 줄 설명 없이 쓰지 않습니다.
격려하되, 겸손하고, 한계에 대해 정직합니다.

---

## 호환성

Skill 본체는 `automation-level-advisor/` 폴더에 들어 있습니다.

- Claude Code는 `SKILL.md`를 읽습니다.
- OpenAI Codex는 `SKILL.md`를 읽고, UI 메타데이터로 `agents/openai.yaml`도
  사용합니다.

`README.md`와 `demo-output/` 폴더는 프로젝트 문서와 예시이며, 설치되는 Skill
폴더 안에 꼭 있어야 하는 것은 아닙니다.

---

## 무엇이 다른가

많은 조언은 *어떤 일을 자동화하는 게 비용 대비 가치가 있는지*(돈/ROI 문제)를
알려줍니다. 이 Skill은 그와는 다른, 더 중요한 질문에 답합니다.

> **사람이 어느 정도까지 개입해야 하는가?**

이것은 ROI 축이 아니라 **감독(oversight) / 개입 수준(loop-level)** 축입니다.
*AI가 혼자 처리*하는 쪽부터 *사람이 주도하고 AI는 보조만 하는* 쪽까지의
스펙트럼에서 작업의 위치를 잡아 주고, 일이 잘못되지 않도록 사람이 확인할
체크포인트를 어디에 둘지 알려 줍니다.

이 Skill은 AI의 결과물을 **검증(verifiability)** 할 수 있는지를 묻는 데서 그치지
않고, 그 답을 애초에 AI가 **만들어 낼 수 있는지**(우리는 이를
**도달 가능성(reachability)** 이라 부릅니다)까지 묻습니다. AI는 학습한 범위 안에서
재조합하는 데 강하지만, 어떤 답은 학습 데이터 *밖*에 있어서 — 재조합이 아니라
외삽(extrapolation)이 필요해서 — 아무리 프롬프트를 다듬거나 추론을 더해도 닿지
못합니다. 그런 답은 사람이 처음 만들어 내고 AI가 보조해야 합니다. 진정으로
새로운 창작적 목소리, 패러다임 전환, 완전히 새로운 방법론, 독창적인 학제 간
융합 등이 그 예(하나의 예일 뿐입니다)입니다. 검증 가능성과 도달 가능성은 서로
독립적인 두 질문이며, 둘 중 어느 하나만으로도 작업을 사람 주도 쪽으로 밀어낼
수 있습니다.

---

## 네 가지 레벨

가장 자율적인 것부터 가장 사람 중심인 것 순서로:

1. **완전 자동화 (FULL AUTOMATION, 사람이 루프 밖에 있음)** — 미리 정해 둔
   가드레일 안에서 AI가 처음부터 끝까지 혼자 실행합니다. 사람은 시스템을
   소유하고 언제든 중단시킬 수 있지만, 매 실행에 손대지는 않습니다.
2. **휴먼 온 더 루프 (HUMAN-ON-THE-LOOP, 감독하고 개입)** — AI가 스스로
   행동하고, 사람은 지켜보며 표본 점검하고, 필요하면 무시하거나 중단시킬 수
   있습니다.
3. **휴먼 인 더 루프 (HUMAN-IN-THE-LOOP, 매 단계 승인)** — AI가 초안을 만들거나
   제안하고, 무엇이든 실제로 적용되기 전에 사람이 승인합니다.
4. **인터랙티브 / 증강 (INTERACTIVE / AUGMENTATION, 사람이 주도하고 AI가 보조)**
   — 손 떼는 자동화가 아닙니다. AI는 브레인스토밍 파트너이고, 실행과 결정은
   처음부터 끝까지 사람이 합니다.

하나의 작업은 보통 여러 단계로 나뉩니다(정보 수집 → 분석/초안 → 결정 → 실행).
단계마다 레벨이 다를 수 있으므로, 이 Skill은 그중 일부를 안전하게 자동화할 수
있는 지점을 항상 짚어 줍니다.

---

## 설치

전체 저장소가 아니라 `automation-level-advisor/` 폴더를 설치하세요.

**Claude Code, 모든 프로젝트:**

```bash
cp -R automation-level-advisor ~/.claude/skills/
```

**Claude Code, 특정 저장소 하나:**

```bash
cp -R automation-level-advisor /path/to/your-repo/.claude/skills/
```

**OpenAI Codex, 모든 프로젝트:**

```bash
cp -R automation-level-advisor ~/.codex/skills/
```

복사한 뒤에는 Skill 목록이 갱신되도록 해당 앱/세션을 다시 시작하세요.

---

## 사용 방법

자연스럽게 말하면 됩니다. 다음과 같은 경우에 Skill이 작동합니다.

- **"이거 자동화해야 할까?"** 류의 질문을 할 때,
- 특정 비개발자 작업에 AI를 **어떻게** 활용할지 물을 때,
- 또는 **이름으로 직접 부를 때**: "automation level advisor 써 줘".

그러면 다음을 진행합니다.

1. 선호하는 언어를 묻고, 상담 전체를 그 언어로 진행합니다.
2. 설명이 모호하면 작업을 구체화합니다.
3. 짧고 편안한 인터뷰를 한 번에 한 질문씩 진행합니다.
4. 작업을 네 가지 레벨 중 정확히 하나로 분류하고, 모든 판단을 쉬운 말로
   설명하며 근거 출처를 함께 제시합니다.
5. 설정 방법, 가드레일, 작게 시작해 단계적으로 키우는 계획, 예시 프롬프트를
   추천합니다.

---

## 무엇을 얻나

상담이 끝나면, 확인된 출력 디렉터리에 리포트 파일 2개를 저장합니다.

- `<task>.md` — 보관하고 편집하며 실행에 옮길 수 있는 프로젝트 시작용 리포트.
- `<task>.html` — 루프 스펙트럼 다이어그램, 요인 스코어카드, 실행 체크리스트,
  단계적 확장 사다리, 근거 링크가 담긴 친근하고 시각적인 리포트.

둘 다 같은 내용을 담습니다: 결론, 이해한 작업 내용, 요인별 근거, 단계별 분해,
추천 설정, 가드레일, 단계적 확장 계획, 시작용 프롬프트, 주의할 위험, 출처.

---

## 직접 살펴보기

`demo-output/` 폴더에는 네 가지 레벨 각각에 대한 Markdown·HTML 예시 리포트가
있습니다. 아래 **온라인** 링크를 누르면 브라우저에서 바로 볼 수 있고, 저장소를
내려받았다면 `demo-output/`의 `.html` 파일을 직접 열어도 됩니다.
(전체 데모: <https://minwoopark2026.github.io/automation-level-advisor/>)

| 예시 | 레벨 | 언어 | 온라인 |
| --- | --- | --- | --- |
| 인보이스 항목 → 회계 시트 | **완전 자동화** | 한국어 | [▶ 보기](https://minwoopark2026.github.io/automation-level-advisor/demo-output/invoice-extraction.html) |
| 매물·딜 모니터링과 선별 알림 | **휴먼 온 더 루프** | 한국어 | [▶ 보기](https://minwoopark2026.github.io/automation-level-advisor/demo-output/deal-monitoring.html) |
| 인바운드 지원 티켓 자동 분류·라우팅 | **휴먼 온 더 루프** | 영어 | [▶ 보기](https://minwoopark2026.github.io/automation-level-advisor/demo-output/support-ticket-triage.html) |
| 연구 논문 → 한눈에 보는 HTML 요약 | **휴먼 인 더 루프** | 한국어 | [▶ 보기](https://minwoopark2026.github.io/automation-level-advisor/demo-output/paper-to-html-summary.html) |
| 새로운 학제 간 프레임워크 개척 | **인터랙티브 / 증강** | 한국어 | [▶ 보기](https://minwoopark2026.github.io/automation-level-advisor/demo-output/interdisciplinary-framework.html) |

---

## 근거 자료

모든 추천은 발표된 연구와 업계 가이드라인에 기반합니다. 전체 인용 목록은
`automation-level-advisor/references/sources.md`에 있고, 각 판단 요인의 근거는
`automation-level-advisor/references/frameworks.md`에 있습니다.

---

## 라이선스

[MIT 라이선스](LICENSE)로 배포됩니다. 자유롭게 사용·수정·재배포할 수 있으며,
저작권 및 라이선스 고지는 유지해 주세요.

<br>

---
---

<a id="english-version"></a>

# English

🇰🇷 **[한국어 ↑](#top)** &nbsp;|&nbsp; 🇬🇧 **English** &nbsp;|&nbsp; 🌐 **[Live demos](https://minwoopark2026.github.io/automation-level-advisor/)**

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
levels. Click a **Live** link to open one in your browser, or open the `.html`
files in `demo-output/` directly if you have cloned the repo.
(All demos: <https://minwoopark2026.github.io/automation-level-advisor/>)

| Example | Level | Language | Live |
| --- | --- | --- | --- |
| Invoice fields -> accounting sheet | **FULL AUTOMATION** | Korean | [▶ View](https://minwoopark2026.github.io/automation-level-advisor/demo-output/invoice-extraction.html) |
| Deal and listing monitoring with curated alerts | **HUMAN-ON-THE-LOOP** | Korean | [▶ View](https://minwoopark2026.github.io/automation-level-advisor/demo-output/deal-monitoring.html) |
| Auto-triage and route inbound support tickets | **HUMAN-ON-THE-LOOP** | English | [▶ View](https://minwoopark2026.github.io/automation-level-advisor/demo-output/support-ticket-triage.html) |
| Research papers -> easy-to-scan HTML summaries | **HUMAN-IN-THE-LOOP** | Korean | [▶ View](https://minwoopark2026.github.io/automation-level-advisor/demo-output/paper-to-html-summary.html) |
| Pioneering a novel interdisciplinary framework | **INTERACTIVE / AUGMENTATION** | Korean | [▶ View](https://minwoopark2026.github.io/automation-level-advisor/demo-output/interdisciplinary-framework.html) |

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
