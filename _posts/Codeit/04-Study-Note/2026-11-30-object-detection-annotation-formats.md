---
title: "객체 인식 데이터셋 포맷 비교: Pascal VOC vs MS COCO"
date: 2026-11-30 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, object-detection, pascal-voc, ms-coco, annotation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: false
---

## 1. 객체 인식 어노테이션(Annotation)의 역할

- **정답 데이터 구성**: 이미지 분류가 이미지 1장당 클래스 라벨 1개만 가진다면, 객체 인식은 **객체별 클래스 라벨**과 **위치 정보(바운딩 박스 좌표)**를 함께 저장
- **파싱(Parsing) 필요성**: 데이터셋마다 파일 형식(XML, JSON 등)과 좌표 표기 규칙이 다르므로, 학습 파이프라인에 맞게 통일된 형식으로 변환해 읽어야 함

## 2. Pascal VOC 포맷 특징

- **파일 형식**: 이미지 1장당 **XML 파일 1개**로 구성되는 구조
- **좌표 표기 방식**: 바운딩 박스의 **좌상단과 우하단 좌표**인 `(xmin, ymin, xmax, ymax)` 형식 사용
- **주요 부가 정보**: 객체 클래스 이름(`name`), 난이도(`difficult`), 잘림 여부(`truncated`) 등의 태그를 포함

## 3. MS COCO 포맷 특징

- **파일 형식**: 전체 데이터셋이나 분할(train/val) 단위의 어노테이션을 **하나의 JSON 파일**에 구조화해 저장
- **좌표 표기 방식**: 바운딩 박스의 **좌상단 좌표와 너비·높이**인 `[x_min, y_min, width, height]` 형식 사용
- **확장성**: 바운딩 박스 외에 세그멘테이션 폴리곤(`segmentation`), 객체 면적(`area`), 키포인트 등 다양한 비전 태스크 정보를 함께 지원

## 4. 🔍[비교] Pascal VOC vs MS COCO

| 구분 | Pascal VOC | MS COCO |
|:---:|:---:|:---:|
| **파일 구조** | 이미지별 **XML** 파일 다수 | 데이터셋/분할별 통합 **JSON** 파일 |
| **박스 좌표 형식** | `(xmin, ymin, xmax, ymax)` | `[x_min, y_min, width, height]` |
| **너비·높이 계산** | `xmax - xmin`, `ymax - ymin`으로 직접 계산 | 값 자체에 `width`, `height`가 포함됨 |
| **주요 활용 맥락** | 초기 객체 인식 벤치마크 및 단순 박스 데이터 | 대규모 다중 태스크(탐지·분할·키포인트) 표준 포맷 |

- ⚠️[주의] 좌표 포맷을 섞어 쓰면 박스 크기나 위치가 크게 어긋나므로, 데이터 로더 단계에서 기준 좌표계(`xyxy` 또는 `xywh`)를 하나로 고정해야 한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
