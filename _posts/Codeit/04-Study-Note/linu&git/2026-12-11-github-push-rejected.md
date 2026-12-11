---
title: "GitHub - push가 거부될 때 - rejected와 원격에서 난 충돌 풀기"
date: 2026-12-11 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, push, rejected, conflict, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 왜 거부되는가

- GitHub에 내가 아직 받지 않은 커밋이 있는데 `git push`하면, Git은 남의(또는 내 다른 컴퓨터의) 작업을 덮어쓰지 않으려고 **거부**한다.
- 해결 순서는 늘 같다.

| 단계 | 할 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 받아온다 | `git pull` |
| 2 | 같은 줄을 서로 고쳤다면 충돌이 난다 → 로컬 충돌과 **똑같이** 푼다 | 파일 수정, `git add`, `git commit` |
| 3 | 다시 올린다 | `git push` |

```text
GitHub:  ● ─ ● ─ ◆ (웹에서 div 수정)
내 PC:   ● ─ ● ─ ◇ (로컬에서 div 수정)   → push 거부
                      └ git pull → 충돌 → 풀고 커밋 → push 성공
```

- 거부 메시지의 `hint:` 줄이 다음 할 일(`git pull`)을 알려 준다.

## 2. 💻 [터미널]

**① 원격에서 먼저 고치기** — 🌐 GitHub에서 `math_util.py`를 열고 연필 아이콘을 눌러 `div`의 `return` 줄을 아래처럼 고치고 **Commit changes**한다. **터미널에서 pull은 하지 않는다.**

```python
    return round(a / b, 2)
```

**② 로컬에서 같은 줄을 다르게 고치고 올려 보기** — 편집기에서 `return a / b`를 아래처럼 바꿔 저장한다.

```python
    return a / b if b != 0 else None
```

```bash
git add math_util.py                              # 올리기
git commit -m "Fix: 0으로 나누면 None 을 돌려주기"      # 기록하기
git push                                          # 올리기 시도
```

```text
[main 14bb8f3] Fix: 0으로 나누면 None 을 돌려주기
 1 file changed, 1 insertion(+), 1 deletion(-)
To https://github.com/my-id/remote_calc.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/my-id/remote_calc.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

- `! [rejected]`와 `Updates were rejected because the remote contains work that you do not have locally`가 나오면 제대로 거부된 것이다.

**③ 받아오면 충돌**

```bash
git pull           # 받아오면서 합치기
cat math_util.py   # 충돌 표시 보기
```

```text
From https://github.com/my-id/remote_calc
   3230be3..491fba7  main       -> origin/main
Auto-merging math_util.py
CONFLICT (content): Merge conflict in math_util.py
Automatic merge failed; fix conflicts and then commit the result.
def plus(a, b):
    return a + b


def div(a, b):
<<<<<<< HEAD
    return a / b if b != 0 else None
=======
    return round(a / b, 2)
>>>>>>> 491fba7c590f2dd9147317c9cc8be5ee1e7901dc


def minus(a, b):
    return a - b


def times(a, b):
    return a * b
```

- 위쪽(`HEAD`)이 내 것, 아래쪽이 GitHub에서 받아온 것이다. 이번에는 두 쪽을 **섞어서** 반올림도 하고 0도 거르는 한 줄로 정리한다.

**④ 풀고 올리기** — 표시 줄 세 개를 지우고 `div`를 아래처럼 만든다.

```python
def div(a, b):
    return round(a / b, 2) if b != 0 else None
```

```bash
git add math_util.py                                   # 해결했다는 표시
git commit -m "Fix: 반올림과 0 나누기 처리를 함께 적용"      # 머지 마무리
git push                                               # 다시 올리기
git log --oneline --graph -4                           # 갈래 모양 보기
```

```text
[main 8137e2f] Fix: 반올림과 0 나누기 처리를 함께 적용
To https://github.com/my-id/remote_calc.git
   491fba7..8137e2f  main -> main
*   8137e2f (HEAD -> main, origin/main) Fix: 반올림과 0 나누기 처리를 함께 적용
|\  
| * 491fba7 Update math_util.py
* | 14bb8f3 Fix: 0으로 나누면 None 을 돌려주기
|/  
* 3230be3 Feat: 두 수를 곱하는 times 함수 추가
```

- 이번에는 push가 된다. 그래프에서 내 커밋(`14bb8f3`)과 GitHub의 커밋(`491fba7`)이 만나는 모양이 보이면 성공이다.
- 거부가 나와도 당황하지 않고 **`pull` → (충돌 풀기) → `push`** 순서로 하면 된다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
