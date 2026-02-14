# Paper Helper 문서 (oh-my-opencode 기반)

[English README](README.md)

논문 리서치 실무에서 가장 큰 비용은 반복 작업과 재검토 시간입니다. 자료 찾기, 선별, 근거 확인을 매번 수동으로 반복하면 의사결정까지 걸리는 시간이 길어집니다.
이 저장소는 `/paper` 실행을 표준 파이프라인(탐색-선별-심화분석-근거검증)으로 고정해, 같은 품질의 결과를 더 빠르게 만들고 리서치 소요 시간을 줄이기 위한 프로젝트 로컬 템플릿입니다.

## 출처와 기반 (oh-my-opencode 기반)

이 문서/템플릿 패키지는 처음부터 `oh-my-opencode` 에이전트 시스템을 기반으로 구성되었습니다.
별도의 독자 프레임워크를 새로 만든 것이 아니라, upstream 아키텍처를 paper-only 로컬 워크플로에 맞게 좁혀 재구성한 형태입니다.
즉, 커맨드에서 에이전트로 위임하는 실행 구조, 오케스트레이터 중심 구성, skill 조합 방식은 `oh-my-opencode`의 동작 철학을 그대로 따르며,
이 저장소는 이를 `/paper` 실행, 로컬 재현성, 리서치 리드타임 단축에 맞춰 실무적으로 바로 쓸 수 있게 정리한 프로젝트 로컬 운영 레이어입니다.

## 만든이유

- 반복 탐색/선별/근거확인에 드는 시간을 줄이고, 의사결정 리드타임을 단축하기 위해
- 리서치 품질을 유지하면서도 결과 산출 속도를 높이기 위해
- 팀이 동일한 실행 기준으로 빠르게 재사용할 수 있게 하기 위해

## 무엇이 포함되어 있는지

- 고정 오케스트레이터: `paper-sisyphus`
- 명령 템플릿: `/paper`
- 로컬 설정 템플릿: `<project>/opencode.json`, `<project>/.opencode/*`
- 설치 프롬프트: `INSTALLATION_AI_PROMPT.md`
- 아키텍처/수정 가이드: `docs/AGENT_ARCHITECTURE.md`
- 템플릿 대상 경로 안내: `templates/README.md`

## 로컬 최종 구조

```text
<project>/
  opencode.json
  .opencode/
    oh-my-opencode.json
    command/
      paper.md
```

## 템플릿 -> 대상 경로 매핑

- `templates/opencode.json.example` -> `<project>/opencode.json`
- `templates/oh-my-opencode.json.example` -> `<project>/.opencode/oh-my-opencode.json`
- `templates/paper-command.md.example` -> `<project>/.opencode/command/paper.md`

빠른 확인은 `templates/README.md`를 보면 됩니다.

## 설치 방법

1. 에이전트 설치: `INSTALLATION_AI_PROMPT.md`를 OpenCode 세션에 붙여 넣기
2. 수동 설치: 위 매핑대로 템플릿 파일을 복사
3. 설치 완료 후 `/paper` 스모크 테스트 1회를 실행하고 PASS/FAIL 결과를 남기기

## 필수 규칙

- 에이전트 키와 `subagent_type`은 `paper-sisyphus`로 통일
- `load_skills`는 아래 4개를 유지
  - `paper-librarian`
  - `paper-triage`
  - `paper-deep-dive`
  - `evidence-critic`
- API 키는 템플릿의 placeholder 값을 로컬에서 직접 교체
- 실제 키는 절대 커밋하지 않기

## 실행/검증

```bash
opencode
```

확인 항목:

1. `/paper`가 명령 목록에 표시
2. `/paper <query>` 실행 시 위임 결과 출력
3. 결과에 원문/출처 링크 포함
4. 근거 약한 주장에 `[verification-needed]` 표기
5. 위 4개 항목에 대해 최종 PASS/FAIL 테스트 결과를 기록

## 라이선스/출처

- Upstream project: `oh-my-opencode`
- Upstream repository: `https://github.com/code-yeongyu/oh-my-opencode`
- Upstream package license (metadata): `SUL-1.0`
- Upstream license text: `https://github.com/code-yeongyu/oh-my-opencode/blob/master/LICENSE.md`
- 추가 고지: `LICENSES.md`
