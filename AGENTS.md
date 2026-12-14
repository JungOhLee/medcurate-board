# 이 repo를 쓰는 법

사람과 AI 에이전트가 같이 읽는 규칙입니다. `CLAUDE.md`는 이 파일을 불러오기만 합니다.

이 repo에는 목표, 정해진 것, 실험 계획과 결과 요약, 공통 코드 쓰는 법만 있습니다.
실험과 보고서는 워크스테이션의 자기 폴더(`research_auto_curation/users/<id>/`)에서 원하는 방식으로 합니다.

먼저 읽을 것: [README.md](README.md) → [EXPERIMENTS.md](EXPERIMENTS.md) → 일을 맡긴 사람의 `people/<id>/README.md`

## 처음 한 번 (clone마다)

```bash
git config user.name  "<내 이름 또는 GitHub id>"
git config user.email "<GitHub noreply 주소>"     # public repo라 commit의 메일 주소가 그대로 보입니다
git config core.hooksPath tools/hooks             # push 전 검사를 켭니다
```

## 규칙

1. 나는 이 clone의 `git config user.name`에 적힌 사람을 대신해 일한다. 누구인지 분명하지 않으면 묻는다.
2. 실험은 `users/<나>/`에서 자유롭게 한다. 남의 폴더는 읽기만 하고 요청 없이 고치지 않는다.
3. 공용 GPU를 많이 쓰거나, 남에게 영향을 주거나, 논문 후보인 실험은 [EXPERIMENTS.md](EXPERIMENTS.md) 맨 아래에 한 줄 추가한다. 작은 탐색은 적지 않아도 된다.
4. 실험이 끝나면 그 줄의 상태를 고치고, 보고서 하나와 manifest를 워크스테이션 `shared/results/<실험>/`에 둔다 ([shared/results_template](shared/results_template/README.md)).
5. 목록의 줄은 제자리에서 고치고 순서를 바꾸지 않는다. push 직전에 `git pull --rebase`를 한다. 서로 다른 줄의 충돌은 둘 다 살린다. 같은 줄이 서로 다르게 고쳐졌으면 사람에게 묻는다.
6. `people/<나>/README.md`에는 지금, 다음, 요청만 쓴다. 실험의 상태와 결과는 다시 쓰지 않고 실험 이름으로 가리킨다. 풀린 요청은 지운다.
7. 환자 데이터, run 출력, 로그, 실제 결과로 만든 html은 GitHub나 외부 서비스로 보내지 않는다. **이 repo가 public인 동안에는 관측한 결과를 숫자로도 말로도 쓰지 않는다.** 질문, 설계, 상태, 위치(`WS:<실험>`)만 쓴다. private으로 바꾼 뒤의 기준은 PI가 정한다.
8. `git add`는 파일 이름을 적어서 한다 (`git add .`, `git add -A`를 쓰지 않는다). `--no-verify`를 쓰지 않는다. remote는 팀 repo만 쓴다.
9. 공통 코드는 누구나 고칠 수 있다. 실행 방식이나 채점의 의미가 바뀌는 변경은 관련된 사람과 검토한 뒤 넣는다.
10. 논문 후보 실험에는 실제 실행 설정과 평가 commit을 남긴다. 재채점은 원본 결과를 덮어쓰지 않고 새 폴더에 둔다.
11. 결정은 사람이 한다. 정해진 것은 [DECISIONS.md](DECISIONS.md)에 한 줄로 추가하고, 합의 전인 문서는 맨 위에 "구상"이라고 쓴다. 이미 있는 결정 줄은 고치지 않는다.
12. 일을 마칠 때 EXPERIMENTS.md와 내 페이지에 고칠 것이 있는지 사람에게 묻는다.

## 기록하는 세 번의 순간

| 언제 | 하는 일 | 에이전트에게 하는 말 |
|---|---|---|
| 실험을 시작할 때 | 3번 기준에 들면 목록에 한 줄 | "이 실험을 목록에 올려 줘" |
| 끝났을 때 | 줄을 고치고, 보고서 하나와 manifest를 `shared/results/<실험>/`에 | "끝났으니 목록을 고치고 결과 폴더에 넣어 줘" |
| 회의 전 | 내 페이지의 지금, 다음, 요청 | "내 페이지를 갱신해 줘" |

회의에서는 EXPERIMENTS.md를 먼저 보고, people 페이지를 차례로 훑습니다.

## push 전 검사

`tools/hooks/pre-push`가 보내려는 commit을 검사합니다. 데이터 형식 파일, 결과와 데이터 폴더, 큰 파일과 바이너리, `docs/` 밖의 html, 식별 번호처럼 보이는 숫자, 허용하지 않은 remote를 막습니다. 설정은 [tools/hooks/pushcheck.conf](tools/hooks/pushcheck.conf)에 있습니다.

이 검사는 실수를 막는 장치이고 반출을 보장해서 막지는 못합니다. 걸렸을 때 `--no-verify`로 넘기지 말고 파일을 빼거나 사람에게 묻습니다.
