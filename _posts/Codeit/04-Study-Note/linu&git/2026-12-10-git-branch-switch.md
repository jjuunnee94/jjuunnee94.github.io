---
title: "Git - 브랜치 만들고 옮기기 - git branch, git switch"
date: 2026-12-10 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, branch, switch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 브랜치란

- 커밋은 한 줄로 쌓인다. 이 기본 줄기가 **`main` 브랜치**이다.
- **브랜치**(branch)는 이 줄기에서 갈라져 나온 갈래이다. 갈래에서 쌓은 커밋은 `main`에 영향을 주지 않는다.
- 잘 돌아가는 코드는 `main`에 그대로 두고, 새 기능은 갈래에서 따로 만든 뒤 합친다.

```text
main:              ● ─ ●
                       \
feature/subtract:       ● ← 여기서 한 작업은 main에 없다
```

| 명령 | 하는 일 |
|:---:|:---:|
| `git branch` | 브랜치 목록. `*`가 붙은 것이 지금 있는 브랜치 |
| `git switch -c 이름` | 브랜치를 새로 만들고 그리로 옮긴다 |
| `git switch 이름` | 있는 브랜치로 옮긴다 |
| `git log --oneline --all` | 모든 브랜치의 커밋을 한 줄씩 본다 |

- 브랜치 이름은 보통 `종류/내용`으로 짓는다. `feature/login`, `fix/login-error`처럼 쓴다.
- `HEAD -> main`은 지금 내가 `main`에 있다는 뜻이다.

## 2. `switch`와 `checkout`

- 인터넷의 예전 자료에서는 `switch` 대신 `checkout`을 자주 본다. 하는 일은 같다.

| 요즘 | 예전 자료 |
|:---:|:---:|
| `git switch -c 이름` | `git checkout -b 이름` |
| `git switch 이름` | `git checkout 이름` |

- `checkout`은 브랜치 옮기기와 파일 되돌리기를 한 명령이 같이 해서 헷갈렸다. 그래서 브랜치 옮기기는 `switch`, 파일 되돌리기는 `restore`로 나뉘었다.

## 3. 💻 [터미널]

**① 출발 저장소 만들기** — `plus` 함수 하나를 커밋해 둔다.

```bash
cd $HOME/dc_git_lab                                 # 연습 폴더로 이동
mkdir branch_calc                                   # 새 프로젝트 폴더 만들기
cd branch_calc                                      # 그 안으로 들어가기
git init                                            # 저장소로 만들기
git add math_util.py                                # (math_util.py에 plus 함수를 저장한 뒤) 올리기
git commit -m "Feat: 두 수를 더하는 plus 함수 추가"      # 기록하기
git log --oneline                                   # 이력 보기
```

```text
Initialized empty Git repository in /Users/hong/dc_git_lab/branch_calc/.git/
[main (root-commit) cbe48b1] Feat: 두 수를 더하는 plus 함수 추가
 1 file changed, 2 insertions(+)
 create mode 100644 math_util.py
cbe48b1 (HEAD -> main) Feat: 두 수를 더하는 plus 함수 추가
```

**② 브랜치 만들고 작업하기**

```bash
git branch                        # 지금 브랜치 목록
git switch -c feature/subtract    # 새 브랜치를 만들고 옮기기
git branch                        # 별표가 옮겨 갔는지 확인
```

```text
* main
Switched to a new branch 'feature/subtract'
* feature/subtract
  main
```

- 편집기에서 `math_util.py` 맨 끝에 `minus` 함수를 붙이고 저장한다.

```python
def minus(a, b):
    return a - b
```

```bash
git add math_util.py                              # 올리기
git commit -m "Feat: 두 수를 빼는 minus 함수 추가"     # 이 브랜치에 기록하기
git switch main                                   # main으로 돌아오기
cat math_util.py                                  # main의 파일 내용 보기
```

```text
[feature/subtract 22ae12f] Feat: 두 수를 빼는 minus 함수 추가
 1 file changed, 4 insertions(+)
Switched to branch 'main'
def plus(a, b):
    return a + b
```

- `main`으로 돌아오니 `math_util.py`에 `plus`만 있다. VS Code 편집기의 내용도 `minus`가 사라진다. 브랜치를 옮기면 폴더의 파일이 그 브랜치의 모습으로 바뀐다.

**③ 모든 브랜치의 기록 보기**

```bash
git log --oneline --all   # 모든 브랜치의 커밋 보기
```

```text
22ae12f (feature/subtract) Feat: 두 수를 빼는 minus 함수 추가
cbe48b1 (HEAD -> main) Feat: 두 수를 더하는 plus 함수 추가
```

```text
cbe48b1 (main, HEAD)   plus 만 있음
   └─ 22ae12f (feature/subtract)   plus + minus
```

- `minus` 커밋은 사라지지 않고 그대로 있다. 그 옆에 `feature/subtract`라는 이름이 붙어 있을 뿐이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
