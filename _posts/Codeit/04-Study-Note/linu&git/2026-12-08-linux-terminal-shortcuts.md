---
title: "Linux - 터미널 단축키와 기록 - Tab, Ctrl+C, history, clear"
date: 2026-12-08 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, shortcut, history, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 터미널을 편하게 쓰는 방법

- 터미널은 입력할 글자가 많아서 오타가 잦다. 자동 완성, 이전 명령 불러오기, 멈추기 같은 기능을 익히면 훨씬 빠르고 정확해진다.

| 하는 일 | 입력 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 이름 자동 완성 | `Tab` | 입력하던 이름을 이어서 채워 준다 |
| 이전 명령 다시 | `↑` 키 | 이미 친 명령을 하나씩 불러온다 |
| 지난 명령 목록 | `history` | 지금까지 친 명령을 번호와 함께 보여 준다 |
| 화면 지우기 | `clear` 또는 `Ctrl+L` | 화면을 비운다 (파일은 그대로) |
| 실행 중인 명령 멈추기 | `Ctrl+C` | 오래 걸리거나 멈추지 않는 명령을 중단한다 |
| 긴 출력 화면에서 나가기 | `q` | 페이저(한 화면씩 보여 주는 화면)를 종료한다 |

## 2. 하나씩 이해하기

- **Tab 자동 완성**: `cat gre`까지 치고 `Tab`을 누르면 `cat greeting.txt`처럼 채워진다. 후보가 여러 개이면 `Tab`을 두 번 눌러 목록을 본다. 경로 오타가 거의 사라진다.
- **↑ 키**: 긴 명령을 다시 칠 필요 없이 불러와 조금만 고쳐 쓸 수 있다.
- **Ctrl+C**: 명령을 **취소**하는 단축키이다. 복사 단축키가 아니라는 점에 주의한다. 파이썬에서는 `KeyboardInterrupt`로 표시된다.
- `clear`는 화면만 지울 뿐 기록이나 파일은 지우지 않는다.

## 3. 💻 [터미널]

**① 오래 걸리는 명령을 Ctrl+C로 멈추기**

```bash
python -c "import time; [print(i) or time.sleep(1) for i in range(100)]"   # 100초 동안 1초마다 숫자 출력
```

```text
0
1
2
^CTraceback (most recent call last):
  ...
KeyboardInterrupt
```

- 숫자가 몇 개 나온 뒤 `Ctrl+C`를 누르면 `KeyboardInterrupt`가 보이고 프롬프트가 돌아온다.

**② 지난 명령 보고 화면 지우기**

```bash
history   # 지금까지 친 명령 목록 보기
clear     # 화면 지우기
```

```text
  1  cd $HOME
  2  mkdir sandbox
  3  cd sandbox
  ...
```

- `clear` 뒤에는 화면이 비워지고, 프롬프트만 맨 위에 남는다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
