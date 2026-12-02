---
title: "Image Classification - 03. GoogLeNet"
date: 2026-12-16 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, googlenet, inception, bottleneck, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. GoogLeNet 개요

- 2014년 ILSVRC 우승 모델이고 Google이 개발했다. 22층, 완전 연결(FC) 층 없음, 파라미터 약 680만 개(AlexNet의 약 1/12), top-5 오류율 6.7%다
- 설계 동기: 깊게 쌓으면 성능은 오르지만 계산량과 파라미터가 급격히 늘어난다. **깊이와 계산 효율을 함께** 잡는 것이 목표다
- 구조: 처음 합성곱·풀링(Stem) → Inception 모듈 여러 개 쌓기 → 분류부(평균 풀링 + 소프트맥스). FC 대신 평균 풀링을 써서 파라미터를 줄이고, 중간에 보조 분류기도 달려 있다

## 2. Inception 모듈

| 항목 | 내용 |
|:---:|:---:|
| 핵심 아이디어 | 한 모듈 안에서 1×1, 3×3, 5×5 합성곱과 최대 풀링을 **병렬**로 적용하고, 결과를 **채널 방향으로 이어 붙임**(DepthConcat) |
| 병렬의 이점 | 필터 크기가 다르면 작은 패턴부터 큰 패턴까지 한 번에 포착(다중 해상도 특징) |
| 문제점 | 큰 필터를 병렬로 쓰면 연산량이 커짐 |
| 해결 | 3×3, 5×5 앞에 **1×1 합성곱(병목 층)**을 넣어 채널 수를 먼저 줄임 |

- 이어 붙이려면 모든 가지의 가로·세로 크기가 같아야 해서 `stride 1`, `SAME padding`을 쓴다

## 3. 1×1 합성곱과 연산량

| 역할 | 뜻 |
|:---:|:---:|
| 차원 축소 | 각 칸에서 입력 채널들의 값을 섞어 **채널 수를 줄임**(가로·세로 크기는 그대로) |
| 채널 간 정보 결합 | 칸마다 여러 채널을 선형 결합해 새 특징을 만듦 |
| 비선형성 도입 | 뒤에 ReLU가 붙어 단순 결합 이상의 표현을 학습 |

📐[공식] 합성곱 연산량 (곱셈 수, stride 1, SAME)

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 연산량 | 출력 세로(H) × 출력 가로(W) × 출력 채널 수($C_{out}$) × 커널 크기(k)² × 입력 채널 수($C_{in}$) | $M=H\,W\,C_{out}\,k^2\,C_{in}$ |

📍[예시] 입력 14×14×64, 3×3 합성곱으로 출력 채널 96개

| 방식 | 계산 | 곱셈 수 |
|:---:|:---:|:---:|
| 바로 3×3 (64→96) | $14\times14\times96\times3^2\times64$ | **10,838,016** |
| 병목 1×1 (64→16) | $14\times14\times16\times1^2\times64$ | 200,704 |
| 이어서 3×3 (16→96) | $14\times14\times96\times3^2\times16$ | 2,709,504 |
| 병목 사용 합계 | $200{,}704+2{,}709{,}504$ | **2,910,208** |

- 병목을 쓰면 연산량이 약 3.7배 줄고, 출력은 둘 다 (96, 14, 14)로 같다

📍[예시] 네 가지의 출력 채널 이어 붙이기 (입력 14×14)

| 가지 | 출력 채널 |
|:---:|:---:|
| 1×1 (32) | 32 |
| 1×1 (16) → 3×3 (48) | 48 |
| 1×1 (8) → 5×5 (16) | 16 |
| MaxPool → 1×1 (16) | 16 |
| 이어 붙이기 | $32+48+16+16=$ **112** → 출력 (112, 14, 14) |

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
x = torch.randn(1, 64, 14, 14)                       # 가짜 입력: 1장, 채널 64, 14x14
direct = nn.Conv2d(64, 96, 3, padding=1)             # 바로 3x3 (64 → 96)
bottleneck = nn.Sequential(
    nn.Conv2d(64, 16, 1),                            # 1x1 병목 (64 → 16)
    nn.Conv2d(16, 96, 3, padding=1),                 # 3x3 (16 → 96)
)
count = lambda m: sum(p.numel() for p in m.parameters())     # 파라미터 수 세는 함수
print("출력:", tuple(direct(x).shape), tuple(bottleneck(x).shape))
print(f"파라미터: {count(direct):,} / {count(bottleneck):,}")

branches = [torch.randn(1, c, 14, 14) for c in (32, 48, 16, 16)]   # 네 가지 출력 (채널 32, 48, 16, 16)
out = torch.cat(branches, dim=1)                     # 채널 축(1번 축)으로 이어 붙이기
print("이어 붙인 출력:", tuple(out.shape))
```

```
출력: (1, 96, 14, 14) (1, 96, 14, 14)
파라미터: 55,392 / 14,960
이어 붙인 출력: (1, 112, 14, 14)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
