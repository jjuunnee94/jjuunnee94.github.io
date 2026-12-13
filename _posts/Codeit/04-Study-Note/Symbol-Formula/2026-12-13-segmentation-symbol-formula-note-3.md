---
title: "Segmentation 기호 및 공식 정리 3"
date: 2026-12-13 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, segmentation, symbol, formula, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

#### 🔍[기호] Mask R-CNN 기호 · 이름 · 뜻

| 기호 | 이름 | 뜻 |
|:---:|:---:|:---:|
| **$L_{cls}$, $L_{box}$, $L_{mask}$** | **분류, 박스, 마스크 손실** | 세 작업의 손실 |
| **$K$** | **클래스 수** | RoI마다 마스크를 $K$장 예측 |
| **$R$** | **RoI 수** | 후보 영역의 개수 |
| **$(x_a,y_a,w_a,h_a)$** | **앵커 박스** | 중심 좌표, 폭, 높이 |
| **$(x,y,w,h)$** | **예측 박스** | 중심 좌표, 폭, 높이 |
| **$t_x,t_y,t_w,t_h$** | **박스 변환값** | 앵커 대비 이동·크기 비율 |
| **$d$** | **차이** | 예측과 실제의 차이 |
| **$M$**, **$y_m$**, **$p_m$** | **마스크 픽셀 수, 정답, 예측 확률** | 마스크 픽셀 $m$의 값 |
| **$w_{ij}$** | **보간 가중치** | 이웃 칸 $(i,j)$의 가중치 |

#### 📍[공식] 총손실 · 박스 변환 · 마스크 손실 · 보간

- **총손실** (세 손실의 합)
  - 총손실 = 분류 손실 + 박스 손실 + 마스크 손실

$$ L=L_{cls}+L_{box}+L_{mask} $$

- **박스 변환값** (앵커를 기준으로 한 이동과 크기 비율)
  - 이동 = (중심 차이) / 앵커 크기, 크기 = log(예측 크기 / 앵커 크기)

$$ t_x=\frac{x-x_a}{w_a},\quad t_y=\frac{y-y_a}{h_a},\quad t_w=\log\frac{w}{w_a},\quad t_h=\log\frac{h}{h_a} $$

- **Smooth L1** (박스 손실, 차이 $d$)
  - 차이가 작으면 제곱, 크면 절댓값 − 0.5

$$ \mathrm{smooth}_{L1}(d)=0.5\,d^2\ (\lvert d\rvert<1),\quad \mathrm{smooth}_{L1}(d)=\lvert d\rvert-0.5\ (\lvert d\rvert\ge1) $$

- **마스크 손실** (이진 교차 엔트로피, 정답 클래스의 마스크만)
  - 손실 = −(정답 × log 확률 + (1 − 정답) × log(1 − 확률))의 픽셀 평균

$$ L_{mask}=-\frac{1}{M}\sum_{m=1}^{M}\left[y_m\log p_m+(1-y_m)\log(1-p_m)\right] $$

- **RoIAlign 보간** (샘플 포인트 값)
  - 값 = 이웃 4칸 각각 (가중치 × 값)의 합, 가중치 = 가로 비율 × 세로 비율

$$ f(x,y)=\sum_{i,j}w_{ij}\,f(Q_{ij}),\quad w_{ij}=(1-dx)(1-dy)\ \text{등} $$

- **FPN 특징 맵 크기와 마스크 출력 모양** (간격 $s$)
  - 한 변 = 입력 한 변 / 간격, 마스크 = (RoI 수, 클래스 수, 28, 28)

$$ \frac{\text{입력 한 변}}{s},\qquad (R,\,K,\,28,\,28) $$

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
