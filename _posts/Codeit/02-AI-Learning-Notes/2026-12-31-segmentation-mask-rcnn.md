---
title: "Segmentation - 19. Instance Segmentation과 Mask R-CNN"
date: 2026-12-31 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, segmentation, instance-segmentation, mask-rcnn, rpn, roialign, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Semantic과 Instance의 차이

| 항목 | Semantic | Instance |
|:---:|:---:|:---:|
| 출력 목표 | 모든 픽셀의 클래스 라벨 (개체 구분 X) | 객체를 탐지한 뒤 **인스턴스별 개별 마스크** |
| 네트워크 구조 | FCN 기반, End-to-End 픽셀 분류 (Softmax) | Faster R-CNN 같은 검출 네트워크 + **마스크 분기**(RoI 기반 이진 마스크) |
| 정밀한 위치 정보 | 전체 픽셀 분류라 경계 정렬은 상대적으로 덜 중요 | 정확한 경계·분할을 위해 **RoIAlign** 사용 |
| 학습 전략 | 픽셀 단위 다중 클래스 교차 엔트로피 | 다중 작업 손실 (분류, 박스 회귀, 마스크를 동시에 최적화) |

## 2. Mask R-CNN 핵심

- Faster R-CNN을 **확장**: 객체 위치(박스)와 클래스에 더해 픽셀 단위 마스크까지 한 모델이 예측
- Faster R-CNN: RoI(Region of Interest, 객체 후보 영역)마다 분류와 박스 회귀
- Mask R-CNN: 여기에 **마스크 분기(branch)**를 추가해 RoI마다 픽셀 단위 이진 마스크를 예측
- 다중 작업 학습(Multi-Task Learning): 분류 + 박스 회귀 + 마스크 예측을 동시에 수행
- 독립적 마스크 예측: 클래스는 분류 단계에서 이미 정해지므로, 마스크는 클래스마다 **독립적으로 이진 마스크**를 예측해 서로 간섭이 없다
- 기존 검출 구조를 그대로 두고 분기를 더하는 방식이라 키포인트 검출(자세 추정) 등으로 확장하기 쉽다
- 추론 속도는 약 5 fps

## 3. 구조

| 구성 | 하는 일 |
|:---:|:---:|
| **백본**(Backbone) | ResNet, ResNeXt 등 합성곱 신경망 + FPN으로 이미지에서 특징 추출 |
| **RPN**(영역 제안 네트워크) | 객체 후보 영역(Proposal)을 생성, Faster R-CNN과 동일 |
| **RoIAlign** | 후보 영역마다 특징 맵에서 정보를 뽑아 고정 크기로 정렬 (RoIPool의 개선판, 21편) |
| **헤드**(Head) | RoI 특징으로 분류, 박스 회귀, 마스크 예측 세 가지를 수행 |

- 분류와 박스 회귀: Fast R-CNN의 FC 레이어 헤드
- 마스크 예측: 작은 FCN(Fully Convolutional Network)으로 구현되어 객체의 공간 배치를 그대로 유지

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
