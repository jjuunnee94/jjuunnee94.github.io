---
title: "GitHub - 브랜치 올리고 PR 보내기 - git push -u, gh pr create"
date: 2026-12-12 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, pull-request, gh, branch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. PR을 보내는 흐름

- **PR**(Pull Request)은 "내 브랜치의 변경을 이 저장소의 `main`에 합쳐 주세요"라고 제안하는 요청이다.
- 브랜치를 만들어 커밋하고 push하는 것까지는 내 저장소에서 하던 것과 같다. 새로운 것은 마지막에 **팀 저장소로 PR을 보낸다**는 것이다.

```text
브랜치 만들기 → 파일 만들고 커밋 → 내 fork에 올리기(push) → 팀 저장소로 PR
```

| 단계 | 하는 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 최신 `main`에서 작업 브랜치를 만든다 | `git switch -c add-my-id` |
| 2 | 파일을 만들고 커밋한다 | `git add`, `git commit` |
| 3 | **내 fork**에 브랜치를 올린다 | `git push -u origin add-my-id` |
| 4 | **팀 저장소**의 `main`으로 PR을 보낸다 | `gh pr create --base main` |

| `gh pr create` 옵션 | 뜻 |
|:---:|:---:|
| `--base main` | PR을 받을 쪽 브랜치(팀 저장소의 `main`) |
| `--title "..."` | PR 제목. 커밋 메시지처럼 타입을 붙인다 |
| `--body "..."` | PR 설명 |

- 브랜치 이름은 `CONTRIBUTING.md`의 약속(`add-내아이디`)을 따른다.
- `git push`가 올라가는 곳은 `origin`, 즉 **내 fork**이다. 팀 저장소로 가는 것은 PR뿐이다.
- 이 글에서는 `CONTRIBUTING.md`의 세 줄 가운데 **`역할:` 줄을 일부러 뺀** 파일로 PR을 보내, 자동 검사가 어떻게 알려 주는지 본다.

## 2. 💻 [터미널]

**① 브랜치 만들기**

```bash
git switch -c add-my-id   # 작업 브랜치 만들고 옮기기
```

```text
Switched to a new branch 'add-my-id'
```

**② 파일 만들고 커밋하기** — 편집기에서 `members/my-id.md`를 새로 만든다(파일 이름의 `my-id`는 내 아이디, 소문자). 아래 두 줄을 저장한다.

```text
이름: 홍길동
한마디: 잘 부탁드립니다
```

```text
team-repo/
└── members/
    ├── README.md
    └── my-id.md      ← 새 파일
```

```bash
git add members/my-id.md                 # 올리기
git commit -m "Docs: my-id 소개 추가"      # 기록하기
```

```text
[add-my-id 24f693f] Docs: my-id 소개 추가
 1 file changed, 2 insertions(+)
 create mode 100644 members/my-id.md
```

**③ 내 fork에 올리기**

```bash
git push -u origin add-my-id   # 내 fork에 브랜치 올리고 짝짓기
```

```text
remote: 
remote: Create a pull request for 'add-my-id' on GitHub by visiting:
remote:      https://github.com/my-id/team-repo/pull/new/add-my-id
remote: 
To https://github.com/my-id/team-repo.git
 * [new branch]      add-my-id -> add-my-id
Branch 'add-my-id' set up to track remote branch 'add-my-id' from 'origin'.
```

- `[new branch]`가 보이면 **내 fork**에 브랜치가 올라간 것이다. `To` 줄의 주소가 `my-id/...`인지 본다.

**④ 팀 저장소로 PR 보내기**

```bash
gh pr create --base main --title "Docs: my-id 소개 추가" --body "members/my-id.md 를 추가했습니다."
```

```text
Creating pull request for my-id:add-my-id into main in team-org/team-repo

https://github.com/team-org/team-repo/pull/2
```

```text
my-id/team-repo : add-my-id ──PR #2──▶ team-org/team-repo : main
```

- `into main in team-org/team-repo`이면 PR이 팀 저장소로 간 것이다. 끝의 숫자가 PR 번호이고, 사람마다 다르다.
- 🌐 `gh pr view --web`으로 브라우저에서 내 PR 화면을 열 수 있다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
