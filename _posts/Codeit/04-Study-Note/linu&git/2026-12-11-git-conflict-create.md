---
title: "Git - 충돌 만들기 - 같은 곳을 다르게 고치면 CONFLICT"
date: 2026-12-11 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, conflict, merge, branch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 충돌이란

- 두 브랜치가 **같은 곳을 다르게** 고친 뒤 합치면, Git은 무엇을 남길지 정하지 못하고 사람에게 묻는다. 이것이 **충돌**(conflict)이다.
- 충돌은 오류가 아니라 **판단을 사람에게 넘기는 단계**이다.
- 서로 다른 곳을 고쳤다면 Git이 알아서 합친다. 같은 줄을 서로 다르게 고쳤을 때만 충돌한다.

| 브랜치 | `div` 함수 |
|:---:|:---:|
| `feature/divide` | 그냥 나눈다 |
| `feature/safe-divide` | 0으로 나누면 `None`을 돌려준다 |

- 두 갈래가 `main`의 **같은 자리**(맨 끝)에 서로 다른 `div`를 쓰므로 충돌이 난다.

```text
main ● ───────────────────────────── ◆ ?  (두 번째 합치기에서 충돌)
      ├─ feature/divide:      ● div (그냥 나눔)     ← 먼저 합침, 깔끔
      └─ feature/safe-divide: ● div (0이면 None)    ← 나중에 합침, 충돌
```

## 2. 충돌이 났을 때 상태

| 확인할 곳 | 보이는 것 |
|:---:|:---:|
| 머지 명령의 출력 | `CONFLICT (content)`, `Automatic merge failed` |
| `git status` | `You have unmerged paths`, `both modified: 파일` |
| 파일 안 | `<<<<<<<`, `=======`, `>>>>>>>` 표시 |

- 충돌이 나도 파일이 망가진 것이 아니다. 합치던 작업이 **멈춘 채로 대기**하는 상태이다. 풀거나 그만둘 수 있다.

## 3. 💻 [터미널]

**① 첫 번째 갈래: `feature/divide`**

```bash
git switch -c feature/divide   # 새 브랜치를 만들고 옮기기
```

- 편집기에서 `math_util.py` 맨 끝에 빈 줄 두 개를 두고 아래 코드를 붙여 저장한다.

```python
def div(a, b):
    return a / b
```

```bash
git add math_util.py                                  # 올리기
git commit -m "Feat: 두 수를 나누는 div 함수 추가"        # 기록하기
```

```text
Switched to a new branch 'feature/divide'
[feature/divide 2ceb854] Feat: 두 수를 나누는 div 함수 추가
 1 file changed, 4 insertions(+)
```

**② 두 번째 갈래: `main`으로 돌아가 `feature/safe-divide`**

```bash
git switch main                    # main으로 돌아오기 (div가 아직 없음)
git switch -c feature/safe-divide  # 새 브랜치를 만들고 옮기기
```

- 같은 자리(맨 끝)에 아래 코드를 붙여 저장한다.

```python
def div(a, b):
    if b == 0:
        return None
    return a / b
```

```bash
git add math_util.py                                       # 올리기
git commit -m "Feat: 0으로 나눌 때를 처리하는 div 함수 추가"      # 기록하기
```

```text
Switched to branch 'main'
Switched to a new branch 'feature/safe-divide'
[feature/safe-divide 7f70051] Feat: 0으로 나눌 때를 처리하는 div 함수 추가
 1 file changed, 6 insertions(+)
```

**③ 차례로 합치기**

```bash
git switch main                    # 받아들일 쪽으로 가기
git merge feature/divide           # 첫 번째는 깔끔하게 합쳐짐
git merge feature/safe-divide      # 두 번째에서 충돌
```

```text
Switched to branch 'main'
Updating c1a9761..2ceb854
Fast-forward
 math_util.py | 4 ++++
 1 file changed, 4 insertions(+)
Auto-merging math_util.py
CONFLICT (content): Merge conflict in math_util.py
Automatic merge failed; fix conflicts and then commit the result.
```

**④ 충돌 상태 확인하기**

```bash
git status          # 충돌 상태 보기
cat math_util.py    # 파일 안의 표시 보기
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   math_util.py

no changes added to commit (use "git add" and/or "git commit -a")
def plus(a, b):
    return a + b


def minus(a, b):
    return a - b


def div(a, b):
<<<<<<< HEAD
=======
    if b == 0:
        return None
>>>>>>> feature/safe-divide
    return a / b
```

- `both modified: math_util.py`와 `<<<<<<<`, `=======`, `>>>>>>>` 표시가 보이면 제대로 충돌이 난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
