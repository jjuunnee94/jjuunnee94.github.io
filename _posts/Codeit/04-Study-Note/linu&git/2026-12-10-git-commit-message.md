---
title: "Git - 좋은 커밋 메시지 - Feat, Fix, Docs, Refactor, Test"
date: 2026-12-10 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, commit-message, convention, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 이력을 읽을 때 보는 것은 메시지

- `git log`로 이력을 되짚을 때 읽는 것은 코드가 아니라 **메시지**이다. 아래 같은 메시지는 나중에 아무 도움이 안 된다.

```text
수정
ㅇㅇ
버그 고침
최종
```

- 좋은 메시지는 **무엇을, 왜** 바꿨는지 보인다. 맨 앞에 변경의 종류를 한 단어로 붙이면 `git log --oneline`만 훑어도 성격이 구분된다.

| 타입 | 쓰임 | 예시 |
|:---:|:---:|:---:|
| `Feat` | 새 기능 | `Feat: 두 수를 곱하는 times 함수 추가` |
| `Fix` | 버그 수정 | `Fix: 음수를 넣으면 부호가 뒤집히던 문제 수정` |
| `Docs` | 문서 | `Docs: README 에 사용법 예시 추가` |
| `Refactor` | 동작은 그대로, 구조만 정리 | `Refactor: 중복된 입력 검사를 함수로 분리` |
| `Test` | 테스트 추가나 수정 | `Test: div 의 0 나누기 테스트 추가` |

## 2. 습관 세 가지

- 제목은 **한 줄 요약**으로 쓴다.
- **"왜"를 담는다.** 무엇이 바뀌었는지는 코드에 남지만, 왜 바꿨는지는 메시지에만 남는다.
- **한 커밋에 한 가지 변경만** 담는다. 타입을 하나로 고르기 어렵다면 변경이 두 개 섞였다는 신호이다.

## 3. 💻 [터미널]

**① 버그를 고치고 `Fix`로 커밋하기** — `div`에 0 검사를 넣는다. 아래처럼 고쳐 저장한다.

```python
def div(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다")
    return a / b
```

```bash
git diff   # 무엇이 바뀌었는지 확인
```

```text
diff --git a/math_util.py b/math_util.py
index 8dfcd9c..84c749c 100644
--- a/math_util.py
+++ b/math_util.py
@@ -11,4 +11,6 @@ def times(a, b):
 
 
 def div(a, b):
+    if b == 0:
+        raise ValueError("0으로 나눌 수 없습니다")
     return a / b
```

- `+` 줄 두 개가 추가되었고, `-` 줄(바뀌기 전 줄)은 없다.

```bash
git add math_util.py                                              # 올리기
git commit -m "Fix: 0으로 나누면 알아보기 쉬운 오류를 내도록 검사 추가"   # 기록하기
git log --oneline                                                 # 타입이 붙은 이력 보기
```

```text
[main ce4ee6d] Fix: 0으로 나누면 알아보기 쉬운 오류를 내도록 검사 추가
 1 file changed, 2 insertions(+)
ce4ee6d Fix: 0으로 나누면 알아보기 쉬운 오류를 내도록 검사 추가
55a8ac6 Docs: README 에 사용법 추가
6d66b3e Feat: 두 수를 나누는 div 함수 추가
0845cae Docs: README 에 프로젝트 소개 추가
a599846 Feat: 두 수를 곱하는 times 함수 추가
cb5194f Feat: 두 수를 빼는 minus 함수 추가
01ae5ea Feat: 두 수를 더하는 plus 함수 추가
```

**② 테스트 파일을 `Test`로 커밋하기** — `test_math_util.py`를 새로 만들고 실행해 본다.

```python
from math_util import div

def test_divide_by_zero():
    try:
        div(1, 0)
    except ValueError:
        print("통과: 0으로 나누면 ValueError")
    else:
        print("실패: 오류가 나지 않았습니다")

test_divide_by_zero()
```

```bash
python test_math_util.py   # 테스트 실행 (macOS에서 python이 없으면 python3)
git status                 # 새로 생긴 것 확인
```

```text
통과: 0으로 나누면 ValueError
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	__pycache__/
	test_math_util.py

nothing added to commit but untracked files present (use "git add" to track)
```

- 파이썬을 실행하면 `__pycache__` 폴더가 생긴다. 실행 중에 자동으로 만들어지는 폴더라서 **커밋하지 않는다.** `git add`에 파일 이름만 쓴다.

```bash
git add test_math_util.py                          # 테스트 파일만 올리기
git commit -m "Test: div 의 0 나누기 테스트 추가"      # Test 타입으로 기록하기
git log --oneline -3                               # 최근 3개만 보기
git status                                         # 남은 것 확인
```

```text
[main 4854789] Test: div 의 0 나누기 테스트 추가
 1 file changed, 11 insertions(+)
 create mode 100644 test_math_util.py
4854789 Test: div 의 0 나누기 테스트 추가
ce4ee6d Fix: 0으로 나누면 알아보기 쉬운 오류를 내도록 검사 추가
55a8ac6 Docs: README 에 사용법 추가
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	__pycache__/

nothing added to commit but untracked files present (use "git add" to track)
```

```text
math_util/
├── .git/
├── __pycache__/         ← 커밋하지 않음
├── math_util.py
├── README.md
└── test_math_util.py    ← Test 커밋에 들어감
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
