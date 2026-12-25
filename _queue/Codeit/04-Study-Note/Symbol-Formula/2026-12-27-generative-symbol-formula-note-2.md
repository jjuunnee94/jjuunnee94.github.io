---
title: "Generative Model 기호 및 공식 정리 2"
date: 2026-12-27 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, generative-model, symbol, formula, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

#### 🔍[기호] GAN·cGAN·평가 기호 · 이름 · 뜻

| 기호 | 이름 | 뜻 |
|:---:|:---:|:---:|
| **$G$** | **생성자** | 잡음에서 가짜 이미지를 만드는 신경망 |
| **$D$** | **판별자** | 이미지가 진짜일 확률 $D(x)$를 내는 신경망 |
| **$z$** | **잡음 벡터** | $p(z)$(예: 표준정규분포)에서 뽑은 무작위 값 |
| **$G(z)$** | **가짜 샘플** | 생성자가 만든 이미지 ($\hat{x}$) |
| **$\mathbb{E}$** | **기댓값** | 샘플 평균 |
| **$L_D$, $L_G$** | **판별자 손실, 생성자 손실** | 각 신경망이 줄이는 값 |
| **$y$** | **조건** | cGAN에서 넣는 레이블 |
| **$\mu_i$, $\Sigma_i$** | **특징 평균, 특징 공분산** | 진짜(1)·생성(2) 묶음의 Inception 특징 통계 |
| **$\text{Tr}$** | **대각합** | 행렬 대각 원소의 합 |

#### 📍[공식] GAN

- **목적 함수** (판별자는 키우고 생성자는 줄이는 미니맥스 게임)
  - 값 = 진짜 $x$의 log 판별값의 평균 + 가짜 $G(z)$의 log(1 − 판별값)의 평균

$$ \min_G\max_D V(D,G)=\mathbb{E}_{x\sim p_{data}}[\log D(x)]+\mathbb{E}_{z\sim p(z)}[\log(1-D(G(z)))] $$

- **판별자 손실** (진짜는 1, 가짜는 0에 가깝게)

$$ L_D=-\left(\mathbb{E}_{x\sim p_{data}}[\log D(x)]+\mathbb{E}_{z\sim p(z)}[\log(1-D(G(z)))]\right) $$

- **생성자 손실** (실무 형태: 가짜를 1로 판정받도록)

$$ L_G=-\mathbb{E}_{z\sim p(z)}[\log D(G(z))] $$

- **생성자 손실** (원 논문 형태)

$$ L_G'=\mathbb{E}_{z\sim p(z)}[\log(1-D(G(z)))] $$

#### 📍[공식] cGAN

- **조건부 목적 함수** (판별자와 생성자에 조건 $y$를 함께 입력)

$$ \min_G\max_D V(D,G)=\mathbb{E}_{x}[\log D(x\mid y)]+\mathbb{E}_{z}[\log(1-D(G(z\mid y)))] $$

#### 📍[공식] 평가

- **FID** (평균 차이 + 퍼짐 차이, 낮을수록 좋음)

$$ \text{FID}=\|\mu_1-\mu_2\|^2+\text{Tr}\left(\Sigma_1+\Sigma_2-2(\Sigma_1\Sigma_2)^{1/2}\right) $$

- **조건 정확도** (높을수록 좋음)
  - 조건 정확도 = 요청한 숫자로 읽힌 장수 ÷ 전체 장수

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
