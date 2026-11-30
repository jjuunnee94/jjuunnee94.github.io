---
title: "해상도 복원 기법 정리: Up-Sampling"
date: 2026-11-30 20:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, segmentation, upsampling, interpolation, transposed-convolution, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: false
---

## 1. 업샘플링(Up-Sampling)이 필요한 이유

- **해상도 축소 발생**: 합성곱과 풀링(Pooling)을 거치며 특징 맵의 가로·세로 크기가 작아지지만, 세그멘테이션처럼 픽셀 단위 출력이 필요한 태스크에서는 **원래 해상도로 되돌리는 과정**이 필요
- **공간 정보 복원**: 줄어든 공간 크기를 키워 픽셀 위치별 예측 해상도를 확보하기 위해 사용

## 2. 고정 규칙 기반 업샘플링 (학습 파라미터 없음)

- **최근접 이웃 보간법(Nearest Neighbor)**: 가장 가까운 주변 픽셀 값을 그대로 복사해 채우는 방식으로 연산이 단순하고 빠르지만 경계가 각져 보일 수 있음
- **이중 선형 보간법(Bilinear Interpolation)**: 주변 픽셀들의 거리 가중 평균을 이용해 값을 부드럽게 채우는 방식으로, 최근접 이웃보다 매끄러운 결과를 제공
- **풀링 인덱스 기반 복원(Unpooling)**: 최대 풀링(Max Pooling) 당시 기록해 둔 위치 정보를 활용해 해당 자리에 값을 되돌려 놓는 방식

## 3. 학습 기반 업샘플링

- **전치 합성곱(Transposed Convolution)**: 학습 가능한 커널 가중치를 사용해 저해상도 특징 맵을 고해상도 공간으로 투영하며 해상도를 키우는 방식
- **특징**: 네트워크 학습 과정에서 공간 복원 패턴 자체를 함께 최적화할 수 있으나, 커널 크기와 보폭(Stride) 설정에 따라 격자무늬(Checkerboard) artifact가 나타날 수 있음

## 4. 🔍[비교] 주요 업샘플링 방식 요약

| 구분 | 학습 파라미터 유무 | 대표 방식 | 특징 요약 |
|:---:|:---:|:---:|:---|
| **보간법(Interpolation)** | 없음 | Nearest Neighbor, Bilinear | 규칙 기반 계산으로 빠르며, Bilinear가 더 부드러움 |
| **언풀링(Unpooling)** | 없음 | Max Unpooling | 풀링 위치 정보를 활용해 값 위치를 복원 |
| **전치 합성곱** | **있음** | Transposed Convolution | 학습으로 복원 필터를 조정 가능, 설정에 따라 격자 패턴 주의 |

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
