---
title: "Generative Model 기호 및 공식 정리 1"
date: 2026-12-23 17:30:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, generative-model, symbol, formula, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

#### 🔍[기호] 생성 모델·VAE 기호 · 이름 · 뜻

| 기호 | 이름 | 뜻 |
|:---:|:---:|:---:|
| **$x$** | **샘플** | 관측한 데이터 (이미지 한 장) |
| **$y$** | **레이블** | 샘플의 정답 (클래스) |
| **$P_{data}$** | **데이터 분포** | 샘플을 만든 실제 규칙 (알 수 없음) |
| **$P_{model}$** | **모델 분포** | $P_{data}$를 흉내 내는 모델의 규칙 |
| **$z$** | **잠재 벡터** | 저차원 잠재공간의 한 점 |
| **$\mu$, $\sigma$** | **평균, 표준편차** | 분포의 중심, 퍼진 정도 |
| **$\varepsilon$** | **표준정규 난수** | $N(0,1)$에서 뽑은 무작위 값 |
| **$q(z \mid x)$** | **인코더 분포** | 샘플 $x$가 매핑되는 잠재분포 |
| **$p(z)$** | **사전 분포** | 정해 둔 목표 분포, 보통 $N(0, I)$ |
| **$\beta$** | **KL 가중치** | KL 발산 항의 비중 |

#### 📍[공식] 판별 모델과 생성 모델

- **판별 모델** (샘플이 주어졌을 때 레이블의 확률)
  - 레이블 확률 = 샘플이 주어졌을 때 레이블이 나올 확률

$$ P(y \mid x) $$

- **생성 모델** (샘플 자체가 나올 확률)

$$ P(x) $$

- **조건부 생성 모델** (레이블 $y$를 지정해 샘플 $x$ 생성)

$$ P(x \mid y) $$

- **생성 목표** (모델 분포에서 샘플링)
  - 모델 분포(P_model) ≈ 데이터 분포(P_data)

$$ P_{model} \approx P_{data}, \quad x_{new} \sim P_{model} $$

#### 📍[공식] 정규분포

- **정규분포 밀도** (평균 $\mu$ 주변에 모이는 종 모양)

$$ f(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right) $$

- **다변량 정규분포** (공분산을 대각행렬로 두면 차원별 정규분포의 곱)
  - 다변량 밀도 = 차원($i$)별 정규분포 밀도의 곱

$$ f(\mathbf{x})=\prod_{i=1}^{k}f(x_i;\mu_i,\sigma_i^2) $$

#### 📍[공식] VAE

- **재매개변수화** (난수를 밖으로 빼 역전파 가능)
  - 잠재 벡터(z) = 평균(μ) + 표준편차(σ) × 표준정규 난수(ε)

$$ z=\mu+\sigma\cdot\varepsilon, \quad \varepsilon\sim N(0,1) $$

- **로그 분산** (인코더가 $\log\sigma^2$ 출력)

$$ \sigma^2=\exp(\log\sigma^2) $$

- **VAE 손실**
  - 손실 = 재구성 손실 + KL 가중치(β) × KL 발산

$$ \text{Loss}=\text{Recon}+\beta\,D_{KL}\big(q(z\mid x)\,\|\,p(z)\big) $$

- **KL 발산** (실제 분포 $P$, 근사 분포 $Q$)

$$ D_{KL}(P\|Q)=\sum_x P(x)\log\frac{P(x)}{Q(x)} $$

- **교차 엔트로피 관계**
  - 교차 엔트로피 = 엔트로피 + KL 발산

$$ H(P,Q)=H(P)+D_{KL}(P\|Q) $$

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
