---
title: "Segmentation - 22. Mask R-CNN 손실"
date: 2026-12-13 22:30:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, segmentation, mask-rcnn, multi-task-loss, smooth-l1, binary-cross-entropy, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 손실: 세 가지의 합

- Mask R-CNN은 다중 작업 손실을 동시에 최적화

$$ L=L_{cls}+L_{box}+L_{mask} $$

| 손실 | 방식 | 목표 |
|:---:|:---:|:---:|
| 분류 손실($L_{cls}$) | Softmax 교차 엔트로피 | RoI가 올바른 클래스인지 |
| 박스 회귀 손실($L_{box}$) | Smooth L1 | 예측 박스와 실제 박스 사이의 차이 최소화 |
| 마스크 손실($L_{mask}$) | 픽셀별 **이진** 교차 엔트로피 | RoI의 **정답 클래스에 해당하는 마스크만** 계산 |

- 마스크는 RoI마다 클래스 수($K$)개를 예측하지만 정답 클래스 한 장만 손실에 쓰므로, 클래스끼리 경쟁하지 않는다
- 예측된 고정 크기 마스크(예: $28 \times 28$)와 정답을 픽셀별로 비교

- **Smooth L1** (예측과 실제의 차이 $d$): 차이가 작으면 제곱, 크면 절댓값 − 0.5

$$ \mathrm{smooth}_{L1}(d)=0.5\,d^2\quad(\lvert d\rvert<1),\qquad \mathrm{smooth}_{L1}(d)=\lvert d\rvert-0.5\quad(\lvert d\rvert\ge 1) $$

- **이진 교차 엔트로피** (마스크 픽셀 수($M$), 정답($y_m$), 예측 확률($p_m$)): −(정답 × log 확률 + (1−정답) × log(1−확률))의 픽셀 평균

$$ L_{mask}=-\frac{1}{M}\sum_{m=1}^{M}\left[y_m\log p_m+(1-y_m)\log(1-p_m)\right] $$

📍[예시] 마스크 픽셀 수($M$) = 4, 정답($y$) = 1, 1, 0, 0, 예측 확률($p$) = 0.9, 0.6, 0.2, 0.3

| 픽셀 | 정답 | 확률 | 계산 | 결과 |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 0.9 | $-\ln 0.9$ | 0.105 |
| 2 | 1 | 0.6 | $-\ln 0.6$ | 0.511 |
| 3 | 0 | 0.2 | $-\ln(1-0.2)$ | 0.223 |
| 4 | 0 | 0.3 | $-\ln(1-0.3)$ | 0.357 |
| **평균** | | | $1.196/4$ | **0.299** |

| Smooth L1 | 차이 $d$ | 계산 | 결과 |
|:---:|:---:|:---:|:---:|
| 작은 차이 | 0.4 | $0.5 \times 0.4^2$ | **0.08** |
| 큰 차이 | 2.5 | $2.5 - 0.5$ | **2.0** |

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
