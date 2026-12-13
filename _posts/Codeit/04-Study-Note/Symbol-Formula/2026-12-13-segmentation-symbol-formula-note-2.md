---
title: "Segmentation 기호 및 공식 정리 2"
date: 2026-12-13 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, segmentation, symbol, formula, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

#### 🔍[기호] U-Net · 평가 지표 기호 · 이름 · 뜻

| 기호 | 이름 | 뜻 |
|:---:|:---:|:---:|
| **$i$**, **$O$** | **입력 크기, 출력 크기** | 한 변의 길이 |
| **$w(x)$** | **픽셀 가중치** | 픽셀 $x$의 손실에 곱하는 값 |
| **$w_c(x)$** | **클래스 보정 가중치** | 드문 클래스에 더 큰 값 |
| **$d_1$, $d_2$** | **경계까지의 거리** | 가장 가까운, 두 번째로 가까운 경계 |
| **$\ell(x)$** | **정답 클래스** | 픽셀 $x$의 실제 클래스 번호 |
| **$p_{\ell(x)}(x)$** | **정답 클래스 확률** | 픽셀 $x$를 정답 클래스로 예측한 확률 |
| **$C$** | **클래스 수** | 분류할 종류의 개수 |
| **$w_0$, $\sigma$** | **경계 강조 세기, 폭** | 설정 상수 |
| **$A$**, **$B$**, **$I$** | **예측 수, 정답 수, 겹침** | 클래스 하나의 픽셀 수 |
| **$s$** | **스무딩 상수** | 분모 0 방지용 작은 값 |
| **$f_k$**, **$w_k$** | **클래스 비율, 클래스 가중치** | 클래스 $k$의 픽셀 비율, 손실 배율 |

#### 📍[공식] U-Net 크기 · 경계 가중 손실 · 지표

- **U-Net 크기 변화** (패딩 없는 원 논문 방식)
  - $3\times3$ 합성곱: 출력 = 입력 − 2, 최대 풀링: 출력 = 입력 / 2, 업컨볼루션: 출력 = 입력 × 2

$$ O=i-2,\qquad O=\frac{i}{2},\qquad O=2i $$

- **경계 가중 손실** (좁은 틈일수록 가중치 증가)
  - 손실 = −(가중치 × log 정답 클래스 확률)의 합, 가중치 = 클래스 보정 + 경계 강조 × 틈이 좁을수록 커지는 값

$$ E=-\sum_{x}w(x)\log p_{\ell(x)}(x),\quad w(x)=w_c(x)+w_0\exp\left(-\frac{(d_1+d_2)^2}{2\sigma^2}\right) $$

- **IoU · Dice · mIoU** (클래스 하나)
  - IoU = 겹침 / (예측 + 정답 − 겹침), Dice = 2 × 겹침 / (예측 + 정답)

$$ \mathrm{IoU}=\frac{I}{A+B-I},\quad \mathrm{Dice}=\frac{2I}{A+B},\quad \mathrm{Dice}=\frac{2\,\mathrm{IoU}}{1+\mathrm{IoU}} $$

- **Dice Loss와 총손실** (클래스 수 $C$)
  - Dice Loss = 1 − 클래스별 Dice(스무딩 포함)의 평균, 총손실 = CE + Dice Loss

$$ \mathcal{L}_{\mathrm{Dice}}=1-\frac{1}{C}\sum_{c}\frac{2I_c+s}{A_c+B_c+s},\quad \mathcal{L}=\mathrm{CE}+\mathcal{L}_{\mathrm{Dice}} $$

- **클래스 가중치** (평균이 1이 되도록 정규화)
  - 가중치 = (1/√클래스 비율) / 그 평균

$$ w_k=\frac{1/\sqrt{f_k}}{\frac{1}{C}\sum_{j}1/\sqrt{f_j}} $$

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
