---
title: "Linux - 환경 변수 - export, echo $이름, 파이썬에서 읽기"
date: 2026-12-08 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, environment-variable, export, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 환경 변수란

- **환경 변수**는 터미널(운영체제)이 기억해 두는 **이름과 값의 쌍**이다. 예를 들어 `PATH`는 프로그램을 찾는 폴더 목록을 값으로 가진 환경 변수이다.
- 프로그램이 실행될 때 환경 변수를 읽어 설정으로 쓴다. API 키나 파일 경로처럼 코드에 직접 적고 싶지 않은 값을 넘길 때 자주 쓴다.
- 환경 변수는 **그 터미널 창에서만** 살아 있다. 창을 닫거나 새 창을 열면 사라진다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 환경 변수 만들기 | `export 이름=값` | 이름에 값을 넣어 이 창에서 쓸 수 있게 한다 |
| 환경 변수 보기 | `echo $이름` | 이름에 든 값을 출력한다 |
| 파이썬에서 읽기 | `os.environ.get('이름')` | 값을 읽고, 없으면 `None`을 돌려준다 |
| 파이썬에서 반드시 읽기 | `os.environ['이름']` | 없으면 `KeyError`가 난다 |

## 2. 쓸 때 알아 둘 점

- `export 이름=값`에서 **`=` 양옆에 공백이 없어야** 한다.
- 값을 읽을 때는 이름 앞에 `$`를 붙인다. 만들 때는 `$`가 없고, 읽을 때만 `$`가 있다.
- `export`로 만들어야 이 터미널에서 실행하는 **다른 프로그램(파이썬)**도 값을 볼 수 있다.
- 파이썬이 `None`을 출력하면 변수가 만들어지지 않았거나 다른 창에서 만든 것이다.

## 3. 💻 [터미널]

**① 만들고 보기**

```bash
export APP_MSG=hi   # 환경 변수 APP_MSG 에 hi 넣기
echo $APP_MSG       # 값 출력
```

```text
hi
```

**② 파이썬에서 읽기**

```bash
python -c "import os; print(os.environ.get('APP_MSG'))"   # 파이썬이 환경 변수 읽기
```

```text
hi
```

**③ 파이썬이 읽은 값을 파일로 저장**

```bash
export USER_NICK=minji   # 내 이름을 환경 변수로 만들기
python -c "import os; open('name.txt', 'w', encoding='utf-8').write(os.environ['USER_NICK'])"   # 값을 name.txt 에 쓰기
cat name.txt             # 저장된 값 보기
```

```text
minji
```

```text
sandbox/
└── name.txt      ← 내용: minji
```

- `KeyError: 'USER_NICK'`이 나오면 같은 터미널 창에서 `export`를 했는지 확인한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
