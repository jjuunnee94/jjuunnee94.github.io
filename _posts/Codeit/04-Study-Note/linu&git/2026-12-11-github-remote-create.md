---
title: "GitHub - 원격 저장소 만들고 연결하기 - gh repo create, git remote add origin"
date: 2026-12-11 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, remote, origin, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 원격 저장소

- 지금까지의 저장소는 모두 내 컴퓨터 안에만 있었다. **원격 저장소**는 인터넷 너머 서버(GitHub)에 두는 저장소이다.
- 컴퓨터가 고장 나도 기록이 남고(**백업**), 다른 사람과 나눌 수 있다(**공유**).
- 순서는 세 단계이다.
  1. GitHub에 **빈** 저장소를 만든다 (README도 넣지 않는다)
  2. 내 저장소에 그 주소를 `origin`이라는 이름으로 연결한다
  3. `git push`로 올린다
- 빈 저장소로 만드는 이유는 GitHub에 이미 커밋이 있으면 내 커밋과 서로 모르는 사이라 처음 올릴 때 거부되기 때문이다.

| 명령 | 하는 일 |
|:---:|:---:|
| `gh repo create 이름 --public` | 내 GitHub 계정에 빈 저장소를 만든다 |
| `git remote add origin 주소` | 원격 주소를 `origin`이라는 이름으로 연결한다 |
| `git remote -v` | 연결된 원격 주소를 본다 |

- `origin`은 원격 저장소에 붙이는 **기본 별명**이다. 긴 주소 대신 별명으로 부른다.
- `--public`은 누구나 볼 수 있는 저장소이고, 비공개로 만들려면 `--private`을 쓴다.
- 🌐 웹에서 만들 수도 있다. GitHub 오른쪽 위 **+ → New repository**에서 이름을 쓰고, **Add a README file은 체크하지 않고** **Create repository**를 누른다.

## 2. 💻 [터미널]

**① 로그인 확인**

```bash
gh auth status   # GitHub 로그인 상태 확인
```

```text
github.com
  ✓ Logged in to github.com account my-id (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

- `You are not logged into any GitHub hosts`가 나오면 `gh auth login`과 `gh auth setup-git`을 먼저 한다.

**② 올릴 저장소 만들기** — 함수 두 개를 커밋해 둔다.

```bash
cd $HOME/dc_git_lab   # 연습 폴더로 이동
mkdir remote_calc     # 새 프로젝트 폴더 만들기
cd remote_calc        # 그 안으로 들어가기
git init              # 저장소로 만들기
```

- 편집기에서 `math_util.py`를 만들고 아래 내용을 저장한다.

```python
def plus(a, b):
    return a + b


def div(a, b):
    return a / b
```

```bash
git add math_util.py                        # 올리기
git commit -m "Feat: plus 와 div 함수 추가"     # 기록하기
git log --oneline                           # 이력 보기
```

```text
[main (root-commit) 7c86d02] Feat: plus 와 div 함수 추가
 1 file changed, 6 insertions(+)
 create mode 100644 math_util.py
7c86d02 (HEAD -> main) Feat: plus 와 div 함수 추가
```

**③ GitHub에 빈 저장소 만들기**

```bash
gh repo create remote_calc --public   # 내 계정에 빈 저장소 만들기
```

```text
✓ Created repository my-id/remote_calc on github.com
  https://github.com/my-id/remote_calc
```

**④ 주소 연결하기**

```bash
git remote add origin https://github.com/my-id/remote_calc.git   # origin으로 연결
git remote -v                                                    # 연결 확인
```

```text
origin	https://github.com/my-id/remote_calc.git (fetch)
origin	https://github.com/my-id/remote_calc.git (push)
```

```text
내 PC: remote_calc/ ──origin──▶ GitHub: my-id/remote_calc (아직 비어 있음)
```

- `origin` 줄이 두 개(fetch, push) 보이면 연결 성공이다. 주소의 `my-id`는 내 아이디여야 한다.
- `fetch`는 받아 올 주소, `push`는 올릴 주소이다. 보통 둘이 같다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
