---
title: "패키지 - 삭제하기와 깐 도구로 지우는 원칙 - conda remove, pip uninstall"
date: 2026-12-09 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, pip, package, uninstall, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 패키지 지우기

- 더 쓰지 않는 패키지는 지운다. 지울 때도 **환경을 켠 상태**에서 해야 그 환경에서 지워진다.
- **깐 도구로 지우는 것**이 원칙이다. conda로 깐 것은 conda로, pip로 깐 것은 pip로 지운다. 도구마다 자기가 깐 기록을 따로 관리하기 때문이다.

| 도구 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| conda | `conda remove 패키지` | 지울 목록을 보여 주고 `Proceed ([y]/n)?`로 묻는다 |
| pip | `pip uninstall 패키지` | 지울 파일 목록을 보여 주고 `Proceed (Y/n)?`로 묻는다 |

## 2. 알아 둘 점

- 두 도구 모두 `y`를 입력해야 실제로 지워진다.
- 지운 패키지를 파이썬에서 불러오면 `ModuleNotFoundError: No module named '이름'`이 난다. 지웠다는 확인이 된다.
- `pip uninstall`은 **함께 깔렸던 의존성은 지우지 않는다.** 예를 들어 `rich`를 지워도 `Pygments`, `markdown-it-py` 같은 함께 깔린 패키지는 남는다.
- 환경이 꼬였을 때는 패키지를 하나씩 지우는 것보다 환경을 통째로 지우고 다시 만드는 것이 빠를 때가 많다.

## 3. 💻 [터미널]

**① pip 로 지우기**

```bash
pip uninstall requests   # pip 로 깐 requests 지우기 (Proceed 에 y)
```

```text
Found existing installation: requests 2.34.2
Uninstalling requests-2.34.2:
  Would remove:
    .../site-packages/requests-2.34.2.dist-info/*
    .../site-packages/requests/*
Proceed (Y/n)? y
  Successfully uninstalled requests-2.34.2
```

**② conda 로 지우기**

```bash
conda remove numpy   # conda 로 깐 numpy 지우기 (Proceed 에 y)
```

```text
The following packages will be REMOVED:
  ...
  numpy-1.26.4-py312h64c44e4_1
  ...
Executing transaction: done
```

**③ 지운 뒤 확인하기**

```bash
python -c "import numpy"   # 지운 패키지를 불러 보기 (실패가 정상)
```

```text
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'numpy'
```

```text
envs/pack_env/lib/python3.12/site-packages/
├── (requests 폴더)   ← pip uninstall 로 사라짐
└── (numpy 폴더)      ← conda remove 로 사라짐
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
