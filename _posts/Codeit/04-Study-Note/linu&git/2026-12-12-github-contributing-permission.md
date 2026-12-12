---
title: "GitHub - CONTRIBUTING.md 읽기와 push 권한 확인하기"
date: 2026-12-12 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, contributing, permission, upstream, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. PR을 보내기 전에 약속부터 읽는다

- 저장소마다 지킬 약속이 있다. 보통 `README.md`와 **`CONTRIBUTING.md`**에 적혀 있다.
- 아래는 예시 저장소의 `CONTRIBUTING.md`이다.

```markdown
# 기여하는 방법

1. 이 저장소를 내 계정으로 fork합니다.
2. `main`에서 `add-내아이디` 브랜치를 만듭니다.
3. `members/내아이디.md` 파일 하나를 만듭니다. (소문자)
4. 아래 세 줄을 모두 작성합니다:
   이름: 닉네임
   역할: 데이터 전처리
   한마디: 잘 부탁드립니다
5. 이 저장소의 `main`으로 Pull Request를 엽니다.
```

| 약속 | 내용 |
|:---:|:---:|
| 파일 이름 | `members/내아이디.md`, 아이디는 **소문자**. 예: 아이디가 `Hong-GD`이면 `members/hong-gd.md` |
| 내용 | `이름:`, `역할:`, `한마디:` 세 줄 모두 `:` 뒤에 내용이 있어야 한다. `:`는 앞 글자에 붙여 쓴다(`이름: 홍길동`) |
| 범위 | 내 파일 하나만 바꾼다. 다른 사람의 파일은 고치지 않는다 |

## 2. 어디에 올릴 수 있는가

| 원격 | 내 권한 | 결과 |
|:---:|:---:|:---:|
| `origin` (내 fork) | 쓰기 가능 | push 성공 |
| `upstream` (팀 저장소) | 읽기만 가능 | push **거부** (`403`) |

- 팀 저장소에 직접 push하면 거부되고 팀 저장소는 바뀌지 않는다. 그래서 내 fork에 올리고 PR로 제안한다.
- 확인용으로 만든 브랜치는 **내 fork와 내 PC 양쪽에서** 지워서 정리한다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git branch` | 내 PC의 브랜치 목록 |
| `git branch -r` | 원격 브랜치 목록 (`origin/...`, `upstream/...`) |
| `git push 원격 --delete 브랜치` | 원격의 브랜치를 지운다 |

## 3. 💻 [터미널]

**① 팀 저장소에 직접 push해 보기 (거부가 정상)**

```bash
git push upstream main   # 팀 저장소에 직접 올리기 시도
```

```text
remote: Permission to team-org/team-repo.git denied to my-id.
fatal: unable to access 'https://github.com/team-org/team-repo.git/': The requested URL returned error: 403
```

- `Permission ... denied`와 `403`이 나오면 예상대로이다. 팀 저장소에는 올릴 수 없다.

**② 내 fork에는 올릴 수 있다**

```bash
git switch -c try-push        # 확인용 브랜치 만들고 옮기기
git push -u origin try-push   # 내 fork에 올리고 짝짓기
git branch -r                 # 원격 브랜치 목록 보기
```

```text
Switched to a new branch 'try-push'
To https://github.com/my-id/team-repo.git
 * [new branch]      try-push -> try-push
Branch 'try-push' set up to track remote branch 'try-push' from 'origin'.
  origin/HEAD -> origin/main
  origin/main
  origin/try-push
  upstream/main
```

**③ 확인용 브랜치 정리하기**

```bash
git push origin --delete try-push   # 내 fork에서 지우기
git switch main                     # main으로 돌아오기
git branch -d try-push              # 내 PC에서 지우기
git branch                          # 내 PC의 브랜치
git branch -r                       # 원격 브랜치
```

```text
To https://github.com/my-id/team-repo.git
 - [deleted]         try-push
Switched to branch 'main'
Deleted branch try-push (was d266c6c).
* main
  origin/HEAD -> origin/main
  origin/main
  upstream/main
```

```text
내 PC:   main
내 fork: origin/main
팀 저장소: upstream/main     ← 여기에는 직접 push 못 함
```

- 내 PC에는 `main` 하나만 있고, 원격 목록에 `origin/try-push`가 **없으면** 정리가 끝난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
