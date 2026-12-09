---
title: "conda - environment.yml로 환경 되살리기 - conda env create -f"
date: 2026-12-09 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, environment-yml, env-create, reproducibility, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 파일로 환경 만들기

- `conda env create -f environment.yml`은 파일에 적힌 내용대로 **새 환경을 통째로** 만든다. `-f`는 file(파일)의 줄임말이다.
- 파이썬 버전, conda 패키지, pip 패키지까지 모두 파일대로 설치되므로 `requirements.txt`보다 완전하게 되살아난다.
- 환경 이름은 파일의 **`name:` 줄**에서 가져온다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 파일로 환경 만들기 | `conda env create -f environment.yml` | 파일의 `name:` 이름으로 새 환경을 만든다 |
| 이름을 바꿔 만들기 | `conda env create -f environment.yml -n 새이름` | 파일을 고치지 않고 이름만 바꿔 만든다 |

## 2. 이미 같은 이름이 있을 때

- 원본 환경이 같은 PC에 있으면 `name:`이 같아서 충돌한다. 두 가지 방법이 있다.
  1. 파일을 에디터(VS Code)로 열어 **첫 줄 `name:`을 새 이름으로 고친다.**
  2. 명령 뒤에 `-n 새이름`을 붙인다.
- 다른 PC에서 되살릴 때는 이름을 그대로 써도 된다.
- 환경을 만든 뒤에는 **켜서** 파이썬 버전과 패키지를 확인한다. 만들기만 해서는 켜지지 않는다.

## 3. 💻 [터미널]

**① 파일의 이름 줄 바꾸기 (VS Code)**

```yaml
name: snap_env   →   name: snap_yml
```

- 파일 맨 첫 줄만 바꾸고 나머지는 그대로 둔다.

**② 파일로 환경 만들기**

```bash
conda env create -f environment.yml   # 파일대로 snap_yml 환경 만들기 (시간이 조금 걸림)
```

```text
Collecting package metadata (repodata.json): done
Solving environment: done
...
Installing pip dependencies: ...
Successfully installed certifi-2026.11.20 charset-normalizer-3.5.3 idna-3.20 markdown-it-py-4.3.0 mdurl-0.1.2 pygments-2.21.0 requests-2.32.3 rich-13.9.4 urllib3-2.8.0

done
#
# To activate this environment, use
#
#     $ conda activate snap_yml
```

**③ 켜서 원본과 같은지 확인하기**

```bash
conda activate snap_yml   # 되살린 환경 켜기
python --version          # 파이썬 버전 확인
python -c "import tqdm, requests; print(tqdm.__version__, requests.__version__)"   # 두 패키지 버전 확인
```

```text
Python 3.12.16
4.66.5 2.32.3
```

```text
miniconda3/envs/
├── snap_env/     ← 원본
└── snap_yml/     ← environment.yml 로 되살린 환경 (같은 버전)
```

- 파이썬 3.12와 `4.66.5 2.32.3`이 나오면 원본과 똑같이 되살아난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
