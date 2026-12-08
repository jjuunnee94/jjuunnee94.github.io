---
title: "conda - 환경 지우기와 복제하기 - conda remove --all, --clone"
date: 2026-12-08 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, conda, remove, clone, virtual-environment, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 환경 지우기

- 더 쓰지 않는 환경은 지운다. `--all`은 "환경 안의 패키지를 모두, 환경 폴더째"라는 뜻이다.
- ⚠️[주의] **켜져 있는 환경은 지울 수 없다.** 먼저 `conda deactivate`로 나온 뒤 지운다. 켠 채로 지우면 `cannot remove current environment` 오류가 나고, 오류가 알려 준 대로 하면 된다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 환경 지우기 | `conda remove --name 이름 --all` | 환경을 통째로 지운다 |
| 환경 끄기 | `conda deactivate` | 지우기 전에 먼저 환경에서 나온다 |
| 환경 복제 | `conda create --name 새이름 --clone 원래이름` | 원래 환경을 똑같이 복사해 새 환경을 만든다 |

## 2. 이름 바꾸기는 복제로

- conda에는 환경 **이름을 바꾸는 명령이 따로 없다.** 대신 복제와 삭제를 이어서 쓴다.
- 순서는 ① 새 이름으로 복제 → ② 새 환경이 잘 되는지 확인 → ③ 원래 환경 삭제이다.
- 복제한 환경은 원본과 파이썬 경로가 다른 **별개의 환경**이다. 한쪽을 고쳐도 다른 쪽은 변하지 않는다.
- 위험한 실험 전에 복제본을 만들어 두면 망가져도 원본이 남는다.

## 3. 💻 [터미널]

**① 켜진 환경을 지우려 하면 (일부러 오류)**

```bash
conda activate py311_old               # 환경 켜기
conda remove --name py311_old --all    # 켜진 채로 지우기 시도
```

```text
CondaEnvironmentError: cannot remove current environment. deactivate and run conda remove again
```

**② 끄고 나서 지우기**

```bash
conda deactivate                       # 환경에서 나오기
conda remove --name py311_old --all    # 통째로 지우기 (Proceed 에 y)
conda env list                         # 목록 확인
```

```text
# conda environments:
#
base                  *  /Users/hong/miniconda3
lab_py                    /Users/hong/miniconda3/envs/lab_py
```

**③ 복제해서 "이름 바꾸기"**

```bash
conda create --name lab_py_new --clone lab_py   # lab_py 를 lab_py_new 로 복제
conda remove --name lab_py --all                # 원래 환경 지우기
```

```text
miniconda3/
└── envs/
    └── lab_py_new/      ← lab_py 를 복제한 새 환경 (원래 lab_py 는 삭제됨)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
