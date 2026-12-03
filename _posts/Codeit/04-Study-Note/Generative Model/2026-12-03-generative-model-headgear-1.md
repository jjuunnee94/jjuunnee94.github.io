---
title: "CGAN Headgear 01. 환경 설정과 데이터 다운로드"
date: 2026-12-03 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 라이브러리 임포트와 연산 장치(device) 설정
- **핵심 역할:** 신경망·데이터·시각화에 필요한 라이브러리를 불러오고, 연산을 맡길 장치를 고릅니다.
- **포인트:** 모델과 데이터는 같은 장치에 있어야 연산됩니다. 이후 모델과 텐서에 `.to(device)`를 붙이는 이유입니다.

```python
import os                                         # 폴더 경로 다루기, 폴더 안 목록 확인
import numpy as np                                # 이미지 배열 변환
import matplotlib.pyplot as plt                   # 이미지 시각화
import torch                                      # 텐서 연산 (모델과 손실 함수의 기반)
import torch.nn as nn                             # 신경망 층 (Linear, Conv2d 등)
from torch.utils.data import DataLoader           # 데이터를 배치 단위로 묶어 불러오기
from torchvision import datasets, transforms      # 이미지 폴더 로드(datasets), 크기·정규화 변환(transforms)

if torch.cuda.is_available():                     # NVIDIA GPU가 있으면 cuda
    device = torch.device("cuda")
elif torch.backends.mps.is_available():           # Apple Silicon GPU면 mps
    device = torch.device("mps")
else:                                             # 둘 다 없으면 cpu
    device = torch.device("cpu")

print(f"Using device: {device}")                  # 선택된 장치 출력
```

```
Using device: mps
```

- Apple Silicon GPU(`mps`)로 진행합니다.

## 2. 데이터셋 다운로드
- **핵심 역할:** `kagglehub`로 Headgear 이미지 데이터셋을 내려받고 저장 경로를 확인합니다.
- **포인트:** 하위에 `train`, `valid`, `test` 폴더가 클래스별 하위 폴더 구조로 들어 있어 `ImageFolder`로 바로 읽을 수 있습니다.

```python
import kagglehub                                  # Kaggle 데이터셋 다운로드 도구

path = kagglehub.dataset_download("gpiosenka/headgear-image-classification")   # 내려받고 저장 폴더 경로를 반환

print("Path to dataset files:", path)             # 저장 경로 확인
print("하위 항목:", os.listdir(path))              # 폴더 안 구성 확인
```

```
Path to dataset files: /Users/june/.cache/kagglehub/datasets/gpiosenka/headgear-image-classification/versions/1
하위 항목: ['valid', 'test', 'headgear.csv.csv', 'train', 'headgear-20-(224 X 224)- 98.99.h5']
```

- 하위 항목은 `valid`, `test`, `train` 폴더와 `headgear.csv.csv`, `.h5` 파일입니다.


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
