---
title: "Segmentation - 16. 손실과 평가 지표, IoU와 Dice"
date: 2026-12-28 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, segmentation, loss, metric, iou, dice, miou, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 손실과 지표 한눈에

| 이름 | 무엇을 보나 | 쓰는 곳 |
|:---:|:---:|:---:|
| **CE**(교차 엔트로피) | 픽셀마다 정답 클래스에 준 확률, 분류의 CE를 픽셀 수만큼 평균 | 학습 손실, 평가 |
| **Dice Loss** | 클래스마다 예측과 정답이 겹친 비율을 1에서 뺀 값, 클래스마다 따로 계산해 평균하므로 **작은 클래스도 같은 몫** | 학습 손실, 평가 |
| **IoU** | 클래스마다 겹침 / 합집합, 클래스 평균이 **mIoU** | 성능 보고 |
| 픽셀 정확도 | 맞힌 픽셀 / 전체 픽셀 | 참고만 (배경이 많으면 부풀려진다) |

- 학습 손실은 보통 CE + Dice Loss를 더해 쓴다: CE는 픽셀 하나하나를 정확히, Dice는 작은 클래스를 놓치지 않게 밀어 준다

## 2. IoU와 Dice

- 클래스 하나에 대해: 정답 픽셀 수($B$), 예측 픽셀 수($A$), 겹친 픽셀 수($I$)
- 합집합 = $A + B - I$

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| IoU | 겹침 / (예측 + 정답 − 겹침) | $\mathrm{IoU}=\dfrac{I}{A+B-I}$ |
| Dice | 2 × 겹침 / (예측 + 정답) | $\mathrm{Dice}=\dfrac{2I}{A+B}$ |
| mIoU | 클래스별 IoU의 평균 | $\mathrm{mIoU}=\dfrac{1}{C}\sum_{c=1}^{C}\mathrm{IoU}_c$ |
| Dice와 IoU의 관계 | | $\mathrm{Dice}=\dfrac{2\,\mathrm{IoU}}{1+\mathrm{IoU}}$ |

- 정답이 나타나지 않은 클래스는 IoU를 계산할 수 없어(0/0) 평균에서 뺀다
- 평가는 이미지 한 장씩이 아니라 **데이터 전체의 겹침을 모아** 클래스별 IoU를 계산한다 (혼동 행렬을 누적)

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
