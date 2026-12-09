---
title: "패키지 - 버전 바꾸기와 업데이트 - conda update, pip install -U"
date: 2026-12-08 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, pip, package, version, update, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 버전을 바꾸는 두 가지 방법

- 이미 깐 패키지도 **버전을 지정해 다시 설치**하면 그 버전으로 바뀐다. 기존 버전은 자동으로 지워지고 새 버전이 깔린다.
- 가장 새 버전으로 올리는 명령은 도구마다 다르다.
- 팀원이 "이 버전에서 확인했다"고 알려 줄 때는 **그 버전으로 맞추는 것**이 가장 안전하다.

| 하는 일 | conda | pip |
|:---:|:---:|:---:|
| 특정 버전으로 | `conda install 패키지=버전` | `pip install 패키지==버전` |
| 가장 새 버전으로 | `conda update 패키지` | `pip install -U 패키지` |

- `-U`는 `--upgrade`의 줄임말로 "가장 새 버전으로 올려라"라는 뜻이다.

## 2. 알아 둘 점

- 버전을 **내릴 때**도 올릴 때와 같은 명령(버전 지정)을 쓴다. 지정한 버전이 현재보다 낮으면 낮은 버전으로 바뀐다.
- 새 버전은 기능이 늘지만 옛 코드와 맞지 않을 수 있다. 프로젝트가 잘 돌고 있다면 함부로 올리지 않는다.
- 업데이트 뒤에는 `python -c "import 이름; print(이름.__version__)"`로 실제 버전을 확인한다.

## 3. 💻 [터미널]

**① 특정 버전으로 바꾸기 (내리기)**

```bash
pip install requests==2.31.0                              # requests 를 2.31.0 으로 맞추기
python -c "import requests; print(requests.__version__)"  # 버전 확인
```

```text
Installing collected packages: requests
  Attempting uninstall: requests
    Found existing installation: requests 2.32.3
    Uninstalling requests-2.32.3:
      Successfully uninstalled requests-2.32.3
Successfully installed requests-2.31.0
2.31.0
```

- 기존 `2.32.3`이 지워지고 `2.31.0`이 깔렸다.

**② 가장 새 버전으로 올리기**

```bash
pip install -U requests                                   # 가장 새 버전으로 올리기
python -c "import requests; print(requests.__version__)"  # 버전 확인
```

```text
Installing collected packages: requests
  Attempting uninstall: requests
    Found existing installation: requests 2.31.0
    Uninstalling requests-2.31.0:
      Successfully uninstalled requests-2.31.0
Successfully installed requests-2.34.2
2.34.2
```

```text
requests 버전의 변화
2.32.3 ──▶ 2.31.0 ──▶ 2.34.2
 처음      버전 지정   -U 로 최신
```

- 마지막 숫자는 그날의 최신 버전이라 시점에 따라 다르게 나온다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
