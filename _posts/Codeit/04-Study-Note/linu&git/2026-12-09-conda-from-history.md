---
title: "conda - 운영체제가 다른 사람에게 줄 때 - conda env export --from-history"
date: 2026-12-09 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, environment-yml, from-history, cross-platform, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 다른 운영체제에서 안 되는 이유

- `conda env export`로 만든 파일에는 직접 깐 패키지뿐 아니라 **운영체제에 묶인 내부 패키지와 빌드 번호**까지 모두 적힌다.
- macOS에서 만든 파일을 Windows에서 `conda env create -f`로 열면 `libcxx`, `ncurses` 같은 macOS용 패키지를 찾지 못해 **`ResolvePackageNotFound`** 오류가 난다.
- 파일이 틀린 것이 아니라 **운영체제가 달라서** 생기는 문제이다.

| 방법 | 담기는 것 | 다른 운영체제 |
|:---:|:---:|:---:|
| `conda env export` | 함께 깔린 패키지와 빌드 번호까지 전부 | 실패할 수 있다 |
| `conda env export --from-history` | **내가 직접 깐 패키지만** | 대체로 잘 된다 |

## 2. `--from-history`

- `--from-history`는 환경을 만든 **이력(history)**에서 내가 직접 `conda install`한 것만 파일에 적는다.
- 나머지(운영체제용 내부 패키지)는 받는 사람의 conda가 알아서 맞게 고른다.
- 대신 버전이 **고정되지 않아** 시간이 지나면 받는 사람의 환경이 조금 달라질 수 있다.
- 파일이 짧아서 읽기도 쉽다.
- ⚠️[주의] 이력 기반이라 **pip로 깐 패키지**는 담기지 않을 수 있다. 확인한 뒤 필요하면 `requirements.txt`를 함께 준다.

## 3. 어느 것을 쓸까

| 상황 | 추천 |
|:---:|:---:|
| 같은 운영체제에서 완전히 똑같이 되살리고 싶다 | `conda env export` |
| 운영체제가 다른 사람에게 준다 | `conda env export --from-history` |
| 팀원이 conda 를 쓰지 않고 파이썬 패키지만 맞추면 된다 | `requirements.txt` |
| 파이썬 3.11 이 꼭 필요하고 conda 패키지도 있다 | `environment.yml` |

## 4. 💻 [터미널]

**① 이력 기반으로 내보내기**

```bash
conda env export --from-history > environment.yml   # 직접 깐 패키지만 적어서 저장
cat environment.yml                                 # 내용 확인
```

```text
name: hist_lab
channels:
  - defaults
dependencies:
  - python=3.12
  - tqdm
prefix: /Users/hong/miniconda3/envs/hist_lab
```

```text
environment.yml 의 크기 비교
conda env export                  ████████████████████  (수십 줄, 내부 패키지까지)
conda env export --from-history   ███                   (몇 줄, 직접 깐 것만)
```

- 위 예시는 직접 깐 것이 `python`과 `tqdm`뿐일 때의 모양이다. 실제 줄 수와 채널은 환경마다 다르다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
