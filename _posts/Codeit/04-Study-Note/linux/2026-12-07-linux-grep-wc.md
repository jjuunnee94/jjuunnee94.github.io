---
title: "Linux - 글자 찾기와 줄 수 세기 - grep, wc"
date: 2026-12-07 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, grep, wc, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 파일 안에서 찾기
 
- `grep 글자 파일`은 파일에서 **그 글자가 들어 있는 줄만** 골라 보여 준다. 긴 로그 파일에서 오류만 찾을 때 유용하다.
- 글자가 없는 줄은 출력되지 않고, 하나도 없으면 아무것도 출력되지 않는다.
- `wc -l 파일`은 파일의 **줄 수**를 센다. `wc`는 word count의 줄임말이고 `-l`은 line(줄)을 뜻한다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 글자 찾기 | `grep 글자 파일` | 글자가 든 줄만 출력한다 |
| 대소문자 무시 | `grep -i 글자 파일` | ERROR, error를 모두 찾는다 |
| 줄 번호 같이 | `grep -n 글자 파일` | 찾은 줄의 번호도 보여 준다 |
| 줄 수 세기 | `wc -l 파일` | 파일이 몇 줄인지 센다 |

## 2. 찾은 결과를 파일로 저장

- `>`와 함께 쓰면 "찾은 결과만 파일로 저장"을 한 줄로 할 수 있다. 예: `grep ERROR log.txt > errors.txt`
- `grep`은 기본적으로 대소문자를 구분한다. `ERROR`로 찾으면 `error`는 찾지 못한다.

## 3. 💻 [터미널]

**① 로그 파일 만들기 (OK와 ERROR가 번갈아 6줄)**

```bash
python -c "for i in range(6): print('ERROR' if i % 2 else 'OK', i)" > log.txt   # 파이썬으로 6줄짜리 로그 만들기
cat log.txt                                                                      # 내용 보기
```

```text
OK 0
ERROR 1
OK 2
ERROR 3
OK 4
ERROR 5
```

**② ERROR 줄만 골라 저장하기**

```bash
grep ERROR log.txt > errors.txt   # ERROR가 있는 줄만 errors.txt에 저장
cat errors.txt                    # 저장된 내용 보기
wc -l errors.txt                  # 저장된 줄 수 세기
```

```text
ERROR 1
ERROR 3
ERROR 5
3 errors.txt
```

```text
sandbox/
├── log.txt       ← 6줄
└── errors.txt    ← 3줄 (ERROR 줄만)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
