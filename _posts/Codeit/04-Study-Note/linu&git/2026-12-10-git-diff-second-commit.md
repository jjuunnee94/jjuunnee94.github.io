---
title: "Git - 수정한 파일 커밋하기 - modified, git diff, git log --oneline"
date: 2026-12-10 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, diff, commit, log, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 이미 아는 파일을 고치면

- 이미 커밋한 파일을 고치면 `git status`에 **modified**로 나온다. 새 파일(Untracked)이 아니라, Git이 아는 파일이 바뀌었다는 뜻이다.
- 커밋 흐름은 같다. 상태 보기 → 올리기 → 커밋 → 기록 보기이다.

| 명령 | 보여 주는 것 |
|:---:|:---:|
| `git diff` | 고쳤지만 아직 올리지 않은 변경 |
| `git diff --staged` | 올려서 다음 커밋에 들어갈 변경 |
| `git log --oneline` | 커밋을 한 줄씩 짧게 |

## 2. `git diff` 읽는 법

| 표시 | 뜻 |
|:---:|:---:|
| `-`로 시작하는 줄 | 바뀌기 전에 있던 줄 |
| `+`로 시작하는 줄 | 새로 들어간 줄 |
| 아무 표시 없는 줄 | 바뀌지 않은 줄 (어디인지 알려 주는 앞뒤 줄) |
| `@@ -1,2 +1,6 @@` | 바뀌기 전 1번째 줄부터 2줄 → 바뀐 뒤 1번째 줄부터 6줄 |

- 이 예시에서는 지운 줄이 없고 `+` 줄만 있다. 새 함수를 끝에 붙였기 때문이다.
- 올리기 전에는 `git diff`, 올린 뒤에는 `git diff --staged`로 본다. 올린 뒤에 `git diff`를 하면 아무것도 나오지 않는다.

## 3. 💻 [터미널]

**① 파일 고치기** — `math_util.py` 맨 끝에 빈 줄 두 개를 두고 아래 함수를 붙여 저장한다.

```python
def minus(a, b):
    return a - b
```

**② 상태와 변경 보기**

```bash
git status   # modified로 보이는지 확인
git diff     # 무엇이 바뀌었는지 보기
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   math_util.py

no changes added to commit (use "git add" and/or "git commit -a")
diff --git a/math_util.py b/math_util.py
index a037c85..1e7cb35 100644
--- a/math_util.py
+++ b/math_util.py
@@ -1,2 +1,6 @@
 def plus(a, b):
     return a + b
+
+
+def minus(a, b):
+    return a - b
```

**③ 올리고 커밋하기**

```bash
git add math_util.py                            # 스테이징에 올리기
git diff --staged                               # 올린 변경이 맞는지 확인 (위 diff와 같은 내용)
git commit -m "Feat: 두 수를 빼는 minus 함수 추가"   # 기록하기
git log --oneline                               # 기록을 한 줄씩 보기
git status                                      # 깨끗한지 확인
```

```text
[main cb5194f] Feat: 두 수를 빼는 minus 함수 추가
 1 file changed, 4 insertions(+)
cb5194f Feat: 두 수를 빼는 minus 함수 추가
01ae5ea Feat: 두 수를 더하는 plus 함수 추가
On branch main
nothing to commit, working tree clean
```

- 커밋이 한 줄에 하나씩 두 줄 보이고, `nothing to commit, working tree clean`이면 성공이다. 해시(`index` 줄의 숫자 포함)는 사람마다 다르다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
