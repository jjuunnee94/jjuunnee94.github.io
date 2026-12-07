---
title: "Linux - 파일에 글 쓰기와 보기 - echo, >, >>, cat"
date: 2026-12-07 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, redirection, echo, cat, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 출력을 파일로 보내기
 
- 명령은 보통 결과를 화면에 출력한다. `>`를 붙이면 화면 대신 **파일로 보낸다.** 이를 **리다이렉션**이라고 한다.
- `echo "글"`은 따옴표 안의 글자를 그대로 출력하는 명령이다. 리다이렉션과 함께 쓰면 글을 파일에 쓸 수 있다.
- `cat 파일`은 파일 내용을 화면에 보여 준다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 파일에 쓰기 (덮어쓰기) | `echo "글" > 파일` | 파일을 새로 만들고 글을 쓴다. 기존 내용은 사라진다 |
| 파일 끝에 덧붙이기 | `echo "글" >> 파일` | 기존 내용은 두고 끝에 한 줄 추가한다 |
| 내용 보기 | `cat 파일` | 파일 전체를 화면에 출력한다 |

## 2. `>`와 `>>`의 차이

- `>`는 **덮어쓰기**이다. 같은 파일에 두 번 쓰면 마지막 글만 남는다.
- `>>`는 **덧붙이기**이다. 여러 번 쓰면 줄이 차례로 쌓인다.
- ⚠️[주의] 이미 있는 중요한 파일에 `>`를 쓰면 내용이 확인 없이 사라진다.
- 파일이 없으면 `>`와 `>>` 모두 새로 만든다.

## 3. 💻 [터미널]

**① 쓰고 읽기**

```bash
echo "hello" > note.txt        # note.txt를 만들고 hello 쓰기
cat note.txt                   # 내용 보기
```

```text
hello
```

**② 덧붙이기**

```bash
echo "second line" >> note.txt # 끝에 한 줄 덧붙이기
cat note.txt                   # 내용 보기
```

```text
hello
second line
```

**③ 덮어쓰기**

```bash
echo "new" > note.txt          # > 로 다시 쓰면 기존 내용이 사라짐
cat note.txt                   # 내용 보기
```

```text
new
```

```text
sandbox/
└── note.txt      ← 내용: new
```

- 같은 파일에 쓰는 데도 `>`와 `>>` 한 글자 차이로 결과가 완전히 달라지므로 쓰기 전에 어느 쪽인지 확인한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
