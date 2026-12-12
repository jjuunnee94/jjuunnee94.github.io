---
title: "Git - git log 읽는 법 - 해시, HEAD, origin/main, --graph"
date: 2026-12-12 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, log, head, graph, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 한 줄 읽기

- `git log --oneline`은 커밋 하나를 한 줄로 보여 준다. 줄 하나는 **해시 · 괄호 안 이름표 · 메시지** 세 부분이다.

```text
631f485 (HEAD -> main, origin/main) Feat: minus
```

| 부분 | 뜻 |
|:---:|:---:|
| `631f485` | 커밋의 **해시**. 커밋마다 붙는 고유한 번호(앞 7자리)이다. `git revert`처럼 커밋을 가리킬 때 쓴다 |
| `HEAD -> main` | **지금 내가 있는 곳**. `main` 브랜치의 이 커밋에 있다는 뜻이다 |
| `origin/main` | 내 PC가 마지막으로 확인한 **GitHub의 `main`** 위치이다 |
| `Feat: minus` | 커밋 메시지 |

- 이름표가 한 커밋에 같이 붙어 있으면(`HEAD -> main, origin/main`) 내 `main`과 GitHub의 `main`이 **같은 곳**이라는 뜻이다. 이름표가 갈라져 있으면 차이가 있다.
- 로그 화면이 길어서 끝에 `:`가 보이고 멈추면 `q`를 눌러 나온다.

## 2. 자주 쓰는 옵션과 위치 표현

| 명령 | 보여 주는 것 |
|:---:|:---:|
| `git log` | 작성자, 날짜까지 포함한 전체 모양 |
| `git log --oneline` | 한 줄씩 짧게 |
| `git log --oneline -3` | 최근 3개만 |
| `git log --oneline --graph` | 갈래를 선으로 그려서 |
| `git log --oneline --graph --all` | 모든 브랜치까지 |
| `git show --stat --oneline 커밋` | 그 커밋에서 어떤 파일이 바뀌었는지 |

| 표현 | 뜻 |
|:---:|:---:|
| `HEAD` | 지금 가장 최근 커밋 |
| `HEAD~1` | 그 바로 앞 커밋 |
| `HEAD~2` | 앞앞 커밋 |

## 3. `--graph` 그림 읽기

| 모양 | 뜻 |
|:---:|:---:|
| `*` | 커밋 하나 |
| `\|\` | 여기서 두 갈래로 **갈라진다** |
| `\|/` | 두 갈래가 **다시 만난다** (머지) |
| 한 줄로 이어진 `*` | 갈라지지 않은 직선 이력 |

## 4. 💻 [터미널]

**① 올리기 전과 후의 이름표**

```bash
git log --oneline   # 커밋은 했지만 아직 push하지 않았을 때
```

```text
631f485 (HEAD -> main) Feat: minus
6494420 (origin/main) Feat: plus
```

- `HEAD`는 `minus`에 있는데 `origin/main`은 아직 `plus`에 있다. GitHub보다 한 커밋 앞서 있다는 뜻이다.

```bash
git push            # GitHub에 올리기
git log --oneline   # 다시 보기
```

```text
631f485 (HEAD -> main, origin/main) Feat: minus
6494420 Feat: plus
```

- 두 이름표가 한 커밋에 같이 붙었다. 이제 내 `main`과 GitHub의 `main`이 같다.

**② 위치 표현으로 커밋 가리키기**

```bash
git log --oneline -1                 # 가장 최근 커밋 하나만
git show --stat --oneline HEAD~1     # 바로 앞 커밋에서 바뀐 파일 보기
```

```text
631f485 (HEAD -> main, origin/main) Feat: minus
6494420 Feat: plus
 math_util.py | 2 ++
 1 file changed, 2 insertions(+)
```

- 첫 줄은 `-1`로 보인 가장 최근 커밋이고, 아래 세 줄은 `HEAD~1`(`plus` 커밋)의 변경 요약이다. 해시는 사람마다 다르다.

**③ 갈래가 있는 이력**

```bash
git log --oneline --graph --all   # 모든 브랜치를 그림으로 보기
```

```text
* 87dcf60 (HEAD -> main) Feat: times
| * 16cc183 (origin/main) Docs: README
|/  
* 631f485 Feat: minus
* 6494420 Feat: plus
```

```text
이력의 모양
631f485 minus ─┬─ 87dcf60 times   (내 PC의 main)
               └─ 16cc183 README  (GitHub의 main)
```

- `minus` 커밋에서 갈라져 내 PC에는 `times`, GitHub에는 `README`가 생긴 모습이다. 이럴 때 `git pull`로 받아 합친다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
