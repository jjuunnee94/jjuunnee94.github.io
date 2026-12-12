---
title: "Git - 자주 만나는 오류와 힌트 메시지 읽기"
date: 2026-12-12 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, error, troubleshooting, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 오류를 만났을 때 순서

- Git의 오류는 **무엇이 문제인지와 다음 할 일**을 함께 알려 주는 경우가 많다. `hint:` 줄이나 괄호 안의 `(use "...")` 줄을 먼저 읽는다.
- 막히면 이 세 명령을 차례로 본다.

| 순서 | 명령 | 알 수 있는 것 |
|:---:|:---:|:---:|
| 1 | `pwd` | 지금 어느 폴더인가 |
| 2 | `git status` | 파일이 어느 공간에 있고, 원격과 어떻게 다른가 |
| 3 | `git log --oneline` | 기록이 어디까지 쌓였는가 |

## 2. 메시지별 뜻과 할 일

| 메시지 | 뜻 | 할 일 |
|:---:|:---:|:---:|
| `command not found`, "인식되지 않습니다" | 그 프로그램을 터미널이 못 찾는다 | 설치하고 **터미널을 새로 열기** |
| `fatal: not a git repository (or any of the parent directories): .git` | 지금 폴더가 **저장소가 아니다** | `pwd`로 위치를 보고 저장소 폴더로 `cd` (새로 시작하려면 `git init`) |
| `Author identity unknown` + `Please tell me who you are` | 커밋에 남길 **이름과 이메일**이 없다 | `git config --global user.name`, `user.email` 입력 |
| `fatal: pathspec '파일' did not match any files` | 그 이름의 파일이 없다 (오타, 다른 폴더) | `ls`로 이름과 위치 확인 |
| `nothing to commit, working tree clean` | 커밋할 변경이 없다 | 정상. 고친 뒤에 다시 `add` |
| `You are not logged into any GitHub hosts` | `gh`에 로그인이 안 됐다 | `gh auth login`, `gh auth setup-git` |
| `! [rejected] ... (fetch first)` | GitHub에 **내가 못 받은 커밋**이 있다 | `git pull` → (충돌 풀기) → `git push` |
| `CONFLICT (content): Merge conflict in 파일` | 같은 곳을 다르게 고쳐서 **충돌** | 표시(`<<<<<<<`) 정리 → `git add` → `git commit` |
| `Permission ... denied`, `error: 403` | 그 저장소에 **쓰기 권한이 없다** | 내 fork(`origin`)에 올리고 PR로 제안 |
| `no checks reported on the 'main' branch` | `main`에서는 PR 검사가 없다 | PR을 보낸 **브랜치**에서 `gh pr checks` |

- 위 메시지는 서로 다른 원인이라 **같은 방법으로 풀리지 않는다.** 메시지의 첫 줄을 읽고 표에서 찾는다.

## 3. 💻 [터미널]

**① 저장소가 아닌 폴더에서 입력했을 때**

```bash
cd $HOME/Downloads   # 저장소가 아닌 폴더로 이동
git status           # 저장소가 아니면 오류
```

```text
fatal: not a git repository (or any of the parent directories): .git
```

```text
~/
├── dc_git_lab/
│   └── math_util/    ← 여기가 저장소 (.git이 있음)
└── Downloads/        ← 여기는 저장소가 아님
```

- 이 오류는 대부분 **엉뚱한 폴더**에서 입력한 것이다. `cd $HOME/dc_git_lab/math_util`처럼 저장소 폴더로 가서 다시 입력한다.

**② 이름과 이메일을 정하지 않고 커밋했을 때**

```bash
git commit -m "x"   # 이름이 없는 상태에서 커밋
```

```text
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.
```

- 안내된 두 명령에 내 이메일과 이름을 넣어 입력한 뒤 같은 커밋을 다시 한다. 마지막 줄의 `--global`을 빼면 **이 저장소에만** 적용된다.

**③ 없는 파일을 올리려 했을 때**

```bash
git add nofile.txt   # 존재하지 않는 파일 이름
```

```text
fatal: pathspec 'nofile.txt' did not match any files
```

- 파일 이름의 오타나 위치를 `ls`로 확인한다. 폴더 안의 파일이라면 `members/my-id.md`처럼 경로를 함께 쓴다.

**④ 커밋할 것이 없을 때**

```bash
git commit -m "two"   # 고친 것이 없는 상태에서 커밋
```

```text
On branch main
nothing to commit, working tree clean
```

- 오류처럼 보이지만 **정상 상태 보고**이다. 파일을 고치고 `git add`를 한 뒤 다시 커밋한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
