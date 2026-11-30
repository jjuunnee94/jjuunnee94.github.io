---
title: "CNN 모델 - 01. LeNet"
date: 2026-11-30 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, CNN_History, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. LeNet-5 기본 모양

- 1998년 얀 르쿤(Yann LeCun) 등이 발표한 손글씨 숫자 인식용 CNN (논문 "Gradient-based learning applied to document recognition")
- 입력은 32×32 흑백 이미지 1장, 출력은 숫자 0~9에 해당하는 10개 값
- 층 이름: 합성곱층(C, Convolution), 서브샘플링층(S, Subsampling, 풀링), 완전연결층(F, Fully connected)
- 흐름: C1 → S2 → C3 → S4 → C5 → F6 → 출력
- 합성곱과 풀링을 두 번 반복해 특징을 뽑고, 마지막에 완전연결층으로 분류

| 층 | 연산 | 필터 크기·개수, 보폭(stride) | 출력 크기 (채널×높이×너비) | 파라미터 수 |
|:---:|:---:|:---:|:---:|:---:|
| 입력 | - | - | 1×32×32 | 0 |
| C1 | 합성곱 | 5×5, 6개, 1 | **6×28×28** | 156 |
| S2 | 평균 풀링 | 2×2, 2 | 6×14×14 | 0 |
| C3 | 합성곱 | 5×5, 16개, 1 | **16×10×10** | 2,416 |
| S4 | 평균 풀링 | 2×2, 2 | 16×5×5 | 0 |
| C5 | 합성곱 | 5×5, 120개, 1 | **120×1×1** | 48,120 |
| F6 | 완전연결 | 84개 유닛 | 84 | 10,164 |
| 출력 | 완전연결 | 10개 유닛 | 10 | 850 |

- 표의 파라미터 수는 풀링에 학습값이 없고 C3가 S2의 6채널을 모두 연결하는 현대식 구현 기준이며, 합계는 61,706개
- 원 논문의 C3는 S2의 특성 맵을 일부만 골라 연결해 1,516개이고, 풀링층에도 학습값이 있어 S2는 12개, S4는 32개
- 원 논문 구조에서 C1~F6의 학습 파라미터는 합계 60,000개

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 합성곱 출력 크기 | (입력 크기(N) − 필터 크기(K)) ÷ 보폭(S)의 내림 + 1 | $\lfloor (N-K)/S \rfloor + 1$ |

| 층 | 계산 | 결과 |
|:---:|:---:|:---:|
| C1 | $(32-5)/1+1$ | 28 |
| C3 | $(14-5)/1+1$ | 10 |
| C5 | $(5-5)/1+1$ | 1 |

- C5의 출력이 1×1이라 사실상 S4의 400개 값(16×5×5)을 모두 연결한 완전연결층과 같음

## 2. 이전 방식과 달라진 점

| 비교 대상 | 이전 | LeNet-5 |
|:---:|:---:|:---:|
| 전통 머신러닝 | 특징을 따로 만들어 분류기에 넣는 방식 | 픽셀에서 바로 특징을 학습, 슬라이드 기준 정확도 98% 이상 |
| 네오코그니트론 | 자기조직화로 학습 | 오차 역전파로 학습 |
| 구조 | 단순 세포형 층과 복잡 세포형 층을 번갈아 쌓음 | 합성곱·풀링 반복 + 완전연결층 |
| 쓰임 | 연구용 모델 | 은행에서 수표의 손글씨 숫자 인식에 사용 |

- 원 논문의 활성화 함수는 S자형 함수(자료에 따라 tanh 또는 sigmoid로 표기), 풀링은 평균 풀링
- 원 논문의 출력층은 거리 기반 RBF 유닛이고, 현대 구현은 선형층과 소프트맥스를 사용
- 슬라이드에서 LeNet은 딥러닝 연구에서 벤치마크로 쓰이는 데이터셋(MNIST)을 제시한 모델로 소개됨

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/cnn_models.ipynb)

```python
import torch.nn as nn  # 신경망 부품 모음

model = LeNet5()

class LeNet5(nn.Module):  # nn.Module을 상속한 LeNet-5 모델
    def __init__(self):  # 층을 만드는 부분
        super().__init__()  # 부모 클래스 초기화
        self.conv1 = nn.Conv2d(1, 6, kernel_size=5)  # C1: 1채널 -> 6채널, 32x32 -> 28x28
        self.conv2 = nn.Conv2d(6, 16, kernel_size=5)  # C3: 6채널 -> 16채널, 14x14 -> 10x10
        self.conv3 = nn.Conv2d(16, 120, kernel_size=5)  # C5: 16채널 -> 120채널, 5x5 -> 1x1
        self.pool = nn.AvgPool2d(kernel_size=2, stride=2)  # S2, S4: 2x2 평균 풀링, 크기 절반
        self.fc1 = nn.Linear(120, 84)  # F6: 120개 -> 84개
        self.fc2 = nn.Linear(84, 10)  # 출력: 84개 -> 숫자 10개
        self.act = nn.Tanh()  # S자형 활성화 함수

    def forward(self, x):  # 데이터가 흐르는 순서
        x = self.pool(self.act(self.conv1(x)))  # C1 -> S2: (B, 6, 14, 14)
        x = self.pool(self.act(self.conv2(x)))  # C3 -> S4: (B, 16, 5, 5)
        x = self.act(self.conv3(x))  # C5: (B, 120, 1, 1)
        x = x.flatten(1)  # 배치 축을 남기고 펼침: (B, 120)
        x = self.act(self.fc1(x))  # F6: (B, 84)
        return self.fc2(x)  # 출력: (B, 10)
        
print(model)
```
```
LeNet5(
  (conv1): Conv2d(1, 6, kernel_size=(5, 5), stride=(1, 1))
  (conv2): Conv2d(6, 16, kernel_size=(5, 5), stride=(1, 1))
  (conv3): Conv2d(16, 120, kernel_size=(5, 5), stride=(1, 1))
  (pool): AvgPool2d(kernel_size=2, stride=2, padding=0)
  (fc1): Linear(in_features=120, out_features=84, bias=True)
  (fc2): Linear(in_features=84, out_features=10, bias=True)
  (act): Tanh()
)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
