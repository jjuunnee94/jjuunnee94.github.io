---
title: "GitHub - 받고, 고치고, 올리기 - git pull, git push"
date: 2026-12-11 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, pull, push, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 평소 작업 흐름

- 이제부터는 `-u` 없이 `git push`, `git pull`만 쓴다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git pull` | GitHub에서 바뀐 것을 받아와 합친다 |
| `git push` | 내 커밋을 GitHub에 올린다 |

- GitHub 웹에서 파일을 고치면 **원격에만** 커밋이 생긴다. 다른 컴퓨터에서 올린 경우도 같다. 그러면 내 PC와 GitHub의 기록이 달라진다.
- 그래서 작업을 시작할 때 **먼저 `git pull`**을 하는 습관을 들인다.

```text
GitHub:  ● ─ ● ─ ● (웹에서 만든 커밋)
내 PC:   ● ─ ●
          └── git pull ──▶ 내 PC도 ● ─ ● ─ ●
```

| 단계 | 하는 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 최신 상태 받기 | `git pull` |
| 2 | 고치고 커밋 | `git add`, `git commit` |
| 3 | 올리기 | `git push` |
| 4 | 확인 | `git status` |

## 2. 💻 [터미널]

**① 웹에서 README 만들기** — 🌐 `remote_calc` 저장소 페이지에서 **Add file → Create new file**을 누른다. 파일 이름은 `README.md`, 내용은 아래와 같이 쓰고 **Commit changes**를 누른다(창이 뜨면 한 번 더 누른다).

```markdown
# remote_calc

GitHub 연습용 계산기입니다.
```

**② 받아오기**

```bash
cd $HOME/dc_git_lab/remote_calc   # 저장소 폴더로 이동
git log --oneline                 # pull 전 이력
git pull                          # GitHub에서 받아와 합치기
git log --oneline                 # pull 후 이력
```

```text
7c86d02 (HEAD -> main, origin/main) Feat: plus 와 div 함수 추가
From https://github.com/my-id/remote_calc
   7c86d02..2767524  main       -> origin/main
Updating 7c86d02..2767524
Fast-forward
 README.md | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
2767524 (HEAD -> main, origin/main) Create README.md
7c86d02 Feat: plus 와 div 함수 추가
```

```text
remote_calc/
├── .git/
├── math_util.py
└── README.md      ← 웹에서 만들었는데 내 PC로 내려옴
```

- `pull` 전에는 커밋 1개, 후에는 `Create README.md`가 더해져 2개이다. `Fast-forward`와 `README.md`가 보이면 성공이다.
- 로그의 `origin/main`은 **GitHub의 `main`을 내 PC가 마지막으로 확인한 위치**이다. `HEAD -> main`과 같이 붙어 있으면 둘이 같다는 뜻이다.

**③ 고치고 올리기** — `math_util.py` 맨 끝에 빈 줄 두 개를 두고 아래 함수를 붙여 저장한다.

```python
def minus(a, b):
    return a - b
```

```bash
git add math_util.py                              # 올리기
git commit -m "Feat: 두 수를 빼는 minus 함수 추가"     # 기록하기
git push                                          # GitHub에 올리기
git status                                        # 같은 상태인지 확인
```

```text
[main 5900c7b] Feat: 두 수를 빼는 minus 함수 추가
 1 file changed, 4 insertions(+)
To https://github.com/my-id/remote_calc.git
   2767524..5900c7b  main -> main
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

- `main -> main`이 보이고 `up to date with 'origin/main'`이면 성공이다. 🌐 GitHub의 커밋 수가 3으로 늘어난다.
- `2767524..5900c7b`는 GitHub의 `main`이 `2767524`에서 `5900c7b`로 옮겨졌다는 뜻이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
