---
title: "GitHub - 통째로 받기 - git clone과 fork, PR의 흐름"
date: 2026-12-11 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, clone, fork, pull-request, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. clone

- **clone**은 원격 저장소를 **기록까지 통째로** 내 컴퓨터에 복제한다.
- 새 컴퓨터에서 작업을 이어 가거나, 남이 만든 저장소를 받아 볼 때 쓴다.
- clone한 저장소는 `origin`이 **이미 연결**돼 있다. 그래서 `-u` 없이 바로 `git push`, `git pull`을 할 수 있다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git clone 주소` | 저장소를 받는다. 폴더 이름은 저장소 이름이 된다 |
| `git clone 주소 폴더이름` | 지정한 폴더 이름으로 받는다 |

## 2. 남의 저장소에는 바로 push할 수 없다

- 남의 저장소에는 보통 **쓰기 권한이 없다.** 그래서 GitHub에서는 아래 순서로 기여한다.

| 단계 | 하는 일 |
|:---:|:---:|
| 포크 (Fork) | 🌐 남의 저장소 페이지의 **Fork** 버튼. 똑같은 저장소가 **내 계정** 아래 생긴다 |
| clone | 내 계정의 포크를 내 컴퓨터로 받는다 |
| 브랜치에서 작업 | `git switch -c feature/...`, 커밋 |
| push | `git push -u origin feature/...` (원본이 아니라 내 포크로 올라간다) |
| Pull Request (PR) | 🌐 "이 변경을 합쳐 주세요"라고 원본 저장소에 제안한다. 관리자가 보고, 의견을 달고, 괜찮으면 합친다 |

- 오픈소스에 기여하는 기본 모양이고, 팀 프로젝트에서도 PR로 서로의 코드를 보고 합친다.
- **올리기 전에 먼저 받기.** `rejected`가 나와도 당황하지 않고 `pull` → (충돌 풀기) → `push` 순서로 하면 된다.

## 3. 💻 [터미널]

**① 내 `remote_calc`를 다른 폴더 이름으로 받기**

```bash
cd $HOME/dc_git_lab                                                       # 연습 폴더로 이동
git clone https://github.com/my-id/remote_calc.git remote_calc_copy       # 통째로 받기 (폴더 이름 지정)
cd remote_calc_copy                                                       # 받은 폴더로 들어가기
git log --oneline -3                                                      # 최근 3개 기록 보기
git remote -v                                                             # origin이 연결돼 있는지 보기
```

```text
Cloning into 'remote_calc_copy'...
done.
97b3948 (HEAD -> main, origin/main, origin/HEAD) Fix: times 반올림과 정수 변환 정리
678c3e0 Feat: times 결과를 정수로 돌려주기
db1ca0a Update math_util.py
origin	https://github.com/my-id/remote_calc.git (fetch)
origin	https://github.com/my-id/remote_calc.git (push)
```

```text
dc_git_lab/
├── remote_calc/          ← 원래 저장소
└── remote_calc_copy/     ← clone으로 받은 복사본 (기록까지 그대로, origin 연결됨)
```

- `Cloning into '...'` 다음에 폴더 안에 지금까지의 커밋이 그대로 있으면 성공이다.
- `origin/HEAD`는 원격 저장소가 기본으로 가리키는 브랜치(`main`)를 뜻한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
