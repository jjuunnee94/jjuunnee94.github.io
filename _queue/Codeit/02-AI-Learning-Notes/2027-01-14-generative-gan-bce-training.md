---
title: "Generative Model - 10. GAN 구현 규칙과 학습 코드"
date: 2027-01-14 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, gan, bce, detach, training-loop, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 구현 규칙 (BCE)
- 판별자 출력은 로짓(점수). `BCEWithLogitsLoss`가 시그모이드로 확률 $p$를 만든 뒤 이진 교차 엔트로피를 계산: 정답 1이면 $-\log p$, 정답 0이면 $-\log(1-p)$
- 하나의 손실 함수로 두 손실을 만들고, 차이는 **정답**뿐

| 손실 | 진짜의 정답 | 가짜의 정답 |
|:---:|:---:|:---:|
| 판별자 손실 | 1 | **0** |
| 생성자 손실 | (안 씀) | **1** |

- 판별자를 갱신할 때는 `fake.detach()`로 가짜를 계산 그래프에서 떼어 기울기가 생성자까지 흘러가지 않게 함
- 생성자를 갱신할 때는 `D(fake)`를 그대로 써서 판별자를 거쳐 기울기를 받음
- 📍[예시] 첫 스텝은 판별값이 둘 다 0.5라 $L_D=2\log2=1.386$, $L_G=\log2=0.693$

## 2. 💻 [코드]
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
