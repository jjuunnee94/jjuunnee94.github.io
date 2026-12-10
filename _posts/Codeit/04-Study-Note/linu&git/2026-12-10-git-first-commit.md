---
title: "Git - 첫 커밋 - git add, git commit, git log"
date: 2026-12-10 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, add, commit, log, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 커밋하는 순서

- **커밋**(commit)은 지금 스테이징 영역에 올려 둔 변경을 하나의 기록으로 저장하는 일이다.
- 순서는 ① 파일 만들기 → ② `git add`로 스테이징에 올리기 → ③ `git commit`으로 기록하기 → ④ `git log`로 확인하기이다.

| 명령 | 하는 일 |
|:---:|:---:|
| `git add 파일` | 그 파일을 스테이징 영역에 올린다 |
| `git commit -m "메시지"` | 올린 것을 메시지와 함께 기록한다 |
| `git log` | 기록을 최근 것부터 보여 준다 |

## 2. 파일 상태가 바뀌는 모습

| 단계 | `git status`에 보이는 말 | 뜻 |
|:---:|:---:|:---:|
| 파일을 만든 직후 | **Untracked files** | Git이 아직 기록하지 않는 파일 |
| `git add` 뒤 | **Changes to be committed** | 스테이징 영역에 올라간 상태 |
| `git commit` 뒤 | (목록에서 사라짐) | 저장소에 기록됨 |

- `git commit`의 `-m`은 message(메시지)의 줄임말이다.
- `git add`처럼 아무것도 출력하지 않는 명령도 성공한 것이다.
- `git log` 화면이 길어서 끝에 `:`가 보이고 멈추면 `q`를 눌러 빠져나온다.

## 3. 💻 [터미널]

**① 파일 만들기** — 편집기에서 `math_util.py`를 만들고 아래 내용을 저장한다.

```python
def plus(a, b):
    return a + b
```

```text
math_util/
├── .git/
└── math_util.py      ← 새로 만든 파일
```

**② 상태 확인 → 올리기 → 다시 확인**

```bash
git status                # 새 파일이 보이는지 확인
git add math_util.py      # 스테이징 영역에 올리기
git status                # 올라갔는지 확인
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	math_util.py

nothing added to commit but untracked files present (use "git add" to track)
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   math_util.py
```

**③ 커밋하고 기록 보기**

```bash
git commit -m "Feat: 두 수를 더하는 plus 함수 추가"   # 기록하기
git log                                                 # 기록 보기
```

```text
[main (root-commit) 01ae5ea] Feat: 두 수를 더하는 plus 함수 추가
 1 file changed, 2 insertions(+)
 create mode 100644 math_util.py
commit 01ae5ea04c2917bf3fd9ceda9cb2b7cdbd20948b
Author: 홍길동 <hong@example.com>
Date:   Thu Jan 1 09:10:00 2026 +0900

    Feat: 두 수를 더하는 plus 함수 추가
```

- `root-commit`은 이 저장소의 첫 커밋이라는 뜻이다. 해시(`01ae5ea...`)와 날짜는 사람마다 다르다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
