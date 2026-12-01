---
title: "EasyOCR을 활용한 한국어 텍스트 인식 및 바운딩 박스 시각화"
date: 2026-12-01 23:00:00 +0900
categories: [Codeit, 05-Libraries]
tags: [codeit, ocr, easyocr, computer-vision, opencv, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: false
---

## 1. EasyOCR의 개념과 동작 원리

- **EasyOCR**: 파이썬(Python) 환경에서 이미지 속 글자 영역을 찾아내고 텍스트로 변환해 주는 **오픈소스 광학 문자 인식(OCR) 라이브러리**
- **2단계 딥러닝 파이프라인**: 별도 모델 학습 없이 내부적으로 탐지와 인식을 순차 연결해 실행
  - **1단계 문자 영역 탐지(Text Detection)**: 이미지에서 글자가 위치한 영역의 꼭짓점 좌표(`bbox`)를 검출(주로 **CRAFT** 알고리즘 활용)
  - **2단계 문자 인식(Text Recognition)**: 잘라낸 텍스트 영역 내부의 글자를 문자열(`text`)로 해독(주로 **CRNN** 구조 활용)
- **다국어 지원**: 한국어(`"ko"`), 영어(`"en"`) 등 80개 이상의 언어를 지원하며, 한 이미지에 여러 언어가 섞여 있어도 동시 인식 가능

## 2. `readtext()` 반환값과 후처리 흐름

`reader.readtext(img)`는 검출된 텍스트 덩어리마다 3가지 요소가 담긴 튜플 리스트를 반환한다.

| 반환 요소 | 자료형 예시 | 의미 및 활용 |
|:---:|:---:|:---|
| **`bbox`** | `[[x0, y0], [x1, y1], [x2, y2], [x3, y3]]` | 글자를 감싸는 사각형 꼭짓점 4개 좌표(좌상단~좌하단 순서) |
| **`txt`** | `"안녕하세요"` | 모델이 읽어낸 실제 텍스트 문자열 |
| **`score`** | `0.92` (`0.0 ~ 1.0`) | 인식 결과에 대한 신뢰도 점수(임계값 필터링 기준으로 사용) |

- **사각형 시각화 기준**: `cv2.rectangle()`은 좌상단 좌표(`bbox[0]`)와 우하단 좌표(`bbox[2]`) 두 점을 기준으로 사각형을 그리며, 픽셀 좌표는 정수(`int`)로 변환해야 함
- ⚠️[주의] `easyocr.Reader()`는 호출할 때마다 무거운 모델 가중치를 불러오므로, 함수 내부가 아닌 **함수 외부(전역)에서 한 번만 초기화**해야 한다.

## 3. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/easyocr.ipynb)

```python
import cv2  # 이미지에 바운딩 박스를 그리기 위한 OpenCV 라이브러리
import easyocr  # 광학 문자 인식(OCR) 수행 라이브러리
import numpy as np  # 이미지 배열 복사 및 수치 연산 라이브러리
from numpy.typing import NDArray  # NumPy 배열 타입 힌트용 모듈

reader = easyocr.Reader(["ko"])  # 한국어 인식 모델을 전역에서 1회만 초기화

def ocr(img: NDArray) -> tuple[NDArray, dict[str, float]]:  # 이미지 입력 후 시각화 배열과 결과 딕셔너리 반환
    ocr_res = reader.readtext(img)  # 이미지에서 (좌표, 텍스트, 신뢰도) 목록 추출
    img_copy = np.copy(img)  # 원본 이미지 훼손 방지를 위해 배열 복사

    res: dict[str, float] = {}  # 인식된 텍스트와 신뢰도를 담을 빈 딕셔너리 생성
    for idx, ocr_r in enumerate(ocr_res):  # 검출된 텍스트 항목을 인덱스와 함께 순회
        bbox, txt, score = ocr_r  # 4개 꼭짓점 좌표, 문자열, 신뢰도 점수로 언패킹
        if score >= 0.5:  # 신뢰도가 0.5 이상인 결과만 유효한 인식으로 필터링
            cv2.rectangle(  # 복사된 이미지 위에 초록색 사각형 테두리 그리기
                img_copy,  # 사각형을 그릴 대상 이미지
                (int(bbox[0][0]), int(bbox[0][1])),  # 좌상단 (x, y) 정수 좌표
                (int(bbox[2][0]), int(bbox[2][1])),  # 우하단 (x, y) 정수 좌표
                (0, 255, 0),  # BGR 색상 기준 초록색 지정
                2  # 테두리 선 두께를 2픽셀로 설정
            )
            res[f"{idx}_{txt}"] = score  # '인덱스_인식텍스트'를 키로 신뢰도 점수 저장

    return img_copy, res  # 박스가 그려진 이미지와 필터링된 결과 딕셔너리 반환
```

```text
# 반환값(res) 예시 (실행 환경 없이 규칙으로 산출한 출력 형태)
{'0_영수증': 0.9812, '2_합계금액': 0.8745}
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
