# medcurate-board

> **가벼운 협업 구조의 시험판입니다** (2026-12-14 시작, 2주 써 보고 고칩니다).
> "초안"이라고 적힌 내용은 담당자 확인 전입니다. 이 repo가 public인 동안에는 실험 결과를 적지 않습니다.
> 비교용으로 더 단순한 시험판도 있습니다: [medcurate-minimal](https://github.com/JungOhLee/medcurate-minimal) (전체 설명, 사람별 페이지, 컴포넌트 폴더 세 개만).

코딩 에이전트(Claude Code, Codex, OpenCode)가 로컬 LLM으로 병원 원자료 표에서 연구용 데이터셋을 만듭니다. 그 결과를 임상의가 만든 gold cohort와 비교해, 에이전트가 어디서 어떻게 실패하는지 분석합니다.

이 repo는 팀의 게시판입니다. 목표, 정해진 것, 실험 계획과 결과 요약, 공통 코드 쓰는 법만 둡니다. 실험 코드, 출력, 수치, 보고서는 워크스테이션에 있고 여기에는 올리지 않습니다.

## 어디를 보면 되나

| 알고 싶은 것 | 볼 곳 |
|---|---|
| 무슨 실험을 했고 무엇을 할 예정인가 | [EXPERIMENTS.md](EXPERIMENTS.md) |
| 무엇이 정해졌나 | [DECISIONS.md](DECISIONS.md) |
| 누가 지금 무엇을 하고, 누구에게 무엇을 요청했나 | [people/](people/) |
| 남의 평가나 코드를 가져다 쓰려면 | [shared/](shared/README.md) |
| 설계와 구상 문서 | [docs/](docs/README.md) |
| 이 repo를 쓰는 규칙 (사람과 AI 공용) | [AGENTS.md](AGENTS.md) |
| 왜 이런 구조인가 | [docs/why-this-structure.md](docs/why-this-structure.md) |

## 연구 질문

1. harness와 로컬 모델에 따라 큐레이션 결과가 어떻게 달라지나?
2. 설정(context, work notes, thinking, subagents, 시간 예산)을 하나씩 바꾸면 결과가 어떻게 바뀌나?
3. 에이전트는 어느 단계(stage)에서, 왜 실패하나?

## 정해진 것

최근 결정입니다. 전체와 이유는 [DECISIONS.md](DECISIONS.md)에 있습니다.

- 2026-12-14 협업 구조는 "실험 목록 한 장 + 얇은 사람 페이지"로 간다.
- 2026-12-14 워크스테이션에서 GitHub로 직접 push한다. push 전 검사를 하나 둔다.
- 2026-12-13 담당: 실험 뼈대는 현준, workflow와 단계 정의는 종권, 평가와 오류 분류는 혜원.

## 구상 중 (아직 정하지 않음)

| 무엇 | 누가 정하나 | 관련 |
|---|---|---|
| 결과를 GitHub에 어디까지 쓸 수 있나 ("수치"의 선) | PI | [AGENTS.md](AGENTS.md) 7번 |
| 논문용 평가 기준 (commit, gold 버전, 분모와 실패 처리) | PI, 혜원 | [shared/evaluation.md](shared/evaluation.md) |
| 공통 코드의 기준 줄기를 언제 한곳으로 모으나 | PI, 현준 | [shared/README.md](shared/README.md) |
| `stage`라는 말의 두 가지 뜻 (세션 단계, 작업 단위) 중 어느 쪽 이름을 바꾸나 | 현준, 종권 | [people/hyeonjun](people/hyeonjun/README.md) |
| 실패 신호 id를 오류 분류 코드와 맞출지 | 현준, 혜원 | [people/hyewonj](people/hyewonj/README.md) |
| 평가 가능 항목 목록 | 종권, 혜원 | [people/jgpark](people/jgpark/README.md) |
| 본 실험의 repeat 수 | PI | [EXPERIMENTS.md](EXPERIMENTS.md) |

## 사람

| 누구 | 맡은 일 | 페이지 |
|---|---|---|
| 현준 | 실험 뼈대: harness, sandbox, 모델 serving, 실험 matrix, 실행 기록 | [people/hyeonjun](people/hyeonjun/README.md) |
| 종권 | workflow와 단계 정의: stage, mode, 에이전트가 받는 문서 | [people/jgpark](people/jgpark/README.md) |
| 혜원 | 평가와 오류 분류: 채점 방법, 오류 분류 체계, 보고 방식 | [people/hyewonj](people/hyewonj/README.md) |
| PI | 방향과 결정 | [people/jolee](people/jolee/README.md) |

맡은 일은 유지보수 책임을 뜻합니다. 다른 사람도 그 부분의 코드를 고치고 새 방법을 시험할 수 있습니다.

## 용어

| 말 | 뜻 | 예 |
|---|---|---|
| 실험 | [EXPERIMENTS.md](EXPERIMENTS.md)의 한 줄. 질문 하나와 그 답을 얻으려는 실행 묶음 | `qwen38-baseline` |
| cell | 실험 안의 설정 조합 하나 | claude_code × qwen38 |
| run | cell 하나를 한 번 띄운 것 (Slurm job 하나) | |
| episode | 에이전트의 시도 한 번 (repeat 하나) | repeat 2/3 |
| stage | 작업 단위 | map, define, screen, collect, check |
| mode | episode 하나가 맡는 stage 묶음 | `curate`, `table` |
| structure | 순서를 누가 지키나 | S0 자유, S1 문서로 지시, S2 harness가 강제 |
| `WS:<실험>` | 워크스테이션의 `research_auto_curation/shared/results/<실험>/` | `WS:qwen38-baseline` |
