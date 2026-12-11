---
title: "Git - 방금 한 커밋 고치기 - git commit --amend"
date: 2026-12-11 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, amend, commit, undo, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 마지막 커밋을 고쳐 끼운다

- 커밋하자마자 **메시지 오타**를 발견했거나, **파일 하나를 빠뜨렸을** 때 쓴다.
- `--amend`는 새 커밋을 하나 더 쌓는 것이 아니라 **마지막 커밋을 고쳐 끼운다.** 그래서 커밋 개수는 그대로이고 **해시가 바뀐다.**

| 상황 | 명령 |
|:---:|:---:|
| 메시지를 고치고 싶다 | `git commit --amend -m "새 메시지"` |
| 파일을 빠뜨렸다 | `git add 빠뜨린파일` 다음 `git commit --amend --no-edit` |

- `--no-edit`은 메시지를 그대로 두고 커밋에 파일만 더한다는 뜻이다.
- ⚠️[주의] **아직 push하지 않은 커밋에만** 쓴다. 이미 올린 커밋의 해시를 바꾸면 GitHub의 기록과 어긋난다. 올린 커밋은 `git revert`로 취소한다.

```text
amend 전:   ● ─ ● 9014740 (메시지 오타)
amend 후:   ● ─ ● a1b1697 (메시지 수정, 해시 바뀜)   ← 같은 자리의 커밋이 교체됨
```

## 2. 💻 [터미널]

**① 시작 상태** — `plus`, `minus`가 커밋된 저장소에서 `times` 함수를 추가한다. 맨 끝에 빈 줄 두 개를 두고 붙여 저장한다.

```python
def times(a, b):
    return a * b
```

**② 메시지 오타 고치기** — 함수 이름은 `times`인데 메시지에 틀린 이름(`mutliply`)을 적은 상황이다.

```bash
git add math_util.py                                       # 올리기
git commit -m "Feat: 두 수를 곱하는 mutliply 함수 추가"          # 메시지에 오타가 든 채로 기록
git log --oneline                                          # 이력 보기
```

```text
[main 9014740] Feat: 두 수를 곱하는 mutliply 함수 추가
 1 file changed, 4 insertions(+)
9014740 (HEAD -> main) Feat: 두 수를 곱하는 mutliply 함수 추가
48b412f Feat: plus 와 minus 함수 추가
```

```bash
git commit --amend -m "Feat: 두 수를 곱하는 times 함수 추가"   # 마지막 커밋의 메시지 고치기
git log --oneline                                          # 이력 다시 보기
```

```text
[main a1b1697] Feat: 두 수를 곱하는 times 함수 추가
 Date: Thu Jan 1 09:23:00 2026 +0900
 1 file changed, 4 insertions(+)
a1b1697 (HEAD -> main) Feat: 두 수를 곱하는 times 함수 추가
48b412f Feat: plus 와 minus 함수 추가
```

- 커밋은 여전히 두 개이고, 맨 위 커밋의 메시지가 고쳐졌다. **해시도 `9014740`에서 `a1b1697`로 바뀌었다.**

**③ 빠뜨린 파일을 같은 커밋에 넣기** — 테스트 파일을 같은 커밋에 넣는 것을 깜빡했다고 하자. `test_math_util.py`를 새로 만들어 저장한다.

```python
from math_util import times

print("통과" if times(3, 4) == 12 else "실패", "times")
```

```bash
git add test_math_util.py              # 빠뜨린 파일 올리기
git commit --amend --no-edit           # 메시지는 그대로, 마지막 커밋에 파일만 더하기
git show --stat --oneline HEAD         # 마지막 커밋에 든 파일 보기
```

```text
[main d96129e] Feat: 두 수를 곱하는 times 함수 추가
 Date: Thu Jan 1 09:23:00 2026 +0900
 2 files changed, 7 insertions(+)
 create mode 100644 test_math_util.py
d96129e (HEAD -> main) Feat: 두 수를 곱하는 times 함수 추가
 math_util.py      | 4 ++++
 test_math_util.py | 3 +++
 2 files changed, 7 insertions(+)
```

```text
undo_calc/
├── .git/
├── math_util.py        ← 같은 커밋 d96129e 에 포함
└── test_math_util.py   ← amend로 같은 커밋에 포함
```

- 메시지는 그대로이고, 한 커밋에 `math_util.py`와 `test_math_util.py` 두 파일이 들어 있으면 성공이다. 커밋 해시는 또 바뀌었다(`a1b1697` → `d96129e`).

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
