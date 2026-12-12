---
title: "GitHub - PR 자동 검사가 빨간색일 때 - gh pr checks와 고쳐서 push"
date: 2026-12-12 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, pull-request, checks, ci, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 자동 검사

- 팀 저장소에는 PR이 올 때마다 도는 **자동 검사**가 있다. `CONTRIBUTING.md`의 약속(내 파일 하나만, 세 줄 모두)을 지켰는지 본다. 이 예시에서는 수업용 검사인 **DrillCheck**이다.
- 검사가 실패하면 PR 화면에 빨간 ✗가 뜬다.
- 빨간색일 때 할 일은 하나이다. **같은 브랜치에 고쳐서 push한다.** PR은 새로 만들지 않는다. 브랜치에 커밋이 더해지면 그 PR에 저절로 더해지고, 검사도 다시 돈다.

| 명령 | 하는 일 |
|:---:|:---:|
| `gh pr checks` | **지금 브랜치의 PR** 검사 결과를 본다 |
| `gh pr view --web` | 브라우저에서 PR 화면을 연다 |

- `gh pr checks`는 지금 브랜치의 PR을 본다. `main`에서 입력하면 `no checks reported on the 'main' branch`가 나오므로 PR 브랜치(`add-my-id`)에서 입력한다.
- 검사 결과가 `pending`이면 10~20초 뒤 다시 입력한다. 1분이 지나도 `no checks reported`이면 관리자에게 알린다. 검사를 시작하려면 관리자 승인이 필요할 수 있다.

## 2. 실패 메시지 읽기

- 🌐 브라우저에서 내 PR을 열고 검사 칸의 **Details**를 누른다. 실패한 단계를 펼치면 이유가 나온다.

| 메시지 | 뜻 | 고치는 법 |
|:---:|:---:|:---:|
| `Missing or empty field: 역할:` (`이름:`, `한마디:`도 같음) | 그 줄이 없거나 `:` 뒤가 비었다. `역할 :`처럼 `:` 앞을 띄어도 이렇게 나온다 | 줄을 넣고 `역할: 내용`처럼 붙여 쓴다 |
| `Expected only 'members/my-id.md' to change, got: [...]` | 내 파일 말고 다른 파일도 바뀌었거나, 파일 이름이 아이디(소문자)와 다르다 | `got:` 뒤 목록을 보고 다른 파일은 되돌리고, 이름은 `git mv`로 고친다 |
| `File not found: members/my-id.md` | 내 아이디 이름의 파일이 없다 | 파일 이름을 아이디(소문자)로 맞춘다 |

## 3. 💻 [터미널]

**① 검사 결과 보기** — PR을 보낸 직후 `add-my-id` 브랜치에서 입력한다.

```bash
gh pr checks   # 검사 결과 보기
```

```text
Some checks were not successful
0 cancelled, 1 failing, 0 successful, 0 skipped, and 0 pending checks

   NAME                                          DESCRIPTION  ELAPSED  URL
X  DrillCheck/DrillCheck/members (pull_request)               8s       https://github.com/team-org/team-repo/actions/runs/12034567801/job/36103703404
```

- `1 failing`과 `X`가 보이면 예상대로이다. 브라우저의 **Details**에서 `Check member file` 단계를 펼치면 이유가 나온다.

```text
Missing or empty field: 역할:
Error: Process completed with exit code 1.
```

- `역할:` 줄이 없거나 비어 있다는 뜻이다.

**② 같은 브랜치에 고쳐서 push하기** — `members/my-id.md`에 `역할:` 줄을 넣어 아래처럼 만들고 저장한다.

```text
이름: 홍길동
역할: 데이터 전처리
한마디: 잘 부탁드립니다
```

```bash
git add members/my-id.md       # 고친 파일 올리기
git commit -m "Docs: 역할 추가"   # 기록하기
git push                       # 같은 브랜치에 올리기 (-u를 이미 했으므로 이것만으로 됨)
```

```text
[add-my-id 1af3b06] Docs: 역할 추가
 1 file changed, 1 insertion(+)
To https://github.com/my-id/team-repo.git
   24f693f..1af3b06  add-my-id -> add-my-id
```

- `[new branch]`가 아니라 해시 두 개가 `..`로 이어진 줄이 나온다. 같은 브랜치(`add-my-id`)에 커밋이 더해졌다는 뜻이다.

**③ 다시 검사 결과 보기**

```bash
gh pr checks   # 검사 결과 다시 보기
```

```text
All checks were successful
0 cancelled, 0 failing, 1 successful, 0 skipped, and 0 pending checks

   NAME                                          DESCRIPTION  ELAPSED  URL
✓  DrillCheck/DrillCheck/members (pull_request)               7s       https://github.com/team-org/team-repo/actions/runs/12034571902/job/36103715707
```

```text
PR #2 (add-my-id)
├── 24f693f Docs: my-id 소개 추가   ← 처음 PR을 보낸 커밋 (검사 실패)
└── 1af3b06 Docs: 역할 추가          ← 고쳐서 push한 커밋 (검사 통과)
```

- `All checks were successful`이면 된다. 브라우저의 PR 화면을 새로 고치면 커밋이 2개가 되고 초록색 ✓가 보인다. **Details**에는 `PASS: members/my-id.md` 한 줄이 나온다.
- 이제 관리자가 PR을 읽고 합칠 때까지 기다린다. **내 PR을 내가 합치지 않는다.** 읽기 권한이라 합치기 버튼도 보이지 않는다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
