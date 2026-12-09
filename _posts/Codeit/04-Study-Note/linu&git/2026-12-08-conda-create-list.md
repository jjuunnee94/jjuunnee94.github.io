---
title: "conda - 환경 만들기와 목록 보기 - conda create, conda env list"
date: 2026-12-08 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, virtual-environment, python, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 환경 만드는 명령

- 새 환경을 만들 때는 **이름**과 **파이썬 버전**을 정한다.
- 만들기 전에 conda가 설치할 목록을 보여 주고 `Proceed ([y]/n)?`로 묻는다. `y`를 누르고 Enter를 치면 진행된다.
- 환경을 **만드는 것만으로는 켜지지 않는다.** 만든 뒤 따로 켜야 한다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 환경 만들기 | `conda create --name 이름 python=버전` | 이름과 파이썬 버전을 정해 새 환경을 만든다 |
| 환경 목록 | `conda env list` | 환경 목록을 보여 준다 (`*`는 켜진 환경) |

## 2. 알아 둘 점

- 버전 지정은 `python=3.12`처럼 `=` 하나이다.
- 환경 이름은 프로젝트를 알아볼 수 있게 짓고, 공백 없이 영문, 숫자, `_`로 쓴다.
- 만들기를 마치면 마지막에 켜는 법(`conda activate 이름`)이 안내로 나온다.
- 목록의 `*`는 **지금 켜진 환경**을 뜻한다. 환경을 만들어도 `*`는 `base` 옆에 그대로 있다.

## 3. 💻 [터미널]

**① 환경 만들기**

```bash
conda create --name lab_py python=3.12   # lab_py 라는 이름으로 파이썬 3.12 환경 만들기
```

```text
## Package Plan ##

  environment location: /Users/hong/miniconda3/envs/lab_py

  added / updated specs:
    - python=3.12

The following NEW packages will be INSTALLED:
  ...
  python    pkgs/main/linux-64::python-3.12.16-hcd0331c_0
  ...

Proceed ([y]/n)? y

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate lab_py
```

- 설치 목록은 실제로는 더 길게 나온다. `Proceed ([y]/n)?`에서 `y`를 입력한다.

**② 목록에서 확인**

```bash
conda env list   # 새 환경이 생겼는지 확인
```

```text
# conda environments:
#
base                  *  /Users/hong/miniconda3
lab_py                    /Users/hong/miniconda3/envs/lab_py
```

```text
miniconda3/
└── envs/
    └── lab_py/      ← 새로 생긴 환경 (* 는 아직 base 옆)
```

- `lab_py` 줄이 생겼고 `*`가 아직 `base` 옆에 있으면 성공이다. 같은 방법으로 `py_study` 같은 환경을 더 만들 수 있다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
