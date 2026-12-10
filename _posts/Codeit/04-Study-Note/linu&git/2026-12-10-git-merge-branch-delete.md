---
title: "Git - 브랜치 합치기 - git merge, Fast-forward, git branch -d"
date: 2026-12-10 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, merge, fast-forward, branch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 머지

- 갈래에서 끝낸 작업을 `main`에 합치는 것이 **머지**(merge)이다.
- **받아들일 쪽**(`main`)에 먼저 가 있고, 합쳐 올 브랜치 이름을 쓴다. 순서를 바꿔 갈래에서 `git merge main`을 하면 반대 방향으로 합쳐진다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git merge 브랜치` | 그 브랜치의 작업을 지금 브랜치로 합친다 |
| `git branch -d 브랜치` | 다 합친 브랜치를 지운다 (커밋은 남는다) |

## 2. 합쳐지는 두 가지 모양

| 상황 | 결과 | 출력 |
|:---:|:---:|:---:|
| `main`이 갈라진 뒤로 **그대로**이다 | `main`이 갈래 끝으로 앞으로 당겨진다. 새 커밋이 생기지 않는다 | `Fast-forward` |
| `main`에도 **새 커밋이 생겼다** | 두 줄기를 잇는 **머지 커밋**이 하나 생긴다 | `Merge made by the 'ort' strategy.` |

```text
Fast-forward                      머지 커밋
main ● ─ ● ─ ●  (앞으로 당김)      main ● ─ ● ───── ◆ (머지 커밋)
          └ 갈래                              └ ● ─ ┘
```

- `git branch -d`는 **이미 합쳐진** 브랜치만 지운다. 합치지 않은 브랜치는 안전장치로 막힌다.
- 머지 커밋이 생길 때 메시지 편집기가 열리면 저장 후 닫는다. `git merge --no-edit 브랜치`로 바로 합칠 수도 있다.

## 3. 💻 [터미널]

**① 시작 상태** — `main`에는 `plus`만 있고, 브랜치 두 개가 갈라져 있다.

```text
main:                  ● cbe48b1  plus
├─ feature/subtract:   ● 22ae12f  minus 추가
└─ feature/readme:     ● 1b34ed7  README.md 추가
```

**② Fast-forward로 합치기**

```bash
git branch                      # main에 있는지 확인
git merge feature/subtract      # subtract 브랜치를 main에 합치기
cat math_util.py                # 합쳐진 파일 보기
```

```text
  feature/readme
  feature/subtract
* main
Updating cbe48b1..22ae12f
Fast-forward
 math_util.py | 4 ++++
 1 file changed, 4 insertions(+)
def plus(a, b):
    return a + b


def minus(a, b):
    return a - b
```

**③ 합친 브랜치 지우기**

```bash
git branch -d feature/subtract   # 합친 브랜치 지우기
git branch                       # 목록 확인
```

```text
Deleted branch feature/subtract (was 22ae12f).
  feature/readme
* main
```

**④ 머지 커밋으로 합치기** — `main`이 앞으로 나갔으니 `feature/readme`는 머지 커밋이 생긴다.

```bash
git merge --no-edit feature/readme   # readme 브랜치 합치기 (메시지 편집기 없이)
git branch -d feature/readme         # 합친 브랜치 지우기
git branch                           # 브랜치 목록
git log --oneline                    # 이력 보기
```

```text
Merge made by the 'ort' strategy.
 README.md | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
Deleted branch feature/readme (was 1b34ed7).
* main
c1a9761 (HEAD -> main) Merge branch 'feature/readme'
1b34ed7 Docs: README 추가
22ae12f Feat: 두 수를 빼는 minus 함수 추가
cbe48b1 Feat: 두 수를 더하는 plus 함수 추가
```

```text
branch_calc/
├── .git/
├── math_util.py      ← plus, minus
└── README.md         ← 합쳐져서 다시 보임
```

- 브랜치는 `main` 하나만 남고, 로그 맨 위에 `Merge branch 'feature/readme'`가 보이면 성공이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
