---
title: "conda와 pip 비교 - 언제 무엇을 쓰고 어떤 순서로 섞을까"
date: 2026-12-09 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, pip, package-manager, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 둘의 차이

- conda와 pip는 둘 다 패키지를 깔지만 **다루는 범위**가 다르다.

| | conda | pip |
|:---:|:---:|:---:|
| 받는 곳 | Anaconda 저장소 | PyPI (Python Package Index) |
| 다루는 것 | 파이썬 패키지 + C 같은 다른 언어 라이브러리, 파이썬 자체 | 파이썬 패키지만 |
| 의존성 | 패키지끼리의 버전을 맞춰서 함께 깐다 | 파이썬 패키지 의존성만 본다. 버전이 겹치면 충돌할 수 있다 |
| 패키지 수 | 상대적으로 적고 업데이트가 느리다 | 많고, 새 라이브러리가 가장 먼저 올라온다 |
| 버전 지정 | `패키지=버전` | `패키지==버전` |

## 2. 고르는 법

| 상황 | 추천 |
|:---:|:---:|
| numpy, pandas, scikit-learn 같이 널리 쓰는 라이브러리 | **conda** |
| 패키지 관리가 아직 낯설어서 안전하게 가고 싶다 | **conda** |
| PyPI 에만 있는 라이브러리 | **pip** |
| 가장 최신 버전이 꼭 필요하다 | **pip** |

## 3. 섞어 쓸 때의 순서

- conda로 깔 수 있는 것을 **먼저** conda로 모두 깔고, 남는 것만 **나중에** pip로 깐다.
- ⚠️[주의] pip로 깐 뒤에 conda로 다시 이것저것 깔면 conda가 **pip가 깐 것을 모르고** 덮어써서 환경이 꼬일 수 있다.
- 한 환경에서 같은 패키지를 두 도구로 중복해서 깔지 않는다.
- 삭제는 **깐 도구로** 한다.

## 4. 예: 네 개를 깔아야 할 때

- `pandas`, `scikit-learn`, `matplotlib`은 conda에도 있고, `streamlit-extras`는 PyPI에만 있다고 하자.
- conda로 깔 수 있는 세 개를 먼저 깔고, PyPI에만 있는 하나를 마지막에 pip로 깐다.

## 5. 💻 [터미널]

**① 올바른 순서**

```bash
conda install pandas scikit-learn matplotlib   # 1단계: conda 로 깔 수 있는 것을 먼저 모두 설치
pip install streamlit-extras                   # 2단계: conda 에 없는 것만 나중에 pip 로 설치
```

```text
설치 순서
1단계 conda ──▶ pandas, scikit-learn, matplotlib
2단계 pip   ──▶ streamlit-extras (PyPI 에만 있음)
```

**② 꼬이기 쉬운 순서 (피해야 함)**

```bash
pip install pandas scikit-learn   # pip 로 먼저 설치
pip install streamlit             # pip 로 추가 설치
conda install pandas matplotlib   # 그 뒤에 conda 로 설치하면 pip 가 깐 것을 덮어쓸 수 있음
```

```text
순서가 꼬인 경우
pip ──▶ pandas, scikit-learn, streamlit
conda ──▶ pandas(중복), matplotlib   ← pip 가 깐 pandas 를 conda 가 모르고 덮어쓸 수 있음
```

- 이런 환경은 처음부터 다시 만들고, **conda 먼저, pip 나중** 순서로 설치하는 것이 안전하다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
