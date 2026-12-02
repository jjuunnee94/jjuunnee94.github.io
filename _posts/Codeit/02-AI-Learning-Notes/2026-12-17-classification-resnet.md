---
title: "Image Classification - 04. ResNet과 CNN 타임라인"
date: 2026-12-17 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, resnet, residual, skip-connection, bottleneck, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. ResNet과 잔차 학습

- 2015년 ILSVRC 우승 모델로 Microsoft Research가 개발했다. 152층을 학습시켰고 오류율 3.6%로 사람(5.1%)보다 정확했다
- 층이 너무 깊어지면 기울기 소실로 학습이 잘 안 되는데, **잔차 연결(skip connection)**로 이를 풀었다

📐[공식] 잔차 학습

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 잔차 함수 | 목표 함수(H(x)) − 입력(x) | $F(x)=\mathcal{H}(x)-x$ |
| 출력 | 잔차 함수 + 입력 | $y=F(x)+x$ |

- 입력에서 **얼마나 바꿀지(잔차)만** 학습하고, 입력은 지름길로 그대로 더한다. 예를 들어 $x=[3,5]$, $F(x)=[0.2,-0.5]$면 $y=[3.2,4.5]$이고, 최적이 항등($\mathcal{H}(x)=x$)이면 $F(x)=0$이라 $y=x$다
- 학습이 잘 되는 이유: 항등은 $F=0$만 만들면 되고, 작은 변화가 큰 함수 전체보다 최적화하기 쉽고, $\dfrac{\partial y}{\partial x}=\dfrac{\partial F}{\partial x}+1$의 **+1** 덕분에 기울기가 깊은 층까지 살아서 전달된다

## 2. 전체 구조

- 기본은 VGG 철학이다: 3×3 합성곱 중심, 출력 크기가 같으면 필터 수도 같고, **크기가 절반이 되면 필터 수를 2배**로, 풀링 대신 stride 2 합성곱으로 줄인다. 끝은 전역 평균 풀링(GAP) + 1000개 출력 완전 연결층이다
- 34층의 연산량은 약 36억 FLOPs로 VGG-19(196억)의 약 18%다. 합성곱마다 배치 정규화를 쓰고 Dropout은 쓰지 않으며, 18·34·50·101·152층 버전이 있다

🔍[비교] 크기가 달라질 때의 지름길 (stride 2로 크기가 줄고 채널이 늘면 $F(x)$와 $x$의 모양이 달라 더할 수 없다)

| 옵션 | 방법 | 장점 | 단점 |
|:---:|:---:|:---:|:---:|
| A (제로 패딩) | $x$의 부족한 채널을 0으로 채움 | 추가 파라미터 없음 | 0인 부분은 정보가 없음 |
| B (투영) | 1×1 합성곱(stride 2)으로 $x$를 변환 | 학습 가능해 정보 전달이 원활 | 파라미터·연산 약간 증가 |

📍[예시] $x$가 (64, 56, 56), $F(x)$가 (128, 28, 28)일 때 옵션 B

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 1×1, stride 2, padding 0의 출력 크기 | $\lfloor(56-1)/2\rfloor+1=\lfloor27.5\rfloor+1$ | **28** |
| 출력 채널 | 128개 필터 | 128 |
| 변환된 $x$ | | (128, 28, 28) = $F(x)$와 같음 |
| 파라미터(편향 제외) | $64\times128$ | **8,192** |

## 3. 병목(Bottleneck)과 타임라인

- 더 깊은 ResNet은 잔차 함수를 2층 대신 **3층(1×1, 3×3, 1×1)**으로 만든다. 앞 1×1은 채널을 줄이고, 3×3은 낮은 차원에서 계산하고, 뒤 1×1은 다시 늘린다(GoogLeNet의 병목과 같은 아이디어)

📍[예시] 채널 128, 병목 32, 편향 제외

| 구성 | 계산 | 파라미터 |
|:---:|:---:|:---:|
| 1×1 (128→32) | $128\times32$ | 4,096 |
| 3×3 (32→32) | $32\times32\times9$ | 9,216 |
| 1×1 (32→128) | $32\times128$ | 4,096 |
| 병목 합계 | | **17,408** |
| 3×3 두 층 (128→128) | $2\times128\times128\times9$ | 294,912 |

| 연도 | 모델 | 특징 |
|:---:|:---:|:---:|
| 1998 | LeNet | 손글씨 숫자 인식, 초기 CNN |
| 2012 | AlexNet | ReLU, Dropout, GPU, 오류율 약 16% |
| 2014 | VGG, GoogLeNet | 3×3 반복 / Inception과 병목 |
| 2015 | ResNet | 잔차 연결, 152층, 오류율 3.6% |
| 이후 | DenseNet, MobileNet, EfficientNet 등 | |

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
class ResidualBlock(nn.Module):
    def __init__(self, in_ch, out_ch, stride=1):
        super().__init__()
        self.F = nn.Sequential(                                          # 잔차 함수 F(x)
            nn.Conv2d(in_ch, out_ch, 3, stride=stride, padding=1, bias=False),   # 3x3 (stride가 2면 크기 절반)
            nn.BatchNorm2d(out_ch),
            nn.ReLU(),
            nn.Conv2d(out_ch, out_ch, 3, padding=1, bias=False),         # 3x3 (크기 유지)
            nn.BatchNorm2d(out_ch),
        )
        if stride != 1 or in_ch != out_ch:                               # 모양이 달라지면 옵션 B
            self.shortcut = nn.Conv2d(in_ch, out_ch, 1, stride=stride, bias=False)   # 1x1 투영
        else:
            self.shortcut = nn.Identity()                                # 같으면 입력 그대로 전달
        self.relu = nn.ReLU()

    def forward(self, x):
        return self.relu(self.F(x) + self.shortcut(x))                   # y = F(x) + x

x = torch.randn(1, 64, 56, 56)                  # 가짜 입력: 1장, 채널 64, 56x56
same = ResidualBlock(64, 64)                    # 모양 유지 → 항등 지름길
down = ResidualBlock(64, 128, stride=2)         # 크기 절반, 채널 2배 → 1x1 투영 지름길
print("same:", tuple(same(x).shape))
print("down:", tuple(down(x).shape))
print("투영 지름길 파라미터:", sum(p.numel() for p in down.shortcut.parameters()))
```

```
same: (1, 64, 56, 56)
down: (1, 128, 28, 28)
투영 지름길 파라미터: 8192
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
