---
title: "Image Classification 기호 및 공식 정리 1"
date: 2026-11-29 17:30:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, classification, symbol, formula, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

#### 🔍[기호] 주제 기호 · 이름 · 뜻

| 기호 | 이름 | 뜻 |
|:---:|:---:|:---:|
| $C$ | **채널 수** | 층의 채널 개수 |
| $k$ | **커널 크기** | 커널 한 변의 칸 수 |
| $x$ | **입력** | 층 묶음의 첫 입력 |
| $\mathcal{H}(x)$ | **목표 함수** | 층들이 근사할 함수 |
| $F(x)$ | **잔차 함수** | 목표와 입력의 차이 |
| $y$ | **출력** | 묶음의 결과 |
| $A^k$ | **특징 맵** | $k$번째 채널 맵 |
| $Z$ | **픽셀 수** | 특징 맵 칸 수($H \times W$) |
| $w^c_k$ | **클래스 가중치** | 클래스 $c$에 대한 $k$채널 가중치 |
| $y^c$ | **클래스 점수** | 클래스 $c$의 점수 |
| $\alpha^c_k$ | **채널 중요도** | 기울기의 평균 |

#### 📍[공식] 모델 구조

- **3×3 두 층 vs 5×5 한 층** (같은 시야, 채널 $C$ 유지)
  - 파라미터 = 층 수 × 커널² × 채널²

$$2\cdot3^2C^2=18C^2<5^2C^2=25C^2$$

- **합성곱 연산량** (곱셈 수, stride 1, SAME)
  - 연산량 = 출력 세로 × 출력 가로 × 출력 채널 × 커널² × 입력 채널

$$M=H\,W\,C_{out}\,k^2\,C_{in}$$

- **잔차 연결** (항등이면 $F(x)=0$)
  - 출력 = 잔차 함수 + 입력

$$y=F(x)+x,\quad F(x)=\mathcal{H}(x)-x$$

#### 📍[공식] 설명 가능한 AI

- **CAM** (GAP 뒤 가중치 사용)
  - CAM = (클래스 가중치 × 특징 맵)의 채널 합

$$M_c(i,j)=\sum_k w^c_k\,A^k_{ij}$$

- **Grad-CAM** (양의 영향만)
  - 채널 중요도 = 기울기의 공간 평균, 맵 = ReLU(중요도 × 특징 맵의 합)

$$\alpha^c_k=\frac1Z\sum_{i,j}\frac{\partial y^c}{\partial A^k_{ij}},\quad L^c=\mathrm{ReLU}\Big(\sum_k\alpha^c_kA^k\Big)$$

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
