---
title: "Generative Model - 07. cGAN: 라벨 임베딩과 Projection 판별자"
date: 2026-12-30 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, cgan, conditional-gan, embedding, projection-discriminator, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. cGAN 구조
- cGAN(조건부 GAN): 생성자와 판별자 **둘 다에 조건 정보($y$)**를 함께 입력. MNIST에서는 숫자 라벨 0~9
- 생성자 $G(z,y)$: "숫자 3을 그려라" → 조건에 맞는 가짜 이미지
- 판별자 $D(x,y)$: "진짜이면서 이 라벨에 맞는가"를 판단
- 05편의 GAN은 잡음만 받아 어떤 숫자가 나올지 정할 수 없었음 → 라벨을 넣어 해결

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| cGAN 목적함수 | 진짜 $x$의 log 판별값(조건 포함)의 평균 + 가짜의 log(1−판별값)의 평균 | $\min_G\max_D\ \mathbb{E}[\log D(x\mid y)]+\mathbb{E}[\log(1-D(G(z\mid y)))]$ |

- GAN 식에서 $D(x)\to D(x|y)$, $G(z)\to G(z|y)$로 조건만 붙고 구조는 같음

## 2. 라벨을 넣는 방법
- 생성자: 라벨을 **임베딩**(학습되는 숫자 벡터)으로 바꿔 잡음 뒤에 이어 붙임. 노트북은 100칸 + 50칸 = 150칸
- 판별자(Projection 방식): 이미지에서 특징 $h$를 뽑고, 마지막에 라벨 임베딩과 **내적**
  - 로짓 = 진짜 같은가 점수 + 라벨에 맞는가 점수($h$와 라벨 임베딩의 내적)
- 📍[예시] 생성자: 잡음 $z=[0.5,-1.0]$, 라벨 3의 임베딩 $[0.2,0.7,-0.4]$

| 단계 | 내용 | 결과 |
|:---:|:---:|:---:|
| 이어 붙임 | $z$ 뒤에 임베딩 | **[0.5, −1.0, 0.2, 0.7, −0.4] (5칸)** |
| 배치 4장 | $(4,2)$와 $(4,3)$을 열 방향으로 | **$(4,5)$** |

- 📍[예시] 판별자: 특징 $h=[1.0,2.0,-1.0]$, 진짜 같은가 점수 $1.2$

| 라벨 임베딩 | 내적 계산 | 라벨 점수 | 로짓 |
|:---:|:---:|:---:|:---:|
| 맞는 라벨 $[0.5,1.0,2.0]$ | $0.5+2.0-2.0$ | **0.5** | **1.7** |
| 다른 라벨 $[-1.0,0.0,1.0]$ | $-1.0+0.0-1.0$ | **−2.0** | **−0.8** |

- 이미지가 같아도 라벨이 안 맞으면 로짓이 낮아져, 조건을 어긴 가짜를 가려낼 수 있음

## 3. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/gan_cgan_practice.ipynb)

```python
self.label_emb = nn.Embedding(num_classes, embed_dim)        # 라벨(0~9) → 50칸 벡터를 찾는 표
h = torch.cat([z, self.label_emb(y)], dim=1)                 # 잡음 100칸 + 라벨 50칸 = 150칸 (조건을 넣는 자리)
h = self.fc(h).view(-1, 256, 7, 7)                           # 완전 연결층 뒤 256×7×7 모양으로

self.embed = SN(nn.Embedding(num_classes, ch * 4))           # 판별자용 라벨 표 (특징과 같은 256칸)
real_score = self.linear(h)                                  # 진짜 같은가 점수 (B,1)
label_score = (self.embed(y) * h).sum(dim=1, keepdim=True)   # 특징과 라벨 임베딩의 내적 = 라벨에 맞는가 점수
return real_score + label_score                              # 두 점수를 더해 로짓 하나로

z = torch.randn(4, LATENT_DIM, device=device)                # 잡음 4개
y = torch.tensor([0, 1, 2, 3], device=device)                # 라벨 4개
print("출력 모양:", tuple(G(z, y).shape))                    # 생성자 출력 모양
```

```
출력 모양: (4, 1, 28, 28)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
