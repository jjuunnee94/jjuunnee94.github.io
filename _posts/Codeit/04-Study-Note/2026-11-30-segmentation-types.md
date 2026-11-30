---
title: "Segmentation : Semantic, Instance, Panoptic"
date: 2026-11-30 19:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, segmentation, semantic-segmentation, instance-segmentation, panoptic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: false
---

## 1. 세그멘테이션(Segmentation)의 개요

- **픽셀 단위 예측**: 이미지의 모든 픽셀에 클래스 정보를 부여해 객체의 정확한 경계와 형태를 파악하는 작업
- **활용 분야**: 자율주행 도로·차선·보행자 인식, 의료 영상 병변 분할, 정밀 편집 및 증강 등

## 2. 3가지 세그멘테이션 유형

- **시맨틱 세그멘테이션(Semantic Segmentation)**: 같은 클래스에 속하는 픽셀들을 **개체 구분 없이 하나의 동일한 라벨로 묶어** 분할(예: 여러 사람이 있어도 모두 '사람' 클래스로 동일 처리)
- **인스턴스 세그멘테이션(Instance Segmentation)**: 관심 객체 클래스에 대해 **개별 객체마다 서로 다른 인스턴스로 구분**해 마스크를 생성(예: 사람 1, 사람 2를 각각 분리해 분할)
- **파놉틱 세그멘테이션(Panoptic Segmentation)**: 시맨틱 세그멘테이션과 인스턴스 세그멘테이션을 결합해, **배경(Stuff)은 클래스 단위로 묶고 개체(Thing)는 개별 인스턴스로 구분**해 전체 장면을 통합 분할

## 3. 🔍[비교] 세그멘테이션 유형별 특징

| 구분 | Semantic Segmentation | Instance Segmentation | Panoptic Segmentation |
|:---:|:---:|:---:|:---:|
| **동일 클래스 다중 객체 구분** | 구분하지 않음(같은 라벨) | **개별 개체별로 구분** | 개체(Thing)는 구분, 배경(Stuff)은 통합 |
| **전체 장면 커버 범위** | 이미지 전체 픽셀 | 주로 관심 객체 중심 | 배경과 개체를 포함한 전체 픽셀 |
| **핵심 출력 형태** | 클래스 맵 | 객체별 마스크 + 클래스/점수 | 통합 파놉틱 맵(클래스 + 인스턴스 ID) |

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
