---
title: "Object Detection Annotation 형식 정리"
date: 2026-12-05 20:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, object-detection, annotation, voc, coco, yolo, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 세 형식 한눈에 비교

- 같은 박스라도 데이터셋마다 파일 구조와 좌표 적는 방식이 다르다.
- 예시 박스는 이미지 640×480, 클래스 cat, 왼쪽 위 (100, 60), 오른쪽 아래 (420, 300)이다.

| 구분 | Pascal VOC | MS COCO | YOLO |
|:---:|:---:|:---:|:---:|
| 파일 형식 | XML | JSON | txt |
| 파일 구성 | **이미지마다** XML 1개 | **전체 데이터셋에** JSON 1개 | **이미지마다** txt 1개 (+ 클래스 목록 파일) |
| 좌표 | [xmin, ymin, xmax, ymax] 픽셀 | [x, y, w, h] 픽셀 | [cₓ, cᵧ, w, h] 0~1 비율 |
| 클래스 표기 | 이름 문자열 (`cat`) | 번호(`category_id`) + 이름 목록(`categories`) | 번호만 (0부터) |
| 예시 박스 값 | 100, 60, 420, 300 | 100, 60, 320, 240 | 0.40625, 0.375, 0.5, 0.5 |
| 쓰는 곳 | VOC 2012, torchvision 모델 | COCO 2017 | YOLO 계열 |

- Open Images V7은 CSV 형식이다.
- 좌표의 원점 (0, 0)은 이미지 **왼쪽 위**이고, x는 오른쪽, y는 아래쪽으로 커진다.

## 2. Pascal VOC (XML)

```xml
<annotation>
  <filename>cat_01.jpg</filename>
  <size>
    <width>640</width>
    <height>480</height>
    <depth>3</depth>
  </size>
  <object>
    <name>cat</name>
    <bndbox>
      <xmin>100</xmin>
      <ymin>60</ymin>
      <xmax>420</xmax>
      <ymax>300</ymax>
    </bndbox>
  </object>
</annotation>
```

- `<size>`는 이미지 가로(`width`), 세로(`height`), 채널 수(`depth`)이다.
- 물체마다 `<object>` 블록이 하나씩 들어가고, 클래스는 `<name>`, 박스는 `<bndbox>`에 픽셀로 적는다.
- `<size>`가 0으로 적힌 파일이 섞여 있을 수 있어서, 이미지 크기는 XML이 아니라 **실제 이미지에서 읽는** 것이 안전하다.

## 3. MS COCO (JSON)

```json
{
  "images": [
    {"id": 1, "file_name": "cat_01.jpg", "width": 640, "height": 480}
  ],
  "annotations": [
    {"id": 10, "image_id": 1, "category_id": 1, "bbox": [100, 60, 320, 240], "area": 76800, "iscrowd": 0}
  ],
  "categories": [
    {"id": 1, "name": "cat"}
  ]
}
```

- 세 목록이 서로 번호로 연결된다. `annotations`의 `image_id`는 `images`의 `id`를, `category_id`는 `categories`의 `id`를 가리킨다.
- `bbox`는 [왼쪽 위 x, 왼쪽 위 y, 너비, 높이]이고, `area`는 박스 넓이(320 × 240 = 76800)이다.
- 한 이미지에 박스가 여러 개면 `annotations`에 항목이 박스 수만큼 늘어난다.

## 4. YOLO (txt)

```text
0 0.40625 0.375 0.5 0.5
```

- 이미지 파일과 이름이 같은 txt 파일에 **한 줄에 물체 하나**를 적는다.
- 형식은 `클래스 번호  중심 x  중심 y  너비  높이`이고, 번호는 0부터 센다. 클래스 이름은 별도 파일(예: `classes.txt`)에 번호 순서대로 적는다.
- 좌표를 이미지 가로(W), 세로(H)로 나눈 **비율(0~1)** 로 적는다.

## 5. 이미지 크기를 바꾸면

- 예시 이미지를 절반(320×240)으로 줄이면 픽셀 좌표를 쓰는 형식은 값이 바뀌지만, 비율을 쓰는 YOLO는 그대로이다.

| 형식 | 640×480 | 320×240 (절반으로 축소) |
|:---:|:---:|:---:|
| Pascal VOC | (100, 60, 420, 300) | (50, 30, 210, 150) |
| MS COCO | [100, 60, 320, 240] | [50, 30, 160, 120] |
| YOLO | 0 0.40625 0.375 0.5 0.5 | **0 0.40625 0.375 0.5 0.5** |

## 6. 형식 변환 식

| 변환 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 📐 VOC → COCO | 너비 = xmax − xmin, 높이 = ymax − ymin | $w=x_{max}-x_{min},\ h=y_{max}-y_{min}$ |
| 📐 COCO → VOC | xmax = x + 너비, ymax = y + 높이 | $x_{max}=x+w,\ y_{max}=y+h$ |
| 📐 VOC → YOLO | 중심 = (xmin + xmax)/2 ÷ 이미지 가로(W), 너비 = (xmax − xmin) ÷ 이미지 가로(W) (y는 세로(H)로) | $c_x=\frac{(x_{min}+x_{max})/2}{W},\ w=\frac{x_{max}-x_{min}}{W}$ |
| 📐 YOLO → VOC | xmin = (중심 − 너비/2) × 이미지 가로(W), xmax = (중심 + 너비/2) × 이미지 가로(W) (y는 세로(H)로) | $x_{min}=(c_x-\frac{w}{2})W,\ x_{max}=(c_x+\frac{w}{2})W$ |

### 📍 예시

- YOLO 한 줄 `0 0.40625 0.375 0.5 0.5`를 640×480 이미지의 VOC 좌표로 바꾸기

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| xmin | (0.40625 − 0.5/2) × 640 = 0.15625 × 640 | **100** |
| xmax | (0.40625 + 0.5/2) × 640 = 0.65625 × 640 | **420** |
| ymin | (0.375 − 0.5/2) × 480 = 0.125 × 480 | **60** |
| ymax | (0.375 + 0.5/2) × 480 = 0.625 × 480 | **300** |

- torchvision 검출 모델은 정답 박스를 **[x₁, y₁, x₂, y₂] 픽셀(VOC 순서)** 로 받고, 클래스 0은 배경으로 비워 두며 실제 클래스는 1부터 쓴다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 궁금했던 내용을 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
