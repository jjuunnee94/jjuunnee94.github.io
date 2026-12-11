---
title: "GitHub - 처음 올리기 - git branch -M main, git push -u origin main"
date: 2026-12-11 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, push, upstream, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 처음 올릴 때 쓰는 명령

- 올리는 것을 **push**라고 한다. 내 커밋을 `origin`(GitHub)으로 보낸다.
- 처음 한 번은 `-u`를 붙여서 내 `main`과 GitHub의 `main`을 **짝지어 둔다.** 이후에는 `git push`만 써도 어디로 올릴지 안다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git branch -M main` | 지금 브랜치 이름을 `main`으로 맞춘다 |
| `git push -u origin main` | `main`을 `origin`에 올리고, 둘을 짝지어 둔다 |
| `git status` | `up to date with 'origin/main'`이면 내 것과 GitHub 것이 같다 |

- `-u`는 `--set-upstream`의 줄임말이고, 짝지은 원격 브랜치를 **upstream**(따라갈 곳)이라고 부른다.
- `git branch -M main`은 이미 `main`이면 아무것도 출력하지 않는다.

```text
내 PC          GitHub
main ──push──▶ origin/main
```

## 2. 처음부터 세 단계로 다시 해 보기

| 단계 | 하는 일 | 명령 |
|:---:|:---:|:---:|
| 0 | 로컬 저장소와 첫 커밋 | `git init`, `git add`, `git commit` |
| 1 | GitHub에 **빈** 저장소 만들기 | `gh repo create 이름 --public` |
| 2 | `origin`으로 연결 | `git remote add origin 주소` |
| 3 | 올리기 | `git branch -M main`, `git push -u origin main` |

- 올린 뒤 🌐 `https://github.com/my-id/저장소이름`을 열거나 새로고침하면 파일과 커밋이 보인다. README가 있으면 첫 화면에 내용이 나온다.

## 3. 💻 [터미널]

**① 앞 글에서 연결한 `remote_calc` 올리기**

```bash
git branch -M main        # 브랜치 이름을 main으로 맞추기
git push -u origin main   # main을 올리고 짝짓기
git status                # 올라갔는지 확인
```

```text
To https://github.com/my-id/remote_calc.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

- `* [new branch] main -> main`과 `set up to track`이 보이면 성공이다.
- 🌐 GitHub 저장소 페이지에 `math_util.py`와 커밋 1개가 보인다.

**② 새 저장소로 한 번 더** — `remote_demo`를 만들어 올린다. 먼저 `remote_calc`에서 나와 `dc_git_lab`으로 간다. 저장소 안에 저장소를 만들지 않도록 조심한다.

```markdown
# remote_demo

GitHub 에 처음 올려 보는 저장소입니다.
```

```bash
cd $HOME/dc_git_lab                                                # 연습 폴더로 (remote_calc 밖으로)
mkdir remote_demo                                                  # 새 폴더 만들기
cd remote_demo                                                     # 그 안으로 들어가기
git init                                                           # 저장소로 만들기
git add README.md                                                  # (위 README.md를 저장한 뒤) 올리기
git commit -m "Docs: README 추가"                                    # 기록하기
gh repo create remote_demo --public                                # GitHub에 빈 저장소 만들기
git remote add origin https://github.com/my-id/remote_demo.git     # origin으로 연결
git branch -M main                                                 # 브랜치 이름 맞추기
git push -u origin main                                            # 올리고 짝짓기
git remote -v                                                      # 연결 확인
git status                                                         # 같은 상태인지 확인
```

```text
origin	https://github.com/my-id/remote_demo.git (fetch)
origin	https://github.com/my-id/remote_demo.git (push)
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

```text
dc_git_lab/
├── remote_calc/    ← origin: my-id/remote_calc
└── remote_demo/    ← origin: my-id/remote_demo
    └── README.md
```

- `origin`이 내 `remote_demo` 주소를 가리키고 `up to date with 'origin/main'`이 보이면 성공이다. GitHub 페이지 첫 화면에 README 내용이 보인다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
