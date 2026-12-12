---
title: "Git - .gitignore - 커밋하지 않을 파일 정하기"
date: 2026-12-12 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, gitignore, untracked, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 왜 필요한가

- 파이썬을 실행하면 `__pycache__` 폴더가 저절로 생기고, `git status`에는 `Untracked files`로 계속 나온다. 이런 파일은 커밋하지 않지만 목록에 계속 보이면 진짜 새 파일을 놓치기 쉽다.
- **`.gitignore`** 파일에 이름을 적어 두면 Git이 그 파일들을 **없는 것처럼** 다룬다. `git status`에도 나오지 않고 `git add .`로도 올라가지 않는다.
- ⚠️[주의] 비밀번호, API 키, 토큰이 든 파일(`.env` 등)은 반드시 여기에 적는다. 한 번 커밋해서 GitHub에 올리면 기록에 남고, 공개 저장소라면 누구나 볼 수 있다.

## 2. 적는 방법

- 저장소의 맨 위 폴더에 `.gitignore`라는 이름의 파일을 만들고, **한 줄에 하나씩** 적는다.

| 적는 모양 | 뜻 | 예 |
|:---:|:---:|:---:|
| `이름` | 그 이름의 파일이나 폴더 | `.env` |
| `폴더/` | 그 폴더와 안의 모든 것 | `__pycache__/` |
| `*.확장자` | 그 확장자의 모든 파일 | `*.pyc` |
| `# 설명` | 주석 (무시됨) | `# 실행하면 생기는 폴더` |

## 3. 알아 둘 점

- `.gitignore` 파일 **자체는 커밋한다.** 그래야 팀원도 같은 규칙을 쓴다.
- **이미 커밋된 파일은** `.gitignore`에 적어도 **계속 추적된다.** 이 파일은 아직 기록되지 않은(Untracked) 파일에만 효과가 있다. 그래서 `.env`처럼 올리면 안 되는 파일은 **첫 커밋 전에** 적어 둔다.
- 커밋 메시지 타입으로는 `Chore`(설정 파일처럼 기능도 문서도 아닌 변경)를 쓰기도 한다.

## 4. 💻 [터미널]

**① 무시 규칙이 없을 때**

```bash
git status   # 실행해서 생긴 폴더와 비밀 값 파일이 보이는지 확인
```

```text
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.env
	__pycache__/

nothing added to commit but untracked files present (use "git add" to track)
```

```text
math_util/
├── .git/
├── .env              ← 비밀 값 (올리면 안 됨)
├── __pycache__/      ← 실행하면 자동으로 생기는 폴더
└── math_util.py
```

**② `.gitignore` 만들기** — 편집기에서 `.gitignore`를 만들고 아래 두 줄을 저장한다.

```text
__pycache__/
.env
```

```bash
git status   # 두 항목이 사라졌는지 확인
```

```text
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore

nothing added to commit but untracked files present (use "git add" to track)
```

- `.env`와 `__pycache__/`는 목록에서 사라지고, **`.gitignore` 자체**가 새 파일로 나온다.

**③ `.gitignore`를 커밋하기**

```bash
git add .gitignore                          # 규칙 파일 올리기
git commit -m "Chore: .gitignore 추가"       # 기록하기
git log --oneline                           # 이력 보기
git status                                  # 깨끗한지 확인
```

```text
[main b6ce150] Chore: .gitignore 추가
 1 file changed, 2 insertions(+)
 create mode 100644 .gitignore
b6ce150 (HEAD -> main) Chore: .gitignore 추가
7f349f4 Feat: plus
On branch main
nothing to commit, working tree clean
```

```text
math_util/
├── .git/
├── .gitignore        ← 커밋함
├── .env              ← 무시됨 (커밋되지 않음)
├── __pycache__/      ← 무시됨
└── math_util.py
```

- `working tree clean`이면 성공이다. `.env`와 `__pycache__/`는 파일이 그대로 있지만 Git은 모른 척한다. 해시는 사람마다 다르다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
