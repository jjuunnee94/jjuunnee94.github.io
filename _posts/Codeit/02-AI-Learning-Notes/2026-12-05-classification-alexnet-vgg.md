---
title: "Image Classification - 02. ImageNet과 AlexNet·VGG"
date: 2026-12-05 11:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, imagenet, alexnet, vgg, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. ImageNet

- 시각 인식 연구용 대규모 이미지 데이터베이스로, 2023년 기준 약 1,420만 장, 2만 개 이상의 카테고리를 제공한다
- ILSVRC(ImageNet 대회)는 수백만 장, 1,000여 클래스의 이미지 분류·검출 경진대회다
- 사전 학습 모델은 보통 이 1,000개 클래스로 학습되어 있어서, 01편에서 `fc`의 출력이 1,000개였다

## 2. AlexNet (2012)

- ILSVRC 2012 우승 모델이다. 전통 머신러닝이 약 26%이던 오류율을 약 16%로 낮추며 CNN이 주류가 되는 계기가 됐다

| 주요 기여 | 뜻 |
|:---:|:---:|
| GPU 활용 | 대규모 데이터를 GPU로 학습(CPU 대비 10배 이상) |
| ReLU | CNN에 처음 대규모 적용. 계산량 감소, 학습 속도 증가, 기울기 소실 완화 |
| Dropout(0.5) | 완전 연결층의 과적합 줄이기 |
| 데이터 증강 | 이동, 수평 반전, RGB 채널 강도 조절 |

- 학습 설정은 SGD + 모멘텀 0.9, 초기 학습률 0.01(검증 정확도가 정체되면 1/10), 배치 128, 가중치 감소 $5\times10^{-4}$이다

📐[공식] 합성곱·풀링 출력 크기 (내림)

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 출력 크기 | (입력 크기(n) + 2 × 패딩(p) − 커널 크기(k)) ÷ 스트라이드(s) 내림 + 1 | $n_{out}=\left\lfloor\dfrac{n+2p-k}{s}\right\rfloor+1$ |

📍[예시] 입력 100×100 → `Conv 5×5, s=1, p=2` → `MaxPool 3×3, s=2` → `Conv 3×3, s=1, p=1` → `MaxPool 3×3, s=2`

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| Conv 5×5 | $\lfloor(100+4-5)/1\rfloor+1$ | 100 |
| MaxPool 3×3, s=2 | $\lfloor(100-3)/2\rfloor+1=\lfloor48.5\rfloor+1$ | **49** |
| Conv 3×3 | $\lfloor(49+2-3)/1\rfloor+1$ | 49 |
| MaxPool 3×3, s=2 | $\lfloor(49-3)/2\rfloor+1=23+1$ | **24** |

## 3. VGG (2014)

- ILSVRC 2014 분류 2위, 위치 추정 1위. 옥스퍼드 대학 Visual Geometry Group이 만들었고, **3×3 필터만 반복해서 깊게 쌓는** 단순한 구조 덕분에 이후 기초 모델로 많이 쓰였다
- 3×3 두 층의 수용영역은 5×5 한 층과 같고(세 층이면 7×7), 층마다 ReLU가 들어가 비선형성이 늘며 파라미터는 줄어든다

📍[예시] 채널 수($C$) = 10, 편향 제외, 채널 유지

| 구성 | 계산 | 파라미터 |
|:---:|:---:|:---:|
| 3×3 두 층 | $2\times3^2\times10^2$ | **1,800** |
| 5×5 한 층 | $5^2\times10^2$ | 2,500 |
| 3×3 세 층 | $3\times3^2\times10^2$ | **2,700** |
| 7×7 한 층 | $7^2\times10^2$ | 4,900 |

- VGG16은 3×3 합성곱 블록 5개(블록마다 MaxPool로 크기 절반, 224 → 112 → 56 → 28 → 14 → 7), `Flatten`(7×7×512 = 25,088), 완전 연결 3층(25,088 → 4,096 → 4,096 → 1,000)이다
- 첫 완전 연결층이 $25088\times4096+4096=102{,}764{,}544$개로, 파라미터 대부분이 여기에 몰려 있다
- 마지막 완전 연결층은 특징을 클래스별 점수로 바꾸고, 합성곱 2~3개마다 풀링을 두는 것은 크기를 너무 빨리 줄여 세밀한 정보를 잃지 않기 위해서다
- 장점은 단순·일관된 구조와 깊은 구조로 얻는 추상적 특징, 전이학습 기반 모델로 널리 쓰임이다. 단점은 계산·메모리 비용이 크고 정규화(Dropout, 증강)가 없으면 과적합 위험이 있다는 점이다

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
vgg16 = models.vgg16(weights=None)                 # VGG16 구조만 만들기 (가중치 다운로드 없음)
print(vgg16.features[0])                           # 합성곱 부분의 0번째 층
print(vgg16.classifier[0])                         # 완전 연결 부분의 0번째 층 (첫 Linear)
first_fc = vgg16.classifier[0]                     # 첫 Linear를 변수에 담기
print("첫 Linear 파라미터:", f"{sum(p.numel() for p in first_fc.parameters()):,}")   # 가중치 + 편향 원소 수

two3 = nn.Sequential(                              # 3x3 합성곱 두 층 (채널 20, 편향 없음)
    nn.Conv2d(20, 20, 3, padding=1, bias=False),
    nn.Conv2d(20, 20, 3, padding=1, bias=False),
)
one5 = nn.Conv2d(20, 20, 5, padding=2, bias=False)  # 5x5 합성곱 한 층 (같은 시야)
count = lambda m: sum(p.numel() for p in m.parameters())   # 파라미터 수 세는 함수
print(f"3x3 두 층: {count(two3):,} / 5x5 한 층: {count(one5):,}")
```

```
Conv2d(3, 64, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
Linear(in_features=25088, out_features=4096, bias=True)
첫 Linear 파라미터: 102,764,544
3x3 두 층: 7,200 / 5x5 한 층: 10,000
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
