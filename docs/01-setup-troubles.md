# 01. 세팅 삽질 기록: 실습 폴더를 세 곳에 만들어 본 이유

과제 첫 줄은 간단해 보였다.

> 업무용 `CLAUDE.md`나 `CLAUDE.local.md`가 없는 위치에 새 상위 폴더를 만드세요. (교안 셀 23 요약)

그런데 제 PC에는 Claude Code에게 주는 **개인 지시 레이어**가 여러 겹 깔려 있었고, 폴더를 어디에 만드느냐에 따라 같이 읽히는 지시가 달라졌다. 이 문서는 그걸 알아내기까지의 기록이다.

> 경로 표기: 폴더 위치는 PC마다 다르므로 `…\project`처럼 폴더 이름만 적었다. 따라 할 때는 내 PC의 폴더로 바꿔 읽으면 된다.
>
> - `…\project` — **작업 루트**. 작업자의 프로젝트 워크스페이스이고, 업무용 지시가 시작되는 곳이다.
> - `…\project_claude` — **실습 루트**. 업무용 `CLAUDE.md`가 없는 Claude 실험 전용 워크스페이스다.
> - `~` — 홈 폴더다. 레이어 1이 여기에 있다.

---

## 1. 배경: 내 PC의 지시 파일 레이어

Claude Code는 실행한 폴더에서 **위로 올라가며** `CLAUDE.md`를 찾고, 홈 폴더의 `~/.claude/CLAUDE.md`는 **어디서 실행하든** 읽는다.

내용은 공개할 수 없지만, 제 PC에는 홈 폴더의 개인 지시(레이어 1) 말고도 **작업 루트 아래에 업무용 지시 여러 개가 계층형으로** 깔려 있다. 실습 폴더를 어느 깊이에 만드느냐에 따라 위쪽의 업무용 지시들이 함께 읽힌다.

```text
…\
├── project\                   ← 작업 루트 (업무용 지시가 계층형으로 있음)
│   └── …\
│       ├── try-2-folder\      ← 생각했지만 불발 시도 2: 레이어 1 + 업무용 지시들
│       └── …\
│           ├── try-1-folder\  ← 생각없이 시도 1: 레이어 1 + 업무용 지시들
│           └── context-lab\   ← 이 저장소 (개발만, 실습은 실습 폴더)
└── project_claude\            ← 실습 루트 · 최종 (레이어 1만)
```

---

## 2. 시도 1: 생각 없이 평소 프로젝트 폴더 안 → 업무용 지시들

처음에는 평소 프로젝트를 만들던 곳에 실습 폴더를 만들었다.

- 안내판 `CLAUDE.md`와 규칙 두 개(`rules/todo-collect.md`, `rules/todo-priority.md`)를 만들고, 비교용 `-no-guide` 폴더도 옆에 만들었다.
- 그런데 이 위치에서는 레이어 1에 더해 **업무용 지시들이** 같이 읽힌다. 과제가 말한 "업무용 `CLAUDE.md`가 없는 위치"가 아니었다.

> 📸 캡처 자리: 시도 1 폴더에서 `/context all`의 `Memory files`
> `../results/captures/01-01-try1-context-all.png`

---

## 3. 시도 2: 생각했지만 불발, 프로젝트 밖 테스트 폴더 → 여전히 업무용 지시

설치형 도구를 구경하려고 프로젝트 폴더 밖의 테스트 폴더에 실습 폴더를 만들었다.

- 프로젝트 폴더 쪽 업무용 지시는 빠진다.
- 하지만 여전히 `…\project` 아래라 **작업 루트의 업무용 지시는** 여전히 읽힌다. 바로 위 폴더에는 `CLAUDE.md`가 없었지만, 더 올라간 `…\project`에서 걸린다.

> 📸 캡처 자리: 시도 2 폴더에서 `/context all`의 `Memory files`
> `../results/captures/01-02-try2-context-all.png`

---

## 4. 왜 문제인가

### 4-1. 과제 조건

교안은 `/context all`에 업무용 `CLAUDE.md`가 보이면 원본과 복사본을 **함께** 그런 파일이 없는 곳으로 옮겨 처음부터 비교하라고 한다(셀 25). 작업 루트 아래의 지시들이 바로 그 업무용 지시다.

### 4-2. 읽기 기록이 오염될 수 있다 (가장 큰 걱정)

업무용 지시 중에는 **다른 지시 문서를 찾아 읽게 하는 것**이 있다. 이 지시를 따르면 Claude가 **규칙 파일이 아닌 다른 문서를 Read로 열 수** 있다.

그러면 무관한 요청인데도 `Ctrl+O`에 읽은 파일이 찍혀 **읽기 O**처럼 보인다. 과제에서 배점이 가장 큰 항목(30점)이 바로 이 읽기 기록이라 그대로 두기 어려웠다.

> 이 부분은 지시문을 보고 한 **추측**이다. 실제로 그렇게 읽는지는 확인하지 않았다.

### 4-3. 규칙끼리 부딪칠 곳이 늘어난다

업무용 지시가 여러 겹 붙을수록 내 규칙 파일과 충돌할 곳이 늘어난다.

### 4-4. 레이어 1은? → 그대로 둔다

레이어 1에는 **답하기 전에 확인 질문을 하게 하는 지시**가 있어서, 규칙대로 답하기 전에 질문부터 할 수 있다(추측). 하지만 교안은 홈 폴더의 개인 지시처럼 **원본과 복사본 양쪽에 똑같이 남는 지시는 그대로 두고, 충돌하면 메모하라**고 한다(셀 25).

| | 레이어 1 | 업무용 지시 |
|---|---|---|
| 어디서 읽히나 | 어디서든 (원본 · 복사본 똑같이) | 실습 폴더 위치에 따라 |
| 교안의 처리 | 그대로 두고 충돌하면 메모 | 없는 곳으로 옮겨 처음부터 |
| 이 랩의 처리 | 그대로 두고, 충돌이 보이면 결과 기록에 메모 | 실습 폴더를 `…\project` 밖으로 |

---

## 5. 결정: 저장소와 실습 폴더를 나눈다

| 무엇 | 위치 | 받는 레이어 | 이유 |
|---|---|---|---|
| 이 저장소(랩 코드, 문서, 실습 템플릿) | `…\project\…\context-lab` | 레이어 1 + 업무용 지시 | git 프로젝트이니 평소 규칙대로 개발 |
| 실습 폴더(원본 · 복사본) — **Claude를 실행하는 위치** | `…\project_claude\…` | 레이어 1 | 과제 조건을 지키고 읽기 기록을 깨끗하게 |

- `…\project_claude`는 `…\project` 밖이라 업무용 지시가 닿지 않는다. 이름순 정렬에서도 `project` 바로 옆에 와서 찾기 쉽다.
- 실습 폴더는 랩 화면의 「실습 폴더 만들기」가 저장소의 템플릿을 복사해서 만들게 할 계획이다. 그러면 다른 사람도 같은 조건으로 다시 해 볼 수 있다.

옮긴 뒤 실습 폴더에서 `/context all`의 `Memory files`를 보면, 개인 지시(레이어 1)와 이 폴더의 안내판만 있고 업무용 지시는 없다.

![원본 실습 폴더의 Memory files: 개인 지시 두 줄과 CLAUDE.md 347 tokens](../results/captures/01-06-guide-memory-files.png)

*원본 실습 폴더의 `Memory files`. 위 두 줄이 개인 지시(레이어 1), 마지막 `CLAUDE.md: 347 tokens`가 안내판이다. 업무용 지시는 보이지 않는다. 원본과 복사본 전체 캡처는 [6-1절](#6-1-직접-해-보니-memory는-메뉴-context-all이-증거)에 있다.*

---

## 6. 확인하는 방법

교안이 알려 준 방법(셀 24 · 25)을 쓴다.

1. 실습 폴더로 이동해 `pwd`로 현재 위치를 확인하고 `claude --model claude-haiku-5-5 --effort medium`으로 실행한다. 위치가 `…\project_claude\…`인지, 즉 `…\project` 밖인지가 핵심이다.
2. `/memory`로 지시 파일 위치를 보고 **아무것도 고르지 말고** `Esc`로 닫는다.
3. `/context all`의 **`Memory files`**에서 실제로 읽힌 지시 파일을 확인한다.

`/memory`에는 파일이 없어도 `./CLAUDE.md`가 보일 수 있으니, 판단은 `/context all`로 한다(셀 25).

### 6-1. 직접 해 보니: `/memory`는 메뉴, `/context all`이 증거

원본과 복사본(빈 `CLAUDE.md`를 지운 뒤)에서 두 명령을 나란히 찍어 보니 차이가 분명했다.

| 화면 | 원본 (안내판 있음) | 복사본 (안내판 없음) | 판정에 쓸 수 있나 |
|---|---|---|---|
| `/memory` | `Project instructions · Saved in ./CLAUDE.md` | **똑같이** `Project instructions · Saved in ./CLAUDE.md` | ✗ 파일이 있든 없든 같은 줄이 나온다 |
| `/context all` → `Memory files` | 개인 지시 2줄 + **`CLAUDE.md: 347 tokens`** | 개인 지시 2줄만 | ✓ 실제로 읽힌 파일과 토큰 수가 나온다 |

- `/memory`는 "어디에 저장할 수 있는지" 보여 주는 **편집 메뉴**이다. 그래서 파일이 없어도 항목이 보이고, 고르면 빈 파일을 만든다(7절).
- `/context all`은 지금 대화에 **실제로 들어간 것**을 보여 준다. 안내판 유무는 `CLAUDE.md` 줄이 있는지, 토큰이 몇인지로 판정한다.
- 두 폴더 모두 `…\project` 아래 업무용 지시는 보이지 않았다. 실습 폴더를 옮긴 목적(1~5절)도 이 화면으로 확인했다.

아래를 눌러 펼치면 6절의 순서대로 찍은 캡처를 볼 수 있다.

<details>
<summary><b>📸 원본 (안내판 있음) · <code>my-work-practice</code> 캡처 4장</b></summary>

<br>

**① 실행 위치와 실행 명령**

![원본: pwd 결과와 claude 실행 명령](../results/captures/01-03-guide-pwd-launch.png)

*`pwd` 결과가 `…\project_claude\my-work-practice`이다. `…\project` 밖이라 업무용 지시가 닿지 않는다. 실행은 모델과 effort를 적어서 `claude --model claude-haiku-5-5 --effort medium`으로 했다.*

**② `/model`과 `/memory`**

![원본: 시작 화면, /model, /memory 목록](../results/captures/01-04-guide-memory.png)

*시작 화면에 `Haiku 5.5 with medium effort`가 나오고, `/model`도 `Kept model as Haiku 5.5`라고 답한다. 조건이 고정된 것을 확인했다. `/memory` 목록에는 개인 지시 두 줄과 `Project instructions · Saved in ./CLAUDE.md`가 보인다.*

**③ `/context all` 전체**

![원본: /context all의 토큰 사용 그래프와 분류](../results/captures/01-05-guide-context-all.png)

*지금 대화에 들어간 것을 분류별로 보여 준다. `Memory files: 2.3k`가 지시 파일 몫이다.*

**④ `Memory files` 자세히**

![원본: Memory files에 개인 지시 두 줄과 CLAUDE.md 347 tokens](../results/captures/01-06-guide-memory-files.png)

*개인 지시 두 줄 아래에 **`CLAUDE.md: 347 tokens`**가 있다. 이 줄이 안내판이 실제로 읽혔다는 증거다.*

</details>

<details>
<summary><b>📸 복사본 (안내판 없음) · <code>my-work-practice-no-guide</code> 캡처 4장</b></summary>

<br>

**① 실행 위치와 실행 명령**

![복사본: pwd 결과와 claude 실행 명령](../results/captures/01-07-noguide-pwd-launch.png)

*`pwd` 결과가 `…\project_claude\my-work-practice-no-guide`이다. 실행 명령은 원본과 같다.*

**② `/model`과 `/memory`**

![복사본: 시작 화면, /model, /memory 목록](../results/captures/01-08-noguide-memory.png)

*모델과 effort는 원본과 같다. 그런데 `/memory`에도 **`Project instructions · Saved in ./CLAUDE.md`가 똑같이** 보인다. 폴더에 파일이 없는데도 그렇다. 그래서 `/memory`로는 판정할 수 없다.*

**③ 폴더에 `CLAUDE.md`가 없는지**

![복사본 폴더: rules와 samples 두 폴더만 있음](../results/captures/01-09-noguide-folder.png)

*7절에서 생긴 빈 `CLAUDE.md`를 지운 뒤의 폴더다. `rules`와 `samples`만 남아 있다.*

**④ `Memory files` 자세히**

![복사본: Memory files에 개인 지시 두 줄만 있음](../results/captures/01-10-noguide-memory-files.png)

*개인 지시 두 줄뿐이고 **`CLAUDE.md` 줄이 없다.** 원본 ④와 나란히 보면 안내판 유무가 이 한 줄 차이로 드러난다.*

</details>

> ⚠️ `/memory`에서 **프로젝트 메모리를 고르면 안 된다.** 고르는 순간 빈 `CLAUDE.md`가 생긴다. 아래 7절이 그 이야기다.

---

## 7. 덤: 확인하려고 연 `/memory`가 빈 안내판을 만들었다

실습 폴더를 깨끗하게 만들고 나서, 본편을 돌리다가 한 번 더 헷갈렸다.

**무슨 일이 있었나**

1. 원본 `my-work-practice`와 복사본 `my-work-practice-no-guide`를 만들었다. 복사본은 `CLAUDE.md`만 뺀 상태였다.
2. 복사본에서 `claude --model claude-haiku-5-5 --effort medium`을 실행하고, 지시 파일을 확인하려고 `/memory`를 열었다.
3. 목록에서 프로젝트 메모리(`./CLAUDE.md`)를 골랐다.
4. 그다음 폴더를 보니, **안내판이 없어야 할 복사본에 `CLAUDE.md`가 생겨 있었다.**

**확인한 것**

| 확인 | 결과 |
|---|---|
| 복사본 `CLAUDE.md` 크기 | 0바이트 (빈 파일) |
| 파일이 생긴 시각 | 다른 파일(복사한 시각)과 다르고, `/memory`를 실행한 시각과 같음 |
| 그 CLI 세션 기록 | `/memory` 바로 뒤에 `Opened ./CLAUDE.md` |
| 요청 실행 여부 | 그 전까지 요청은 보내지 않음 → 본편 기록은 오염되지 않음 |

**왜 생겼나**

`/memory`는 지시 파일을 **보여 주는** 화면이면서 **편집하는** 화면이기도 한다. 파일이 없는 항목을 고르면 편집할 수 있도록 빈 파일을 새로 만들어 연다. 교안 셀 25가 "`/memory`에는 파일이 없어도 `./CLAUDE.md`가 보일 수 있다"고 한 그 항목을 고른 것이다.

**영향**

- 내용이 비어 있으니 Claude가 받는 지시는 "안내판 없음"과 사실상 같다.
- 하지만 `/memory`나 `/context all` 화면에 `CLAUDE.md`가 보이게 되어, 캡처만 보면 **"복사본에도 안내판이 있다"로 읽힐 수 있다.** 증거로는 쓸 수 없는 상태라 빈 파일을 지우고 다시 확인한다.

**배운 것**

- 확인하는 도구도 폴더를 바꿀 수 있다. 실험 조건을 보는 행동이 실험 조건을 바꿨다.
- 복사본에서는 `/memory` 목록만 보고 `Esc`로 닫는다. 판정은 `/context all`의 `Memory files`로 한다.
- 실습 전후로 폴더의 파일 목록과 크기를 한 번씩 확인한다. 랩의 「실습 폴더 만들기」에도 복사본에 `CLAUDE.md`가 있으면 경고하는 확인을 넣을 예정이다.

---

## 8. 아직 확인하지 못한 것

- [x] `…\project_claude`에서 `/context all`에 업무용 지시가 보이지 않는지 → 원본 · 복사본 모두 확인 (6-1절)
- [x] `--setting-sources project`에서 **레이어 1(홈)도 빠지는지** → 빠진다. `/context all`의 `Memory files`에 안내판 한 줄만 남았다([04 문서 6-2절](04-main-results.md#6-2-고치기-전에-원인부터-가렸다-개인-지시-때문일까)). 그래서 이 옵션을 쓰는 랩 결과와 옵션 없는 CLI 대화형 결과는 조건이 다르니, 둘을 구분해 기록한다.
- [ ] `…\project` 아래 폴더에서 이 옵션을 켜면 상위 폴더의 업무용 지시(레이어 2 · 3)도 빠지는지. 홈이 아닌 상위 폴더의 지시는 project 쪽으로 읽힐 수 있어서, 빠지지 않는다면 실습 폴더를 밖으로 옮긴 이번 결정이 여전히 필요하다(추측)
- [ ] 레이어 1의 확인 질문 지시가 실제로 규칙 준수를 방해하는지
- [ ] 4-2의 읽기 기록 오염이 실제로 일어나는지 (시도 1 폴더에서 무관한 요청으로 확인 가능)

> 캡처를 올리기 전에 프로젝트 전체 경로, 계정, 이메일이 나오지 않는지 확인한다. 체크리스트: [security-checklist.md](security-checklist.md)
