---
title: "conda - 환경 켜고 끄기와 격리 확인 - activate, deactivate"
date: 2026-12-08 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, activate, deactivate, virtual-environment, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 환경 켜고 끄기

- 환경을 켜는 것을 **활성화(activate)**라고 한다. 켜면 프롬프트 맨 앞 괄호가 환경 이름으로 바뀌고, 그때부터 `python`과 `pip`는 **그 환경 안의 것**이 실행된다.
- 끄면 이전 환경(보통 base)으로 돌아간다.

| 명령 | 하는 일 |
|:---:|:---:|
| `conda activate 환경이름` | 환경을 켠다 |
| `conda deactivate` | 지금 환경을 끄고 이전(base)으로 돌아간다 |
| `python --version` | 지금 쓰는 파이썬 버전을 본다 |
| `which python` | 지금 쓰는 파이썬이 어느 폴더에 있는지 본다 (Windows는 `where python`) |

- 켜진 환경에서 바로 다른 환경을 `activate`해도 되고, 그러면 그 환경으로 옮겨 간다.

## 2. 격리되어 있다는 것

- 옛 프로젝트는 파이썬 3.11, 새 프로젝트는 3.12가 필요하다고 하자. 환경을 나누면 두 버전이 **한 PC에서 서로 영향 없이** 같이 산다.
- 환경을 켠 뒤 `python --version`과 `which python`으로 지금 어느 환경의 파이썬을 쓰는지 확인하는 습관이 필요하다.

| 환경 | 파이썬 버전 | 파이썬 위치 |
|:---:|:---:|:---:|
| `py311_old` | 3.11 | `envs/py311_old/bin/python` |
| `lab_py` | 3.12 | `envs/lab_py/bin/python` |
| base | (설치 시 버전) | `miniconda3/bin/python` |

## 3. 💻 [터미널]

**① 켜고 확인하기**

```bash
conda activate lab_py   # lab_py 환경 켜기
python --version        # 파이썬 버전 확인
which python            # 파이썬 위치 확인
```

```text
(lab_py) $ python --version
Python 3.12.16
(lab_py) $ which python
/Users/hong/miniconda3/envs/lab_py/bin/python
```

- 줄 앞이 `(lab_py)`로 바뀌고, 파이썬 경로가 `envs/lab_py` 안이면 성공이다.

**② 환경을 바꿔 가며 버전 비교하기**

```bash
conda activate py311_old   # 3.11 환경 켜기
python --version           # 버전 확인
conda activate lab_py      # 3.12 환경으로 옮겨 가기
python --version           # 버전 확인
conda deactivate           # 끄고 base 로 돌아가기
```

```text
(py311_old) $ python --version
Python 3.11.18
(lab_py) $ python --version
Python 3.12.16
(base) $
```

```text
miniconda3/
└── envs/
    ├── py311_old/    ← 파이썬 3.11
    └── lab_py/       ← 파이썬 3.12
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
