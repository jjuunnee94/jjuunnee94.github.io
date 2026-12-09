---
title: "pip - requirements.txt로 새 환경에 똑같이 설치하기 - pip install -r"
date: 2026-12-09 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, pip, requirements, reproducibility, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 파일 하나로 한꺼번에 설치

- `requirements.txt`가 있으면 다른 PC나 다른 사람도 **빈 환경에서 같은 패키지를 한 번에** 깔 수 있다.
- `pip install -r 파일`의 **`-r`**은 "이 파일에 적힌 것을 읽어서"라는 뜻이다.
- 순서는 ① 빈 환경 만들기 → ② 환경 켜기 → ③ `pip install -r requirements.txt`이다.

| 단계 | 하는 일 | 명령 |
|:---:|:---:|:---:|
| 1 | 빈 환경 만들기 | `conda create --name 이름 python=3.12` |
| 2 | 환경 켜기 | `conda activate 이름` |
| 3 | 파일대로 설치 | `pip install -r requirements.txt` |
| 4 | 확인 | `python -c "import 이름"` |

## 2. 알아 둘 점

- 파일이 있는 폴더에서 실행해야 `requirements.txt`를 찾는다. 다른 폴더라면 경로를 함께 적는다.
- 환경을 **먼저 켜야** 그 환경에 설치된다. 켜지 않은 채 설치하면 base에 깔린다.
- 파이썬 버전은 파일에 적히지 않으므로, 새 환경을 **같은 파이썬 버전**으로 만들어야 같은 결과가 나온다.
- 이미 깔려 있는 패키지는 `Requirement already satisfied`로 표시되고 건너뛴다.

## 3. 💻 [터미널]

**① 빈 환경 만들고 켜기**

```bash
conda deactivate                           # 원본 환경에서 나오기
conda create --name snap_copy python=3.12  # 빈 새 환경 만들기 (Proceed 에 y)
conda activate snap_copy                   # 새 환경 켜기
```

```text
(snap_copy) $
```

**② 아직 비어 있음을 확인하기**

```bash
python -c "import requests"   # 아직 안 깔렸으니 실패가 정상
```

```text
ModuleNotFoundError: No module named 'requests'
```

**③ 파일로 한꺼번에 설치하기**

```bash
pip install -r requirements.txt                           # 파일에 적힌 패키지를 모두 설치
python -c "import requests, rich; print(requests.__version__)"  # 확인
```

```text
Collecting certifi==2026.11.20 (from -r requirements.txt (line 1))
  ...
Installing collected packages: urllib3, Pygments, mdurl, idna, charset-normalizer, certifi, requests, markdown-it-py, rich

Successfully installed Pygments-2.21.0 certifi-2026.11.20 charset-normalizer-3.5.3 idna-3.20 markdown-it-py-4.3.0 mdurl-0.1.2 requests-2.32.3 rich-13.9.4 urllib3-2.8.0
2.32.3
```

```text
snap_env (원본)  ── requirements.txt ──▶  snap_copy (복사본)
requests 2.32.3                           requests 2.32.3
rich 13.9.4                               rich 13.9.4
```

- `Successfully installed` 뒤 마지막 줄이 `2.32.3`이면 원본과 같은 버전이 되살아난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
