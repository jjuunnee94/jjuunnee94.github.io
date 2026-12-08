---
title: "conda - 가상 환경 관리 도구 개념과 base 환경"
date: 2026-12-08 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, miniconda, virtual-environment, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. conda가 하는 일

- **conda**는 Miniconda를 설치하면 함께 생기는 명령이다. 하나로 세 가지 일을 한다.
  1. **파이썬 자체**를 설치한다 (환경마다 다른 버전도 가능).
  2. **가상 환경**을 만들고 켜고 끈다.
  3. 그 환경에 **패키지를 깔고 관리**한다.
- 모든 작업은 터미널에서 명령으로 한다. Windows에서는 **Anaconda Prompt**를 연다.

| 용어 | 뜻 |
|:---:|:---:|
| Miniconda | conda 와 파이썬만 담은 가벼운 설치 프로그램 |
| conda | 환경과 패키지를 관리하는 명령 |
| 환경 | 파이썬과 패키지가 담긴 독립된 공간 |
| 활성화(activate) | 환경을 켜는 것 |

## 2. base 환경

- Miniconda를 깔면 기본 환경 **base**가 함께 만들어지고 처음부터 켜져 있다. 프롬프트 맨 앞의 `(base)`가 그 표시이다.
- base는 conda 자신이 쓰는 환경이다. **프로젝트 패키지는 base에 깔지 않고**, 프로젝트마다 새 환경을 만들어 깐다.
- 환경 이름이 프롬프트 앞 괄호에 표시되므로, 지금 어느 환경에 있는지 항상 눈으로 확인할 수 있다.

## 3. 환경이 어디에 저장되나

- 환경은 conda 설치 폴더 아래 `envs/` 폴더에 환경 이름대로 하나씩 만들어진다.
- 환경을 켜면 `python`과 `pip`가 **그 환경 폴더 안의 것**으로 연결된다. 그래서 환경마다 파이썬 버전과 패키지가 다를 수 있다.

## 4. 💻 [터미널]

**① 지금 있는 환경 보기**

```bash
conda env list   # 환경 목록 보기 (* 는 지금 켜진 환경)
```

```text
# conda environments:
#
base                  *  /Users/hong/miniconda3
```

- `base` 한 줄만 있고 옆에 `*`가 있으면 아직 새 환경을 만들지 않은 상태이다.

```text
miniconda3/
├── bin/
│   └── python        ← base 환경의 파이썬
└── envs/             ← 새로 만드는 환경이 여기에 하나씩 생김
```

- 버전 숫자와 경로, 사용자 이름은 사람마다 다르게 나온다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
