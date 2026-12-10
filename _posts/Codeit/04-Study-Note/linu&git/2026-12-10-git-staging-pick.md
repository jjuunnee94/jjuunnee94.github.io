---
title: "Git - 골라 담기 - 파일 두 개를 커밋 두 개로"
date: 2026-12-10 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, staging, add, commit, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 한 커밋에 몰지 않아도 된다

- 파일을 여러 개 고쳤어도 한 커밋에 몰아 넣을 필요가 없다. 스테이징 영역에는 **이번 커밋에 담을 것만** 올린다.
- 변경 종류별로 커밋을 나누면 나중에 `git log`를 읽기 쉽고, 특정 변경만 되돌리기도 쉽다.
- 담기 전에 `git diff`로 무엇이 바뀌었는지, 담은 뒤에 `git diff --staged`로 담긴 것이 맞는지 확인한다.

| 단계 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 1 | `git status`, `git diff` | 무엇이 어떻게 바뀌었는지 본다 |
| 2 | `git add 파일A` | A만 스테이징에 올린다 |
| 3 | `git diff --staged` | 올린 것이 의도한 변경인지 본다 |
| 4 | `git commit -m "..."` | A만 기록한다 |
| 5 | `git add 파일B` → `git commit -m "..."` | B를 따로 기록한다 |

## 2. 커밋 안의 파일 보기

| 명령 | 보여 주는 것 |
|:---:|:---:|
| `git show --stat --oneline 커밋` | 그 커밋에 어떤 파일이 얼마나 바뀌었는지 한 줄 요약 |
| `HEAD` | 지금 가장 최근 커밋 |
| `HEAD~1` | 최근 커밋의 바로 앞 커밋 |

## 3. 💻 [터미널]

**① 시작 상태** — `math_util.py`에는 `plus`, `minus`가 있다. 맨 끝에 `times`를 붙이고, 새 파일 `README.md`도 만든다.

```python
def times(a, b):
    return a * b
```

```markdown
# 계산기

두 수를 계산하는 간단한 계산기입니다.
```

```text
math_util/
├── .git/
├── math_util.py      ← 수정됨 (times 추가)
└── README.md         ← 새 파일
```

**② 상태 확인**

```bash
git status   # 수정된 파일과 새 파일 보기
git diff     # 수정된 파일의 변경 보기 (새 파일은 diff에 나오지 않음)
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   math_util.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

no changes added to commit (use "git add" and/or "git commit -a")
diff --git a/math_util.py b/math_util.py
index 1e7cb35..23b9832 100644
--- a/math_util.py
+++ b/math_util.py
@@ -4,3 +4,7 @@ def plus(a, b):
 
 def minus(a, b):
     return a - b
+
+
+def times(a, b):
+    return a * b
```

**③ `math_util.py`만 골라 커밋하기**

```bash
git add math_util.py                              # 코드 파일만 올리기 (README.md는 그대로 둠)
git diff --staged                                 # 올린 것이 times 추가뿐인지 확인
git commit -m "Feat: 두 수를 곱하는 times 함수 추가"   # 기록하기
```

```text
[main a599846] Feat: 두 수를 곱하는 times 함수 추가
 1 file changed, 4 insertions(+)
```

**④ `README.md`를 따로 커밋하고 확인하기**

```bash
git add README.md                                 # 문서 파일 올리기
git commit -m "Docs: README 에 프로젝트 소개 추가"   # 기록하기
git log --oneline                                 # 기록 보기
git show --stat --oneline HEAD~1                  # 바로 앞 커밋에 든 파일 보기
```

```text
[main 0845cae] Docs: README 에 프로젝트 소개 추가
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
0845cae Docs: README 에 프로젝트 소개 추가
a599846 Feat: 두 수를 곱하는 times 함수 추가
cb5194f Feat: 두 수를 빼는 minus 함수 추가
01ae5ea Feat: 두 수를 더하는 plus 함수 추가
a599846 Feat: 두 수를 곱하는 times 함수 추가
 math_util.py | 4 ++++
 1 file changed, 4 insertions(+)
```

- `HEAD~1`인 times 커밋에는 `math_util.py` 한 파일만 들어 있다. 파일 두 개를 고쳤지만 커밋은 두 개로 나뉘었다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
