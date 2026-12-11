---
title: "Git - 쌓인 커밋 취소하기 - git revert"
date: 2026-12-11 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, revert, undo, reset, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. revert

- 며칠 전에 한 커밋이 필요 없어졌거나 버그를 만들었다면 `git revert`를 쓴다.

| | `git revert 커밋` |
|:---:|:---:|
| 하는 일 | 그 커밋을 **거꾸로 하는 새 커밋**을 쌓는다 |
| 기록 | 문제 커밋도, 취소 커밋도 남는다 |
| push한 뒤에 | ✅ 안전 |

- `HEAD`는 마지막 커밋이다. 마지막이 아닌 커밋은 `git log --oneline`에 보이는 7자리 해시로 가리킨다.
- `--no-edit`은 자동으로 만들어진 메시지(`Revert "원래 메시지"`)를 그대로 쓰겠다는 뜻이다.
- 커밋을 **지우는 것이 아니라 취소 커밋을 더하므로** 이미 push한 커밋도 안전하게 되돌릴 수 있다.
- ⚠️[주의] 인터넷이나 AI 도우미가 `git reset --hard`를 알려 주기도 한다. 커밋을 **기록에서 지워 버리는** 명령이라 잘못 쓰면 작업이 사라진다. 익숙해지기 전에는 `revert`만 쓴다.

```text
revert 전:  ● ─ ● ─ ● (power 추가)
revert 후:  ● ─ ● ─ ● (power 추가) ─ ● (power 추가를 거꾸로 한 커밋)
```

## 2. 되돌리기 한 장 정리

| 언제 | 명령 | push한 뒤에도? |
|:---:|:---:|:---:|
| 커밋 전, 고친 것 버리기 | `git restore 파일` | (해당 없음) |
| 커밋 전, add 취소 | `git restore --staged 파일` | (해당 없음) |
| 방금 커밋 고치기 | `git commit --amend` | ❌ |
| 쌓인 커밋 취소 (기록 남김) | `git revert 커밋` | ✅ |

- **push한 커밋은 revert.** 헷갈리면 먼저 `git status`와 `git log --oneline`을 본다.

## 3. 💻 [터미널]

**① 마지막 커밋 취소하기** — `math_util.py` 맨 끝에 빈 줄 두 개를 두고 아래 함수를 붙여 저장한다.

```python
def power(a, b):
    return a ** b
```

```bash
git add math_util.py                          # 올리기
git commit -m "Feat: 거듭제곱 power 함수 추가"     # 기록하기
git revert --no-edit HEAD                     # 마지막 커밋을 거꾸로 하는 커밋 쌓기
git log --oneline                             # 이력 보기
```

```text
[main b1299e1] Feat: 거듭제곱 power 함수 추가
 1 file changed, 4 insertions(+)
[main fbf9795] Revert "Feat: 거듭제곱 power 함수 추가"
 Date: Thu Jan 1 09:39:00 2026 +0900
 1 file changed, 4 deletions(-)
fbf9795 (HEAD -> main) Revert "Feat: 거듭제곱 power 함수 추가"
b1299e1 Feat: 거듭제곱 power 함수 추가
75b4811 Feat: 두 수를 나누는 div 함수 추가
d96129e Feat: 두 수를 곱하는 times 함수 추가
48b412f Feat: plus 와 minus 함수 추가
```

- `power` 커밋 위에 `Revert "Feat: 거듭제곱 power 함수 추가"` 커밋이 하나 더 쌓였다. 둘 다 기록에 남고, 파일에서는 `power`가 빠진다.

**② 마지막이 아닌 커밋 취소하기** — `negate` 함수와 README를 차례로 커밋한 뒤, `negate` 커밋만 취소한다.

```python
def negate(a):
    return -a
```

```bash
git add math_util.py                                 # negate 올리기
git commit -m "Feat: 부호를 바꾸는 negate 함수 추가"      # negate 기록하기
git add README.md                                    # (README.md를 만든 뒤) README 올리기
git commit -m "Docs: README 추가"                      # README 기록하기
git log --oneline -3                                 # 최근 3개 보기 (negate 해시를 복사해 둠)
```

```text
[main aa9098b] Feat: 부호를 바꾸는 negate 함수 추가
 1 file changed, 4 insertions(+)
[main ef57d49] Docs: README 추가
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
ef57d49 (HEAD -> main) Docs: README 추가
aa9098b Feat: 부호를 바꾸는 negate 함수 추가
fbf9795 Revert "Feat: 거듭제곱 power 함수 추가"
```

```bash
git revert --no-edit aa9098b   # negate 커밋만 취소 (해시는 내 화면의 것)
git log --oneline -3           # 이력 보기
ls                             # 파일 목록 보기
```

```text
[main 09bdf1d] Revert "Feat: 부호를 바꾸는 negate 함수 추가"
 Date: Thu Jan 1 09:48:00 2026 +0900
 1 file changed, 4 deletions(-)
09bdf1d (HEAD -> main) Revert "Feat: 부호를 바꾸는 negate 함수 추가"
ef57d49 Docs: README 추가
aa9098b Feat: 부호를 바꾸는 negate 함수 추가
README.md
math_util.py
test_math_util.py
```

```text
undo_calc/
├── README.md           ← 그대로 남음 (README 커밋은 취소하지 않았음)
├── math_util.py        ← negate 가 빠짐
└── test_math_util.py
```

- 해시 자리에는 **내 화면의** `negate` 커밋 해시를 넣는다. Revert 커밋이 쌓이고 `README.md`는 그대로 있으면 성공이다.
- 이렇게 마지막이 아닌 커밋도 그 커밋이 한 일만 골라 취소할 수 있다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
