---
title: "Generative Model - 16. Pix2Pix 개요와 목적함수"
date: 2027-01-20 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, pix2pix, cgan, image-to-image, l1-loss, adversarial-loss, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Pix2Pix 개요
- 이미지 투 이미지 번역: 한 도메인의 이미지를 다른 도메인의 이미지로 변환 (스케치 → 사진, 지도 → 항공사진)
- 원본의 구조는 유지하고 스타일만 목표 도메인에 맞게 바꿈
- 학습 데이터는 **짝**: 소스 이미지 $x$와 정답인 타깃 이미지 $y$가 한 쌍
- 짝이 필요한 이유: 생성 이미지를 정답과 같은 위치끼리 비교해야 L1 손실을 계산할 수 있음
- cGAN에서 조건이 라벨(숫자 하나)에서 **이미지 한 장**으로 바뀐 것

| 모델 | 생성자 입력 | 판별자 입력 |
|:---:|:---:|:---:|
| GAN | 잡음 $z$ | 이미지 $x$ |
| cGAN | 잡음 $z$ + 라벨 $y$ | 이미지 $x$ + 라벨 $y$ |
| Pix2Pix | 소스 이미지 $x$ | 소스 $x$와 이미지 $y$(또는 $\hat y$)의 **쌍** |

- 생성자는 $\hat y=G(x)$를 만들고, 판별자는 $(x,y)$ 쌍이 진짜인지 $(x,\hat y)$ 쌍이 가짜인지 구분

## 2. 목적함수
| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 적대적 손실 | 진짜 쌍의 log 판별값 평균 + 가짜 쌍의 log(1−판별값) 평균 | $L_{cGAN}=\mathbb{E}[\log D(x,y)]+\mathbb{E}[\log(1-D(x,G(x,z)))]$ |
| L1 손실 | 타깃과 생성 이미지의 픽셀 차이 절댓값의 합 | $L_{L1}=\mathbb{E}\left[\|y-G(x)\|_1\right]$ |
| 전체 목적함수 | 적대적 손실 + 가중치 × L1 손실 | $\min_G\max_D\ L_{cGAN}+\lambda L_{L1}$ |

- 가중치($\lambda$)가 클수록 정답과의 일치를 더 중시
- L1 손실은 **생성자에게만** 붙음. 판별자는 진짜/가짜만 구분하므로 무관

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
