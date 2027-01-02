---
title: "Segmentation - 01. 이미지 분할 개요"
date: 2026-12-13 12:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, segmentation, segmentation-types, semantic-segmentation, instance-segmentation, panoptic, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 분류·검출·분할

- 사진 한 장에 답을 **어떤 단위로 내는지**가 다르다
- 픽셀(pixel): 사진을 이루는 가장 작은 점 한 칸
- 클래스(class): 분류할 종류(고양이, 소파, 배경 등), 클래스 수는 $C$
- 마스크(mask): 높이($H$)×너비($W$) 크기이고 칸마다 클래스 번호가 들어 있는 지도

| 태스크 | 답의 단위 | 답의 모양 | 예 (고양이 2마리가 소파에 앉은 사진) |
|:---:|:---:|:---:|:---:|
| **분류**(Classification) | 사진 한 장 | 라벨 1개 | "고양이 사진" |
| **검출**(Detection) | 물체 하나 | 박스 + 라벨 | 고양이 박스 2개, 소파 박스 1개 |
| **분할**(Segmentation) | **픽셀 하나** | 픽셀마다 라벨 | 모든 픽셀에 "고양이/소파/배경" 표시 |

- 박스로는 물체의 윤곽을 알 수 없지만, 마스크로는 윤곽까지 알 수 있다
- 활용: 자율주행(도로 영역 찾기), 의료 영상, 위성 사진 분석, 가상 메이크업·패션 합성

## 2. 분할의 세 종류

| 종류 | 칸에 적는 것 | 같은 클래스의 개체 구분 |
|:---:|:---:|:---:|
| **Semantic**(의미 분할) | 클래스 번호 | **구분하지 않음** (고양이 두 마리 모두 "고양이") |
| **Instance**(인스턴스 분할) | 개체 번호 | **구분함** (고양이 1번, 고양이 2번) |
| **Panoptic**(파놉틱 분할) | 클래스 + 개체 번호 | 개체는 구분하고 배경 영역도 함께 칠함 |

- thing: 개수를 셀 수 있는 것(고양이, 자동차, 사람) → Instance는 thing만 번호를 매긴다
- stuff: 셀 수 없는 영역(하늘, 도로, 소파) → Panoptic은 thing에는 번호, stuff에는 클래스만 적는다

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
