---
title: "Linux - 폴더·빈 파일 만들기 - mkdir, touch"
date: 2026-12-07 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, mkdir, touch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 만드는 명령 두 가지
 
- 터미널에서 새 폴더는 `mkdir`, 빈 파일은 `touch`로 만든다.
- `mkdir`은 **make directory**의 줄임말이다. directory는 폴더의 다른 이름이다.
- `touch`는 원래 파일의 수정 시각을 갱신하는 명령인데, **파일이 없으면 빈 파일을 새로 만든다**는 성질 때문에 빈 파일 만들기에 쓴다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 폴더 만들기 | `mkdir 이름` | 현재 폴더 안에 새 폴더를 만든다 |
| 폴더 여러 개 | `mkdir a b` | 공백으로 나누면 한 번에 여러 개 만든다 |
| 안쪽 폴더까지 한 번에 | `mkdir -p a/b/c` | 중간 폴더가 없어도 모두 만든다 |
| 빈 파일 만들기 | `touch 파일` | 내용이 없는 파일을 만든다 |

## 2. 경로로 가리키기

- 폴더 안의 파일은 `data/sample.txt`처럼 **폴더/파일** 경로로 가리킨다.
- 이름에 공백이 들어가면 명령이 두 개의 이름으로 읽으므로, 이름에는 공백 대신 `_`를 쓰는 것이 안전하다.
- 이미 있는 폴더를 `mkdir`로 다시 만들면 오류가 나고, 기존 폴더는 그대로 남는다.

## 3. 💻 [터미널]

**① 폴더 만들기**

```bash
mkdir work        # work 폴더 만들기
mkdir data docs   # data, docs 폴더를 한 번에 만들기
ls                # 목록 확인
```

```text
data  docs  work
```

**② 안쪽 폴더까지 한 번에 만들고 빈 파일 만들기**

```bash
mkdir -p project/src      # project 안에 src까지 한 번에 만들기
touch project/main.py     # 빈 파일 main.py 만들기
touch project/src/util.py # src 안에 빈 파일 util.py 만들기
```

```text
sandbox/
├── data/
├── docs/
├── work/
└── project/
    ├── main.py
    └── src/
        └── util.py
```

- `-p`가 없으면 `project`가 아직 없을 때 `mkdir project/src`는 실패한다. 안쪽 경로를 한 번에 만들 때는 `-p`를 붙인다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
