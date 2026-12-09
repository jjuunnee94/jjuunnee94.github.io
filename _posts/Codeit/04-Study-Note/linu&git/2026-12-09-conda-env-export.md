---
title: "conda - 환경 전체를 파일로 남기기 - conda env export와 environment.yml"
date: 2026-12-09 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, environment-yml, export, reproducibility, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. requirements.txt로 부족할 때

- `requirements.txt`에는 **파이썬 버전**과 **conda로 깐 패키지**가 정확히 남지 않는다.
- 환경 **전체**를 남기려면 conda의 `environment.yml`을 쓴다. YAML은 설정을 적는 데 쓰는 글 형식이다.
- 파이썬 버전, conda 패키지, pip 패키지가 모두 한 파일에 담긴다.

| 파일 | 만드는 명령 | 담기는 것 |
|:---:|:---:|:---:|
| `requirements.txt` | `pip freeze > requirements.txt` | 파이썬 패키지와 버전 |
| `environment.yml` | `conda env export > environment.yml` | 파이썬 버전 + conda 패키지 + pip 패키지 |

## 2. 파일 구조 읽기

| 항목 | 뜻 |
|:---:|:---:|
| `name:` | 환경 이름 |
| `channels:` | 패키지를 받아 온 저장소 |
| `dependencies:` | conda 로 깐 패키지와 파이썬 버전 (`패키지=버전=빌드`) |
| `- pip:` | `dependencies` 안에서 pip 로 깐 패키지 (`패키지==버전`) |
| `prefix:` | 환경이 있던 경로 |

- `conda env export`는 **지금 켜진 환경**을 내보낸다. 내보내기 전에 어느 환경이 켜져 있는지 프롬프트로 확인한다.
- 파일이 길어 보이는 이유는 직접 깐 것뿐 아니라 **함께 깔린 패키지까지** 모두 적기 때문이다.

## 3. 💻 [터미널]

**① 환경에 conda 패키지 추가하기**

```bash
conda activate snap_env      # 원본 환경 켜기
conda install tqdm=4.66.5    # conda 로 tqdm 설치 (Proceed 에 y)
```

```text
The following NEW packages will be INSTALLED:

  tqdm               pkgs/main/linux-64::tqdm-4.66.5-py312he106c6f_0

Executing transaction: done
```

**② 파일로 내보내기**

```bash
conda env export > environment.yml   # 켜진 환경 전체를 파일로 저장
cat environment.yml                  # 내용 확인
```

```text
name: snap_env
channels:
  - ...
dependencies:
  - ...
  - pip=26.2.2=pyhc872135_0
  - python=3.12.16=hcd0331c_0
  - tqdm=4.66.5=py312he106c6f_0
  - ...
  - pip:
      - requests==2.32.3
      - rich==13.9.4
      - ...
prefix: /Users/hong/miniconda3/envs/snap_env
```

```text
sandbox/env_export/
├── requirements.txt    ← pip 패키지만
└── environment.yml     ← 파이썬 + conda + pip 전체
```

- `name: snap_env`, `python=3.12...`, `tqdm=4.66.5`가 보이고 `- pip:` 아래에 `requests`와 `rich`가 있으면 성공이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
