---
title: "Generative Model - 08. KL 발산과 교차 엔트로피, 정규분포의 KL"
date: 2027-01-12 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, vae, kl-divergence, cross-entropy, entropy, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 교차 엔트로피와의 관계

- KL 발산 = 교차 엔트로피 − $P$의 엔트로피, 즉 $Q$가 $P$에 비해 얼마나 비효율적인지

$$ H(P,Q)=H(P)+D_{KL}(P\|Q) $$

$$ D_{KL}(P\|Q)=\underbrace{-\sum P\log Q}_{\text{교차 엔트로피}}-\underbrace{\left(-\sum P\log P\right)}_{\text{엔트로피}} $$

- $P$의 엔트로피는 고정값이라 교차 엔트로피를 줄이는 것과 KL을 줄이는 것은 같은 일

📍[예시] 실제 분포 $P=(0.5,\,0.3,\,0.2)$, 근사 분포 $Q=(0.4,\,0.4,\,0.2)$, KL 발산 0.0253

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 엔트로피 $H(P)$ | $-\sum P\log P$ | **1.0297** |
| 교차 엔트로피 $H(P,Q)$ | $-\sum P\log Q$ | **1.0549** |
| 관계 확인 | $1.0297+0.0253$ | **1.0549** |

## 2. 정규분포일 때의 KL

- 인코더 분포가 정규분포이고 $p(z)=N(0,I)$이면 KL을 식으로 바로 계산 가능

| 식 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **정규분포 KL** | −½ × (1 + 로그 분산 − 평균² − 분산)을 잠재 칸마다 더함 | $D_{KL}=-\dfrac12\sum\left(1+\log\sigma^2-\mu^2-\sigma^2\right)$ |

📍[예시] 한 칸짜리 잠재 공간

| 평균(μ), 분산(σ²) | 계산 | KL |
|:---:|:---:|:---:|
| 0.5, 0.25 | $-\tfrac12(1-1.3863-0.25-0.25)$ | **0.443** |
| 0, 1 | $-\tfrac12(1+0-0-1)$ | **0** |
| 1, 1 | $-\tfrac12(1+0-1-1)$ | **0.5** |

- 평균 0, 분산 1이면 사전 분포와 같아 KL이 0, 평균이 멀어지거나 분산이 달라지면 KL이 커짐

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
