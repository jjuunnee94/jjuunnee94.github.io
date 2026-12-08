---
title: "pip - 패키지 설치와 확인 - pip install, pip list, pip show"
date: 2026-12-08 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, pip, pypi, package, install, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. pip란

- **pip**는 파이썬 패키지 저장소 **PyPI**(Python Package Index)에서 패키지를 받아 설치하는 도구이다.
- 환경을 켠 상태에서 쓰면 **그 환경에** 깔린다.
- 패키지가 필요로 하는 다른 패키지(의존성)도 함께 받아 깐다. 그래서 하나를 깔았는데 여러 개가 설치되기도 한다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 설치 | `pip install 패키지` | 가장 새 버전을 깐다 |
| 버전 지정 설치 | `pip install 패키지==버전` | 버전을 정해 깐다 (**`==` 두 개**) |
| 설치 목록 | `pip list` | 환경에 깔린 패키지를 모두 보여 준다 |
| 한 패키지 자세히 | `pip show 패키지` | 버전, 설치 위치, 필요로 하는 패키지를 보여 준다 |

## 2. conda와 다른 점

| | conda | pip |
|:---:|:---:|:---:|
| 버전 지정 | `패키지=버전` (= 하나) | `패키지==버전` (== 두 개) |
| 확인 | `conda list 패키지` | `pip list`, `pip show 패키지` |

- 패키지의 이름과 파이썬에서 부르는 이름이 다른 경우가 있다. `python-dateutil`은 `import dateutil`로 부른다.
- `pip show`의 `Requires`는 이 패키지가 필요로 하는 것, `Required-by`는 이 패키지를 필요로 하는 것을 뜻한다.

## 3. 💻 [터미널]

**① 버전을 정해 설치하기**

```bash
pip install requests==2.32.3   # requests 2.32.3 설치
```

```text
Collecting requests==2.32.3
  ...
Installing collected packages: urllib3, idna, charset-normalizer, certifi, requests

Successfully installed certifi-2026.11.20 charset-normalizer-3.5.3 idna-3.20 requests-2.32.3 urllib3-2.8.0
```

- `requests` 하나를 깔았는데 `urllib3`, `idna` 등 4개가 함께 깔렸다. 의존성이다.

**② 목록과 import로 확인하기**

```bash
pip list                                                  # 깔린 패키지 목록
python -c "import requests; print(requests.__version__)"  # import 해서 버전 확인
```

```text
Package            Version
------------------ ----------
certifi            2026.11.20
charset-normalizer 3.5.3
idna               3.20
pip                26.2.2
requests           2.32.3
urllib3            2.8.0
...
2.32.3
```

```text
envs/pack_env/lib/python3.12/site-packages/
├── requests/        ← 설치한 패키지
├── urllib3/         ← 함께 깔린 의존성
├── idna/
├── charset_normalizer/
└── certifi/
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
