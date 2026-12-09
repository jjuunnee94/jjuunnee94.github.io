---
title: "파이썬 패키지 - 설치 이름과 import 이름이 다른 경우"
date: 2026-12-09 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, python, package, import, pip, conda, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 이름이 두 개인 패키지

- 패키지를 **설치할 때 쓰는 이름**과 파이썬에서 **불러올 때(import) 쓰는 이름**이 다른 경우가 꽤 있다.
- 설치한 뒤 `ModuleNotFoundError`가 나면, 패키지가 안 깔린 것이 아니라 **import 이름을 잘못 쓴 것**일 수 있다.
- 반대로 import 이름으로 설치하려고 하면 다른 패키지가 깔리거나 "찾을 수 없다"는 오류가 날 수 있다.

| 설치 이름 | import 이름 | 설치 후 확인 |
|:---:|:---:|:---:|
| `pyyaml` | `yaml` | `import yaml` |
| `beautifulsoup4` | `bs4` | `import bs4` |
| `python-dateutil` | `dateutil` | `import dateutil` |
| `scikit-learn` | `sklearn` | `import sklearn` |
| `opencv-python` | `cv2` | `import cv2` |
| `pillow` | `PIL` | `import PIL` |

## 2. 확인하는 방법

- 설치한 패키지의 정보는 `pip show 설치이름`으로 본다. `Version`, `Location`, `Requires`가 나온다.
- 파이썬에서 실제로 불러지는지는 `python -c "import import이름"`으로 본다. 오류 없이 끝나면 성공이다.
- 설치 이름은 대부분 **저장소(PyPI) 이름**이고, import 이름은 **코드 안의 폴더(모듈) 이름**이라 서로 다를 수 있다.
- 설치 이름의 `-`(하이픈)는 import 이름에서는 쓸 수 없어서 바뀌거나 사라진다. 파이썬 이름에는 하이픈이 들어갈 수 없기 때문이다.

## 3. 💻 [터미널]

**① conda 로 설치하고 import 이름으로 확인**

```bash
conda install pyyaml=6.0.2                           # 설치 이름은 pyyaml (Proceed 에 y)
conda list pyyaml                                    # 설치 이름으로 목록 확인
python -c "import yaml; print(yaml.__version__)"     # import 이름은 yaml
```

```text
# Name                    Version                   Build  Channel
pyyaml                    6.0.2           py312h5eee18b_0
6.0.2
```

**② pip 로 설치하고 import 이름으로 확인**

```bash
pip install beautifulsoup4==4.12.3                   # 설치 이름은 beautifulsoup4
python -c "import bs4; print(bs4.__version__)"       # import 이름은 bs4
pip show beautifulsoup4                              # 설치 이름으로 정보 확인
```

```text
4.12.3
Name: beautifulsoup4
Version: 4.12.3
Summary: Screen-scraping library
Requires: soupsieve
Required-by:
```

```text
환경 안에서의 이름
설치할 때   beautifulsoup4 ──▶  pip install / pip show
불러올 때   bs4             ──▶  import bs4
```

- `Requires: soupsieve`는 함께 깔린 패키지이다. `beautifulsoup4`를 지워도 `soupsieve`는 남는다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
