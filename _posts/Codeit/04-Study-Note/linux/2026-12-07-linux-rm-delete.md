---
title: "Linux - 파일·폴더 지우기 - rm, rmdir, rm -r"
date: 2026-12-07 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 지우기 명령은 휴지통이 없다
 
- 터미널에서 지운 파일은 **휴지통으로 가지 않고 바로 사라진다.** 되돌리는 기본 방법이 없다.
- 그래서 지우기 전에 `pwd`로 지금 위치를, `ls`로 지울 대상을 먼저 확인하는 습관이 필요하다.
- 지우는 대상이 **파일이냐 폴더냐**, 폴더가 **비었냐 아니냐**에 따라 명령이 다르다.

| 지울 대상 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 파일 | `rm 파일` | 파일을 지운다 |
| 비어 있는 폴더 | `rmdir 폴더` | 안에 아무것도 없을 때만 폴더를 지운다 |
| 내용이 든 폴더 | `rm -r 폴더` | 폴더와 그 안의 모든 것을 통째로 지운다 |
| 지우기 전 확인 | `rm -i 파일` | 지울지 `y`/`n`으로 한 번 물어본다 |

- `-r`은 **재귀(recursive)**의 약자로, 폴더 안의 폴더까지 차례로 들어가 지운다는 뜻이다.
- `rmdir`은 안전장치 역할을 한다. 폴더 안에 파일이 남아 있으면 지우지 않고 오류를 낸다.

## 2. 안전하게 쓰는 순서

| 단계 | 할 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 지금 위치 확인 | `pwd` |
| 2 | 지울 대상이 맞는지 확인 | `ls` |
| 3 | 지우기 | `rm`, `rmdir`, `rm -r` |
| 4 | 지워졌는지 확인 | `ls` |

- ⚠️[주의] `rm -r`은 확인 없이 통째로 지우므로, 폴더 이름의 오타나 위치 착오가 곧바로 사고가 된다.

## 3. 💻 [터미널]

**① 연습 폴더와 파일 만들기**

```bash
mkdir trash_lab        # 연습용 폴더 만들기
cd trash_lab           # 연습용 폴더 안으로 들어가기
echo "a" > a.txt       # a.txt 파일 만들기
mkdir box              # box 폴더 만들기
echo "b" > box/b.txt   # box 폴더 안에 b.txt 만들기
```

```text
trash_lab/
├── a.txt
└── box/
    └── b.txt
```

**② 파일 지우기: `rm`**

```bash
rm a.txt               # 파일 a.txt 지우기
```

```text
trash_lab/
└── box/
    └── b.txt
```

**③ 내용이 든 폴더에 `rmdir` 쓰기 (실패가 정상)**

```bash
rmdir box              # 안에 b.txt가 있어서 지워지지 않음
```

```text
rmdir: failed to remove 'box': Directory not empty
```

```text
trash_lab/
└── box/
    └── b.txt
```

**④ 폴더 통째로 지우기: `rm -r`**

```bash
rm -r box              # box 폴더를 안의 b.txt까지 통째로 지우기
```

```text
trash_lab/
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
