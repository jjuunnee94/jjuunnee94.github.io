---
title: "Git - git status 읽는 법 - 상태별 문구 한눈에 보기"
date: 2026-12-12 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, status, staging, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 파일 상태 문구

- `git status`는 보여 주기만 하고 아무것도 바꾸지 않는다. 헷갈릴 때마다 입력해도 안전하다.
- 출력은 파일이 **어느 공간**에 있는지에 따라 칸이 나뉜다. 공간은 작업 디렉토리, 스테이징 영역, 저장소 세 곳이다.

| 보이는 문구 | 뜻 | 다음에 할 일 |
|:---:|:---:|:---:|
| `Untracked files` | Git이 아직 기록하지 않는 **새 파일** | `git add 파일` |
| `Changes not staged for commit` + `modified:` | 이미 기록된 파일을 **고쳤지만 아직 올리지 않음** | `git add 파일` (버리려면 `git restore 파일`) |
| `Changes to be committed` + `new file:` / `modified:` | 스테이징 영역에 **올라가서 다음 커밋에 담김** | `git commit -m "..."` (내리려면 `git restore --staged 파일`) |
| `nothing to commit, working tree clean` | 고친 것이 없는 **깨끗한 상태** | 할 일 없음 |
| `Unmerged paths` + `both modified:` | 머지 **충돌**이 난 파일 | 파일을 고치고 `git add`, `git commit` (그만두려면 `git merge --abort`) |

- 괄호 안의 `(use "...")` 줄이 지금 상황에 맞는 다음 명령을 알려 준다. 명령을 외우지 못해도 이 줄을 읽으면 된다.
- 한 파일이 두 칸에 동시에 나올 수도 있다. 올린 뒤에 같은 파일을 또 고쳤을 때이다.

## 2. 원격과 비교하는 문구

- 원격 저장소와 연결돼 있으면 맨 위 둘째 줄에 내 `main`과 `origin/main`의 차이가 나온다.

| 보이는 문구 | 뜻 | 할 일 |
|:---:|:---:|:---:|
| `up to date with 'origin/main'` | GitHub와 같다 | 없음 |
| `ahead of 'origin/main' by N commit` | 내 커밋이 N개 **더 많다** (아직 안 올림) | `git push` |
| `behind 'origin/main' by N commit, and can be fast-forwarded` | GitHub에 **내가 못 받은 커밋**이 N개 있다 | `git pull` |
| `have diverged` | 양쪽에 **서로 다른 커밋**이 있다 | `git pull` (충돌이 나면 풀고) → `git push` |

- 이 비교는 내 PC가 **마지막으로 GitHub와 연락한 때** 기준이다. 웹에서 고친 것은 `git pull`이나 `git fetch`를 해야 알 수 있다. `git fetch`는 새 커밋을 내려받기만 하고 내 `main`에 합치지는 않는다.

## 3. 💻 [터미널]

**① 여러 상태가 한꺼번에 나올 때** — 새 파일 `notes.txt`를 `git add`했고, `math_util.py`는 고치기만 했다.

```bash
git status   # 두 칸에 나뉜 상태 보기
```

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   notes.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   math_util.py
```

```text
calc/
├── .git/
├── math_util.py   ← 고침, 아직 올리지 않음 (Changes not staged)
└── notes.txt      ← add함 (Changes to be committed)
```

**② 커밋했지만 아직 올리지 않았을 때 (`ahead`)**

```bash
git add math_util.py          # 올리기
git commit -m "Feat: minus"   # 기록하기
git status                    # 원격과 비교
```

```text
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

- `working tree clean`이어도 **GitHub에는 아직 없다.** `ahead`가 보이면 `git push`를 한다.

**③ GitHub에 내가 못 받은 커밋이 있을 때 (`behind`, `diverged`)** — `git push`로 올린 뒤, 다른 곳에서 `README.md` 커밋을 GitHub에 올렸다고 하자.

```bash
git fetch    # 새 커밋 정보만 받아 오기 (합치지는 않음)
git status   # 비교 결과 보기
```

```text
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working tree clean
```

- 이 상태에서 내 PC에서도 커밋(`times`)을 하나 더 하면 이렇게 바뀐다.

```text
On branch main
Your branch and 'origin/main' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" if you want to integrate the remote branch with yours)

nothing to commit, working tree clean
```

```text
behind:     GitHub  ● plus ─ ● minus ─ ● README
            내 PC   ● plus ─ ● minus

diverged:   GitHub  ● plus ─ ● minus ─ ● README
            내 PC   ● plus ─ ● minus ─ ● times
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
