---
title: "Git - 커밋 전 되돌리기 - git restore, git restore --staged"
date: 2026-12-11 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, restore, undo, staging, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 되돌리기는 상황마다 명령이 다르다

| 언제 | 명령 |
|:---:|:---:|
| 아직 커밋 전 | `git restore` |
| 방금 한 커밋 | `git commit --amend` |
| 이미 쌓인 커밋 | `git revert` |

- 이 글은 **커밋하기 전**의 변경을 되돌리는 방법이다.

| 상황 | 명령 | 결과 |
|:---:|:---:|:---:|
| 고쳤는데 무르고 싶다 | `git restore 파일` | 마지막 커밋 때 모습으로 돌아간다 |
| `git add`까지 했다 | `git restore --staged 파일` | 스테이징에서만 내린다. 고친 내용은 남는다 |

```text
작업 디렉토리 ◀── git restore 파일 ──────────── (마지막 커밋의 모습으로)
스테이징 영역 ──── git restore --staged 파일 ──▶ 작업 디렉토리로 내림 (내용은 그대로)
```

- ⚠️[주의] `git restore 파일`로 버린 변경은 **되찾을 수 없다.** 커밋한 적이 없어서 Git에 기록이 없기 때문이다.
- 헷갈리면 `git status`를 본다. 지금 상황에 맞는 되돌리기 명령을 괄호 안에 알려 준다.

## 2. 💻 [터미널]

**① 시작 상태** — `undo_calc`에 `plus`, `minus`가 커밋돼 있다.

```bash
cd $HOME/dc_git_lab   # 연습 폴더로 이동
mkdir undo_calc       # 새 프로젝트 폴더 만들기
cd undo_calc          # 그 안으로 들어가기
git init              # 저장소로 만들기
```

- 편집기에서 `math_util.py`를 만들고 아래 내용을 저장한 뒤 커밋한다.

```python
def plus(a, b):
    return a + b


def minus(a, b):
    return a - b
```

```bash
git add math_util.py                          # 올리기
git commit -m "Feat: plus 와 minus 함수 추가"     # 기록하기
```

```text
[main (root-commit) 48b412f] Feat: plus 와 minus 함수 추가
 1 file changed, 6 insertions(+)
 create mode 100644 math_util.py
```

**② 고친 것 버리기: `git restore 파일`** — `plus`의 `return a + b`를 `return a * b`로 일부러 틀리게 고치고 저장한다.

```bash
git diff                      # 바뀐 줄 보기
git restore math_util.py      # 마지막 커밋 모습으로 되돌리기
git status                    # 깨끗한지 확인
```

```text
diff --git a/math_util.py b/math_util.py
index 1e7cb35..20c31dd 100644
--- a/math_util.py
+++ b/math_util.py
@@ -1,5 +1,5 @@
 def plus(a, b):
-    return a + b
+    return a * b
 
 
 def minus(a, b):
On branch main
nothing to commit, working tree clean
```

- `git diff`에 바뀐 줄이 보였다가, `restore` 뒤에는 `working tree clean`이다. 편집기의 내용도 `a + b`로 돌아온다.

**③ 스테이징에서 내리기: `git restore --staged 파일`** — 같은 실수를 다시 하고, 이번에는 `git add`까지 한다.

```bash
git add math_util.py                  # 틀린 수정을 올림
git status                            # 안내 문구 확인
git restore --staged math_util.py     # 스테이징에서만 내리기
git status                            # 아직 고친 상태인지 확인
git restore math_util.py              # 고친 내용도 버리기
git status                            # 깨끗한지 확인
```

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   math_util.py

On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   math_util.py

no changes added to commit (use "git add" and/or "git commit -a")
On branch main
nothing to commit, working tree clean
```

- `Changes to be committed` 아래 괄호에 `git restore --staged`를 쓰라는 안내가 보인다.
- `--staged` 뒤에는 `Changes not staged`(아직 고친 상태), 두 번째 `restore` 뒤에는 `working tree clean`이면 성공이다.
- 두 단계가 필요한 이유는 `--staged`가 **올린 것만 내리고** 파일 내용은 건드리지 않기 때문이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
