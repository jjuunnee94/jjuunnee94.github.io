---
title: "Git - 저장소 만들기와 세 공간 - git init, git status"
date: 2026-12-10 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, init, status, staging, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 저장소와 세 공간

- **저장소**(repository)는 Git이 기록을 쌓는 폴더이다. 일반 폴더에서 `git init`을 하면 그 폴더가 저장소가 된다.
- Git은 파일을 **세 공간**으로 나눠 다룬다.

| 공간 | 뜻 | 옮기는 명령 |
|:---:|:---:|:---:|
| 작업 디렉토리 | 내가 파일을 고치는 평범한 폴더 | - |
| 스테이징 영역 | 이번 커밋에 담을 것만 골라 두는 자리 | `git add` |
| 저장소 | 커밋(기록)이 쌓이는 곳 | `git commit` |

```text
작업 디렉토리 ──git add──▶ 스테이징 영역 ──git commit──▶ 저장소
```

## 2. 명령

| 명령 | 하는 일 |
|:---:|:---:|
| `git init` | 지금 폴더를 저장소로 만든다 |
| `git status` | 무엇이 어느 공간에 있는지 보여 준다 |

- `git status`는 보여 주기만 하고 아무것도 바꾸지 않는다. 헷갈릴 때마다 입력해도 안전하다.
- 저장소를 만들면 폴더 안에 숨김 폴더 `.git`이 생기고, 모든 기록이 여기에 쌓인다. 이 폴더를 지우면 기록도 사라진다.

## 3. 💻 [터미널]

**① 연습 폴더 만들고 들어가기**

```bash
cd $HOME                # 홈 폴더로 이동
mkdir dc_git_lab        # 연습용 폴더 만들기
cd dc_git_lab           # 그 안으로 들어가기
mkdir math_util         # 계산기 프로젝트 폴더 만들기
cd math_util            # 그 안으로 들어가기
git config user.name    # 커밋에 남을 이름 확인
git config user.email   # 커밋에 남을 이메일 확인
```

```text
홍길동
hong@example.com
```

```text
~/
└── dc_git_lab/
    └── math_util/      ← 지금 여기
```

- `dc_git_lab`이 이미 있다는 오류가 나면 무시하고 다음 줄로 간다. 이름이나 이메일이 안 나오면 전역 설정을 먼저 한다.

**② 저장소로 만들고 상태 보기**

```bash
git init     # 이 폴더를 저장소로 만들기
git status   # 지금 상태 보기
```

```text
Initialized empty Git repository in /Users/hong/dc_git_lab/math_util/.git/
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

```text
math_util/
└── .git/      ← 숨김 폴더, 기록이 쌓이는 곳
```

- `On branch main`은 지금 `main` 브랜치에 있다는 뜻이고, `No commits yet`은 아직 기록이 하나도 없다는 뜻이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
