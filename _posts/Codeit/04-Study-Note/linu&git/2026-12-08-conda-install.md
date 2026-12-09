---
title: "conda - 패키지 설치와 확인 - conda install, conda list"
date: 2026-12-08 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, package, install, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 패키지는 환경을 켠 상태에서

- **패키지**는 남이 만들어 둔 파이썬 도구 모음(numpy, pandas 등)이다.
- 패키지는 **환경을 켠 상태에서** 설치해야 그 환경에 깔린다. base가 켜진 채로 설치하면 base에 깔리므로 주의한다.
- conda로 설치하면 패키지끼리의 버전을 맞춰 함께 설치해 준다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 가장 새 버전 설치 | `conda install 패키지` | 가장 새 버전을 깐다 |
| 버전 지정 설치 | `conda install 패키지=버전` | 버전을 정해 깐다 (`=` 하나) |
| 설치 확인 | `conda list 패키지` | 환경에 그 패키지가 있는지 본다 |
| 사용 확인 | `python -c "import 이름"` | 파이썬에서 실제로 불러지는지 본다 |

## 2. 설치를 확인하는 두 가지 방법

- **목록**으로 본다: `conda list`에 패키지와 버전이 보이는지 확인한다.
- **import**로 본다: 파이썬에서 실제로 불러 보고 `__version__`을 출력한다. 목록과 import 결과가 같은 버전이어야 한다.
- 처음 설치할 때는 `Solving environment`가 한 번 더 나올 수 있다. conda가 알맞은 버전 조합을 찾는 과정이므로 기다리면 된다.

## 3. 💻 [터미널]

**① 실습 환경 만들고 켜기**

```bash
conda create --name pack_env python=3.12   # 실습용 환경 만들기 (Proceed 에 y)
conda activate pack_env                    # 환경 켜기
```

```text
(pack_env) $
```

**② 버전을 정해 설치하기**

```bash
conda install numpy=1.26.4   # numpy 1.26.4 설치 (Proceed 에 y)
```

```text
The following NEW packages will be INSTALLED:
  ...
  numpy              pkgs/main/linux-64::numpy-1.26.4-py312h64c44e4_1
  numpy-base         pkgs/main/linux-64::numpy-base-1.26.4-py312he1678cf_1
  ...
Executing transaction: done
```

**③ 두 가지로 확인하기**

```bash
conda list numpy                                            # 목록에서 확인
python -c "import numpy; print(numpy.__version__)"          # import 해서 버전 확인
```

```text
# Name                    Version                   Build  Channel
numpy                     1.26.4          py312h64c44e4_1
numpy-base                1.26.4          py312he1678cf_1
1.26.4
```

```text
envs/pack_env/
└── lib/python3.12/site-packages/
    └── numpy/      ← 이 환경에만 설치됨
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
