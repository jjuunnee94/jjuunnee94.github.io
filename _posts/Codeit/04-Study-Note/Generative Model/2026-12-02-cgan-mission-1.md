---
title: "CGAN 01. 환경 설정과 데이터 로드"
date: 2026-12-02 12:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 라이브러리와 device 설정
- 사용 가능한 장치를 `cuda` → `mps` → `cpu` 순서로 찾아 `device`에 저장

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
import torchvision
import torchvision.transforms as transforms
import matplotlib.pyplot as plt

if torch.cuda.is_available():              # NVIDIA GPU가 있으면 CUDA
    device = torch.device("cuda")
elif torch.backends.mps.is_available():    # Apple Silicon GPU면 MPS
    device = torch.device("mps")
else:                                      # 둘 다 없으면 CPU
    device = torch.device("cpu")

print(f"Using device: {device}")
```

```
Using device: mps
```

- 이 환경에서는 MPS(Apple GPU)가 선택됨

## 2. 데이터셋 로드와 전처리
- FashionMNIST: 28×28 흑백 의류 이미지, 10개 클래스, 학습 60,000장·테스트 10,000장
- `ToTensor()`는 픽셀을 0~1로 바꾸고, `Normalize((0.5,), (0.5,))`는 (x − 0.5) / 0.5를 계산해 −1~1로 바꿈
- 생성 모델 출력의 활성화 함수로 `Tanh`(−1~1)를 쓸 계획이라 이미지 범위를 먼저 맞춤

```python
transform = transforms.Compose([
    transforms.ToTensor(),                      # PIL 이미지 → 텐서, 0~1
    transforms.Normalize((0.5,), (0.5,))        # 0~1 → -1~1
])

train_dataset = torchvision.datasets.FashionMNIST(
    root='./data',
    train=True,
    download=True,
    transform=transform
)

test_dataset = torchvision.datasets.FashionMNIST(
    root='./data',
    train=False,
    download=True,
    transform=transform
)

train_loader = torch.utils.data.DataLoader(
    train_dataset,
    batch_size=128,       # 한 번에 128장
    shuffle=True          # 에폭마다 순서를 섞음
)

test_loader = torch.utils.data.DataLoader(
    test_dataset,
    batch_size=128,
    shuffle=False
)

images, labels = next(iter(train_loader))   # 첫 배치만 꺼내 모양 확인
print(f"Images shape: {images.shape}")
print(f"Labels shape: {labels.shape}")
print(f"Pixel range: [{images.min():.1f}, {images.max():.1f}]")
```

```
Images shape: torch.Size([128, 1, 28, 28])
Labels shape: torch.Size([128])
Pixel range: [-1.0, 1.0]
```

- 이미지는 (배치 크기, 채널 수, 높이, 너비) = (128, 1, 28, 28), 레이블은 클래스 번호(0~9) 128개
- 픽셀 범위가 −1.0~1.0으로 바뀐 것을 확인
- 학습 데이터 60,000장 ÷ 128 = 468.75이므로 한 에폭은 469배치이고, 마지막 배치는 96장


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
