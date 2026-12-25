---
title: "Generative Model - 05. GAN 구조와 목적함수"
date: 2026-12-27 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, gan, generator, discriminator, minimax, bce, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. GAN 구조
- GAN(2014): 두 신경망이 경쟁하며 학습하는 생성 모델
- 생성자 $G$: 잡음 $z$ → 가짜 이미지 $G(z)$. 판별자가 진짜라고 믿게 하는 것이 목표
- 판별자 $D$: 이미지 → 진짜일 확률 $D(x)$ (0~1). 진짜는 1, 가짜는 0으로 구분하는 것이 목표
- 두 목표가 정반대라서 **미니맥스 게임**: 판별자는 식을 키우고(max), 생성자는 줄임(min)
- 한 배치마다 판별자 1회, 생성자 1회를 번갈아 갱신

## 2. 목적함수와 손실
- 실제 식에는 기댓값($\mathbb{E}$, 평균)이 붙지만, 샘플 하나로 보면 아래처럼 단순해짐

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 판별자 손실 | −(진짜의 log 판별값 + 가짜의 log(1−판별값)) | $L_D=-\left(\log D(x)+\log(1-D(G(z)))\right)$ |
| 생성자 손실(실무) | −(가짜의 log 판별값) | $L_G=-\log D(G(z))$ |
| 생성자 손실(원 논문) | 가짜의 log(1−판별값) | $L_G'=\log(1-D(G(z)))$ |

- 📍[예시] $D(x)=0.9$, $D(G(z))=0.2$일 때 (자연로그)

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 진짜 항 | $\log0.9$ | **−0.1054** |
| 가짜 항 | $\log(1-0.2)=\log0.8$ | **−0.2231** |
| 판별자 손실 | $-(-0.1054-0.2231)$ | **0.3285** |
| 생성자 손실(실무) | $-\log0.2$ | **1.6094** |
| 생성자 손실(원 논문) | $\log0.8$ | **−0.2231** |

- 생성자가 나아져 $D(G(z))=0.6$이 되면 실무 형태는 $-\log0.6=$ **0.5108**, 원 논문 형태는 $\log0.4=$ **−0.9163**으로 둘 다 감소. 방향은 같고 곡선 모양만 다름
- 실무 형태를 쓰는 이유: 학습 초반 $D(G(z))\approx0$에서 $\log(1-D)$ 곡선은 평평해 기울기가 작고, $-\log D$ 곡선은 가팔라 생성자가 배울 신호가 큼

## 3. 구현 규칙 (BCE)
- 판별자 출력은 로짓(점수). `BCEWithLogitsLoss`가 시그모이드로 확률 $p$를 만든 뒤 이진 교차 엔트로피를 계산: 정답 1이면 $-\log p$, 정답 0이면 $-\log(1-p)$
- 하나의 손실 함수로 두 손실을 만들고, 차이는 **정답**뿐

| 손실 | 진짜의 정답 | 가짜의 정답 |
|:---:|:---:|:---:|
| 판별자 손실 | 1 | **0** |
| 생성자 손실 | (안 씀) | **1** |

- 판별자를 갱신할 때는 `fake.detach()`로 가짜를 계산 그래프에서 떼어 기울기가 생성자까지 흘러가지 않게 함
- 생성자를 갱신할 때는 `D(fake)`를 그대로 써서 판별자를 거쳐 기울기를 받음
- 📍[예시] 첫 스텝은 판별값이 둘 다 0.5라 $L_D=2\log2=1.386$, $L_G=\log2=0.693$

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/gan_cgan_practice.ipynb)

```python
criterion = nn.BCEWithLogitsLoss()                     # 시그모이드 + 이진 교차 엔트로피

logit = torch.tensor([2.0])                            # 판별자 점수 하나
p = torch.sigmoid(logit)                               # 점수를 확률로 변환
print("p =", round(p.item(), 3))                       # 확률 출력
print("정답 1:", round(criterion(logit, torch.ones(1)).item(), 4))   # 정답이 1일 때 손실
print("정답 0:", round(criterion(logit, torch.zeros(1)).item(), 4))  # 정답이 0일 때 손실

def gan_step(G, D, opt_G, opt_D, real):
    b = real.size(0)                                   # 이번 배치의 장수
    z = torch.randn(b, LATENT_DIM, device=device)      # 잡음 벡터 b개
    fake = G(z)                                        # 가짜 이미지 생성

    d_real = D(real)                                   # 진짜 이미지의 점수
    d_fake = D(fake.detach())                          # 가짜 점수, 생성자와 연결 끊음
    loss_D = criterion(d_real, torch.ones_like(d_real)) + criterion(d_fake, torch.zeros_like(d_fake))  # 진짜 1, 가짜 0
    opt_D.zero_grad()                                  # 판별자 이전 기울기 지우기
    loss_D.backward()                                  # 판별자 기울기 계산
    opt_D.step()                                       # 판별자 가중치 갱신

    loss_G = criterion(D(fake), torch.ones_like(D(fake)))  # 가짜를 1로 판정받도록
    opt_G.zero_grad()                                  # 생성자 이전 기울기 지우기
    loss_G.backward()                                  # 생성자 기울기 계산
    opt_G.step()                                       # 생성자 가중치 갱신
    return loss_D.item(), loss_G.item()                # 손실을 숫자로 반환
```

```
p = 0.881
정답 1: 0.1269
정답 0: 2.1269
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
