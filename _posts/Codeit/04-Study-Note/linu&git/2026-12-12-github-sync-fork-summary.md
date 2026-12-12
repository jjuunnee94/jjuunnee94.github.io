---
title: "GitHub - 합쳐진 main 받아 오기와 팀·오픈소스 한 장 정리 - Sync fork, git pull"
date: 2026-12-12 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, sync-fork, pull, open-source, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 두 단계로 받는다

- 관리자가 PR을 합치면 **팀 저장소의 `main`**이 바뀐다. 내 fork와 내 PC의 `main`은 그대로이다.
- 그래서 두 단계로 받는다.

```text
팀 저장소 ──① Sync fork (브라우저)──▶ 내 fork ──② git pull──▶ 내 PC
```

| 할 일 | 하는 일 |
|:---:|:---:|
| 내 fork 페이지의 **Sync fork → Update branch** | GitHub 안에서 내 fork의 `main`을 팀 저장소와 같게 만든다 |
| `git pull` | 내 fork의 `main`을 내 PC로 받는다 (내 저장소에서 하던 것과 같다) |

- 브라우저의 PR 화면이 보라색 **Merged**로 바뀐 뒤에 진행한다.
- 🌐 내 fork 페이지 파일 목록 위에 `This branch is N commits behind team-org/team-repo:main`이 보이면 **Sync fork**를 누르고 **Update branch**를 누른다. `This branch is up to date with team-org/team-repo:main`으로 바뀌면 된다. N은 합쳐진 PR 수에 따라 다르다.

## 2. 💻 [터미널]

**① 내 PC로 받기**

```bash
git switch main   # main으로 돌아오기
git pull          # 내 fork의 main 받기
ls members        # 받아진 파일 보기
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
From https://github.com/my-id/team-repo
   d266c6c..9b5afcb  main       -> origin/main
Updating d266c6c..9b5afcb
Fast-forward
 members/minji-kim.md  | 3 +++
 members/my-id.md      | 3 +++
 members/teacher-id.md | 3 +++
 3 files changed, 9 insertions(+)
 create mode 100644 members/minji-kim.md
 create mode 100644 members/my-id.md
 create mode 100644 members/teacher-id.md
README.md
minji-kim.md
my-id.md
teacher-id.md
```

```text
members/
├── README.md
├── minji-kim.md      ← 다른 사람의 소개 파일
├── my-id.md          ← 내가 PR로 보낸 파일
└── teacher-id.md
```

- `-> origin/main` 줄과 `Fast-forward`가 보이고, 내 파일과 함께 다른 사람의 소개 파일이 받아지면 성공이다.
- `git switch main`의 `up to date`는 내 PC가 마지막으로 확인한 때 기준이라 pull 전에도 이렇게 나온다. `git pull`이 `Already up to date.`만 보이면 Sync fork를 빠뜨린 것이다.

**② 합쳐진 모양 보기**

```bash
git log --oneline --graph   # 갈래 모양까지 보기
```

```text
*   9b5afcb Merge pull request #3 from minji-kim/add-minji-kim
|\  
| * 4c5a7f3 Docs: minji-kim 소개 추가
|/  
*   33eee8f Merge pull request #2 from my-id/add-my-id
|\  
| * 1af3b06 Docs: 역할 추가
| * 24f693f Docs: my-id 소개 추가
* |   ff849e1 Merge pull request #1 from teacher-id/add-teacher-id
|\ \  
| |/  
|/|   
| * 8865bde Docs: teacher-id 소개 추가
|/  
* d266c6c CI: add DrillCheck members workflow
* f62452b Docs: add members directory
* cc50a23 Docs: add CONTRIBUTING.md
* 8182648 Docs: add README with DrillCheck Lab guide
* 9caff65 Initial commit
```

- PR마다 `Merge pull request #번호` 커밋이 하나씩 있고, 내 커밋 두 개(`소개 추가`, `역할 추가`)가 `#2` 갈래에 들어 있으면 성공이다.

## 3. 한 장 정리 — 팀 프로젝트와 오픈소스

| 순서 | 쓰기 권한을 받은 팀 프로젝트 | 오픈소스 / 읽기 권한 |
|:---:|:---:|:---:|
| 1. 받기 | `git clone 팀저장소주소` | `gh repo fork 팀저장소 --clone` |
| 2. 약속 읽기 | README, CONTRIBUTING.md | README, **CONTRIBUTING.md**, 이슈 목록 |
| 3. 최신 main | `git switch main` → `git pull` | 내 fork **Sync fork** → `git switch main` → `git pull` |
| 4. 브랜치 | `git switch -c feature/이름` | `git switch -c 작업이름` |
| 5. 올리기 | `git push -u origin 브랜치` (팀 저장소) | `git push -u origin 브랜치` (내 fork) |
| 6. PR | `gh pr create --base main` | `gh pr create --base main` (팀 저장소로 간다) |
| 7. 검사, 리뷰 | 빨간색이면 같은 브랜치에 고쳐서 push | 같음 |
| 8. 합치기 | 팀원이 승인한 뒤 | 관리자(메인테이너)가 |
| 9. 정리 | `git pull` → `git branch -d` | **Sync fork** → `git pull` → `git branch -d` → `git push origin --delete` |

**오픈소스에 처음 기여할 때 더 챙길 것**

- 큰 변경은 PR 전에 이슈를 먼저 열어 해도 되는지 묻는다. 오타, 문서 고치기는 바로 PR해도 된다.
- PR 하나에 변경 하나. 검사가 빨간색이면 이유를 먼저 읽는다.
- AI 도구로 만든 코드나 글이면 PR 설명에 그렇다고 적고, 내가 읽고 확인한 뒤 보낸다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
