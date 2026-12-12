---
title: "Git - 작업 흐름 한 장 정리 - 내 저장소, 브랜치, 팀 저장소, 되돌리기"
date: 2026-12-12 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, workflow, cheatsheet, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 내 저장소의 하루 흐름

| 순서 | 할 일 | 명령 | 확인할 것 |
|:---:|:---:|:---:|:---:|
| 1 | 최신 상태 받기 | `git pull` | `Already up to date.` 또는 `Fast-forward` |
| 2 | 파일 고치기 | 편집기 | - |
| 3 | 무엇이 바뀌었나 | `git status`, `git diff` | `modified:`, `Untracked files` |
| 4 | 커밋에 담을 것만 올리기 | `git add 파일` | `git diff --staged`로 확인 |
| 5 | 기록하기 | `git commit -m "타입: 메시지"` | `1 file changed` |
| 6 | GitHub에 올리기 | `git push` | `main -> main` |
| 7 | 같은지 확인 | `git status` | `up to date with 'origin/main'` |

- 올리기 전에 **먼저 받는다.** `rejected`가 나오면 `pull` → (충돌 풀기) → `push` 순서이다.

## 2. 브랜치 흐름

| 순서 | 할 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 갈래 만들고 옮기기 | `git switch -c feature/이름` |
| 2 | 고치고 커밋 | `git add`, `git commit` |
| 3 | `main`으로 돌아오기 | `git switch main` |
| 4 | 합치기 | `git merge feature/이름` |
| 5 | 충돌이 나면 | 표시 정리 → `git add` → `git commit` (그만두려면 `git merge --abort`) |
| 6 | 갈래 지우기 | `git branch -d feature/이름` |

## 3. 팀 저장소·오픈소스 흐름

| 순서 | 할 일 | 명령 |
|:---:|:---:|:---:|
| 1 | fork하고 받기 | `gh repo fork 팀저장소 --clone` |
| 2 | 약속 읽기 | `CONTRIBUTING.md` |
| 3 | 작업 브랜치 | `git switch -c add-내아이디` |
| 4 | 커밋 | `git add`, `git commit` |
| 5 | **내 fork**에 올리기 | `git push -u origin add-내아이디` |
| 6 | **팀 저장소**로 PR | `gh pr create --base main` |
| 7 | 검사 보기 | `gh pr checks` (빨간색이면 같은 브랜치에 고쳐 `push`) |
| 8 | 합쳐진 뒤 받기 | 내 fork **Sync fork** → `git pull` |

## 4. 막혔을 때

| 상황 | 명령 | push한 뒤에도? |
|:---:|:---:|:---:|
| 커밋 전, 고친 것 버리기 | `git restore 파일` | (해당 없음) |
| 커밋 전, `add` 취소 | `git restore --staged 파일` | (해당 없음) |
| 방금 커밋 고치기 | `git commit --amend` | ❌ |
| 쌓인 커밋 취소 | `git revert 커밋` | ✅ |
| push가 거부됨 | `git pull` → `git push` | - |
| 충돌이 남 | 표시 정리 → `git add` → `git commit` | - |

- 헷갈리면 먼저 `git status`와 `git log --oneline`을 본다.

## 5. 💻 [터미널]

**① 하루 흐름 한 번 돌려 보기** — `remote_calc` 저장소에서 `math_util.py` 맨 끝에 함수를 하나 더하는 날이다.

```bash
cd $HOME/dc_git_lab/remote_calc   # 저장소 폴더로 이동
git pull                          # 1. 최신 상태 받기
git status                        # 3. 고친 것 확인 (편집기에서 함수를 붙인 뒤)
git diff                          # 무엇이 바뀌었나
git add math_util.py              # 4. 올리기
git commit -m "Feat: 나머지를 구하는 modulo 함수 추가"   # 5. 기록하기
git push                          # 6. GitHub에 올리기
git status                        # 7. 같은지 확인
```

```text
Already up to date.
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   math_util.py

no changes added to commit (use "git add" and/or "git commit -a")
```

- `git diff`와 `git commit`, `git push`의 출력은 앞서 본 형태와 같다. 마지막 `git status`는 아래처럼 나온다.

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

```text
상태가 바뀌는 순서
작업 디렉토리 (modified) ──git add──▶ 스테이징 영역 ──git commit──▶ 내 저장소 ──git push──▶ GitHub
```

- 처음과 끝의 `git status`가 모두 깨끗하고 `up to date`이면 하루 작업이 끝난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
