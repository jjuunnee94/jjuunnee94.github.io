---
title: "Git - 충돌 해결하기 - 표시 읽기, 고치기, git merge --abort"
date: 2026-12-11 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, conflict, merge, resolve, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 표시 읽는 법

| 표시 | 뜻 |
|:---:|:---:|
| `<<<<<<< HEAD`부터 `=======`까지 | 지금 있는 쪽(`main`)의 내용 |
| `=======`부터 `>>>>>>> feature/safe-divide`까지 | 합쳐 오는 쪽의 내용 |

- Git은 두 쪽에서 **같은 줄은 표시 밖으로 빼고, 다른 줄만** 표시 안에 넣는다. 그래서 `def div(a, b):`와 `return a / b`는 표시 바깥에 있다.
- `HEAD` 쪽이 비어 있는 것은 `main`에는 없는 줄(0을 거르는 두 줄)이 합쳐 오는 쪽에만 있다는 뜻이다.

## 2. 푸는 순서

| 단계 | 할 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 남길 코드를 정하고 **표시 줄 세 개를 모두 지운다** | 편집기 |
| 2 | 고친 파일을 올린다 | `git add 파일` |
| 3 | 머지를 마무리한다 | `git commit` |

- 어느 쪽을 남길지는 **사람이 정한다.** 한쪽만 남겨도 되고, 두 쪽을 섞어도 된다.
- VS Code는 충돌 화면 위쪽의 **Accept Incoming Change** 같은 버튼으로도 같은 결과를 만든다.
- 저장한 뒤 파일에 `<<<<<<<`가 남지 않았는지 반드시 확인한다. 남은 채로 커밋하면 표시가 코드에 섞여 들어간다.
- 무엇을 해야 할지 모르겠으면 `git status`를 본다. 다음 할 일이 적혀 있다.

| 상황 | 명령 |
|:---:|:---:|
| 풀기 어렵거나 그만두고 싶다 | `git merge --abort` (충돌 난 머지를 그만두고 머지 전으로 돌아간다) |

## 3. 💻 [터미널]

**① 0을 거르는 쪽을 남기기** — 편집기에서 `math_util.py`를 아래처럼 만들고 저장한다.

```python
def plus(a, b):
    return a + b


def minus(a, b):
    return a - b


def div(a, b):
    if b == 0:
        return None
    return a / b
```

**② 올리고 커밋하기**

```bash
git add math_util.py                                    # 고친 파일 올리기 (해결했다는 표시)
git commit -m "Fix: 0으로 나눌 때를 처리한 div 함수로 정리"     # 머지 마무리
git log --oneline --graph                               # 갈래 모양까지 보기
```

```text
[main a2067e0] Fix: 0으로 나눌 때를 처리한 div 함수로 정리
*   a2067e0 (HEAD -> main) Fix: 0으로 나눌 때를 처리한 div 함수로 정리
|\  
| * 7f70051 (feature/safe-divide) Feat: 0으로 나눌 때를 처리하는 div 함수 추가
* | 2ceb854 (feature/divide) Feat: 두 수를 나누는 div 함수 추가
|/  
*   c1a9761 Merge branch 'feature/readme'
|\  
| * 1b34ed7 Docs: README 추가
* | 22ae12f Feat: 두 수를 빼는 minus 함수 추가
|/  
* cbe48b1 Feat: 두 수를 더하는 plus 함수 추가
```

- `--graph` 그림에서 두 갈래가 갈라졌다가 다시 만나는 모양이 보이면 성공이다. 갈라지는 지점(`|\`)과 만나는 지점(`|/`)이 각각 보인다.

**③ 합친 브랜치 정리하기**

```bash
git branch -d feature/divide feature/safe-divide   # 다 합친 두 브랜치를 한 번에 지우기
git branch                                         # 남은 브랜치 보기
```

```text
Deleted branch feature/divide (was 2ceb854).
Deleted branch feature/safe-divide (was 7f70051).
* main
```

```text
math_util/
├── .git/
├── math_util.py    ← plus, minus, div(0이면 None)
└── README.md
```

**④ 충돌 나는 중에 그만두기**

```bash
git merge --abort   # 충돌 난 머지를 취소하고 머지 전 상태로 돌아가기
git status          # 깨끗한지 확인
```

- 충돌 중에만 쓸 수 있다. 취소하면 파일 안의 표시가 사라지고 머지를 시작하기 전 모습으로 돌아간다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
