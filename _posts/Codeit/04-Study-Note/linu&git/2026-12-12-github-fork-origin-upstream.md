---
title: "GitHub - 팀 저장소에 기여하는 구조 - fork, origin, upstream"
date: 2026-12-12 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, fork, upstream, origin, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 내 저장소와 무엇이 다른가

- 내 저장소에 올릴 때는 저장소도 내 것, 올리는 사람도 나였다. 팀 저장소나 오픈소스에서는 저장소의 주인이 따로 있고, 나는 **PR을 보내는 사람**이다.
- 팀 저장소에는 직접 브랜치를 올릴 **쓰기 권한이 없다.** 그래서 **내 계정으로 fork**한 뒤 PR을 보낸다.

```text
team-org/team-repo    팀 저장소 (upstream)   ← PR을 보내는 곳, 관리자가 합친다
        │  fork (내 계정으로 복사)
        ▼
my-id/team-repo       내 복사본 (origin)     ← 내 브랜치를 올리는 곳
        │  clone
        ▼
내 PC
```

| | 내 저장소 | 팀 저장소 / 오픈소스 |
|:---:|:---:|:---:|
| 저장소 주인 | 나 | 팀 (관리자) |
| 브랜치를 올리는 곳 | 내 저장소 (`origin`) | 내 fork (`origin`) |
| 올린 것을 합치는 방법 | `main`에 바로 push | **팀 저장소**의 `main`으로 PR |
| 합치는 사람 | 나 | 관리자 (리뷰한 뒤) |
| 최신 `main` 받기 | `git pull` | 내 fork를 **Sync fork**한 뒤 `git pull` |
| PR마다 자동 검사 | 없음 | 있음 |

## 2. 이름 두 개

| 이름 | 가리키는 곳 | 하는 일 |
|:---:|:---:|:---:|
| `origin` | **내 fork** (`my-id/...`) | 내 브랜치를 올린다 (push) |
| `upstream` | **팀 저장소** (`team-org/...`) | 최신 `main`을 받아 온다. 직접 push는 못 한다 |

| 명령 | 하는 일 |
|:---:|:---:|
| `gh repo fork 팀저장소 --clone` | 팀 저장소를 내 계정으로 fork하고, 내 PC로 clone하고, 팀 저장소를 `upstream`이라는 이름으로 연결한다 |
| `git remote -v` | 연결된 원격 저장소 목록을 본다 |

- 팀이 지킬 약속은 저장소의 `CONTRIBUTING.md`에 적혀 있다. 오픈소스 저장소도 대부분 이 파일을 둔다. **PR을 보내기 전에 먼저 읽는 파일**이다.

## 3. 💻 [터미널]

**① fork하고 받기**

```bash
cd $HOME/dc_git_lab                           # 연습 폴더로 이동
gh repo fork team-org/team-repo --clone       # fork + clone + upstream 연결
cd team-repo                                  # 받은 폴더로 들어가기
```

```text
✓ Created fork my-id/team-repo
Cloning into 'team-repo'...
remote: Enumerating objects: 18, done.
remote: Counting objects: 100% (18/18), done.
remote: Compressing objects: 100% (13/13), done.
remote: Total 18 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (18/18), 6.42 KiB | 6.42 MiB/s, done.
Resolving deltas: 100% (2/2), done.
Updating upstream
From https://github.com/team-org/team-repo
 * [new branch]      main       -> upstream/main
✓ Cloned fork
```

- `Created fork`와 `Cloned fork`가 보이면 된다. `-> upstream/main` 줄은 팀 저장소를 `upstream`이라는 이름으로 연결해 받아 왔다는 뜻이다. 숫자(objects, KiB)는 달라도 된다.
- `gh` 버전에 따라 끝에 `Repository ... set as the default repository` 줄이 더 나올 수 있다. 앞으로 `gh` 명령이 팀 저장소를 기준으로 동작한다는 안내이다.

**② 연결 확인하기**

```bash
git remote -v      # 연결된 원격 목록
git log --oneline  # 팀 저장소의 기록
ls members         # 팀 저장소에 있는 폴더 보기
```

```text
origin	https://github.com/my-id/team-repo.git (fetch)
origin	https://github.com/my-id/team-repo.git (push)
upstream	https://github.com/team-org/team-repo.git (fetch)
upstream	https://github.com/team-org/team-repo.git (push)
d266c6c (HEAD -> main, upstream/main, origin/main, origin/HEAD) CI: add DrillCheck members workflow
f62452b Docs: add members directory
cc50a23 Docs: add CONTRIBUTING.md
8182648 Docs: add README with DrillCheck Lab guide
9caff65 Initial commit
README.md
```

```text
team-repo/
├── .github/workflows/drillcheck.yml    ← PR마다 도는 자동 검사
├── CONTRIBUTING.md                     ← 기여 약속
├── README.md
└── members/
    └── README.md
```

- `origin`은 내 fork(`my-id/...`), `upstream`은 팀 저장소(`team-org/...`)이다. 해시는 저장소마다 다르다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
