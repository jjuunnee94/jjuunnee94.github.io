---
title: "pip - 환경 기록하기 - pip freeze와 requirements.txt"
date: 2026-12-09 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, pip, requirements, freeze, reproducibility, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 환경을 파일로 남기기

- 환경에 무엇을 깔았는지 **파일로 남겨 두면** 다른 컴퓨터에서도 똑같이 되살릴 수 있다. 이를 **재현성**이라고 한다.
- `pip freeze`는 지금 환경의 파이썬 패키지를 **`이름==버전`** 꼴로 한 줄씩 보여 준다.
- 뒤에 `> 파일이름`을 붙이면 화면 대신 파일에 쓴다. 관례적으로 `requirements.txt`라는 이름을 쓴다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 목록 보기 | `pip freeze` | 깔린 패키지를 `이름==버전`으로 출력한다 |
| 파일로 저장 | `pip freeze > requirements.txt` | 그 목록을 `requirements.txt`에 쓴다 |
| 내용 보기 | `cat requirements.txt` | 파일 내용을 확인한다 (Windows는 `type`) |

## 2. 알아 둘 점

- `pip freeze`는 직접 깐 패키지뿐 아니라 **함께 깔린 의존성까지** 모두 적는다.
- `>`는 파일을 **덮어쓰므로**, 패키지를 더 깐 뒤에는 같은 명령으로 **다시 만들면** 최신 목록이 된다.
- `requirements.txt`에는 **파이썬 패키지만** 남고 **파이썬 버전**과 **conda로 깐 패키지**는 정확히 남지 않는다.
- 이 파일은 코드와 함께 저장소에 올려 두고 공유하는 것이 일반적이다.

## 3. 💻 [터미널]

**① 목록 보기**

```bash
pip freeze   # 깔린 파이썬 패키지를 이름==버전으로 출력
```

```text
certifi==2026.11.20
charset-normalizer==3.5.3
idna==3.20
packaging==26.3
requests==2.32.3
setuptools==84.2.1
urllib3==2.8.0
wheel==0.48.0
```

**② 파일로 저장하기**

```bash
pip freeze > requirements.txt   # 목록을 파일로 저장 (화면에는 아무것도 안 나옴)
cat requirements.txt            # 저장된 내용 확인
```

```text
sandbox/env_export/
└── requirements.txt
```

**③ 패키지를 더 깔고 다시 기록하기**

```bash
pip install rich==13.9.4        # rich 를 추가로 설치
pip freeze > requirements.txt   # 덮어써서 목록 갱신
cat requirements.txt            # 갱신된 내용 확인
```

```text
certifi==2026.11.20
charset-normalizer==3.5.3
idna==3.20
markdown-it-py==4.3.0
mdurl==0.1.2
packaging==26.3
Pygments==2.21.0
requests==2.32.3
rich==13.9.4
setuptools==84.2.1
urllib3==2.8.0
wheel==0.48.0
```

- `requests==2.32.3`과 `rich==13.9.4`가 둘 다 있으면 성공이다. `rich`와 함께 깔린 `markdown-it-py`, `mdurl`, `Pygments`도 적힌다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
