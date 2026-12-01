---
title: "Semantic Segmentation - 01. 환경 설정과 데이터 탐색"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 라이브러리 임포트와 device 설정

* **미션:** U-Net으로 축구 경기 장면의 객체(선수, 심판, 골대, 관중 등)를 픽셀 단위로 분류하는 시맨틱 세그멘테이션
* **환경:** 로컬(VS Code)에서 Apple Silicon `mps`를 사용하고, 난수 시드를 42로 고정함

```python
import os  # 파일·경로 처리
import glob  # 패턴으로 파일 찾기
import json  # JSON 어노테이션 읽기
from collections import defaultdict  # 키가 없어도 기본값이 생기는 딕셔너리
import numpy as np  # 배열 연산
import cv2  # OpenCV: 폴리곤을 마스크로 그릴 때 사용
import torch  # PyTorch
import torch.nn as nn  # 신경망 레이어와 손실 함수
import torch.nn.functional as F  # 함수형 연산 (softmax, one_hot 등)
import matplotlib.pyplot as plt  # 그래프와 이미지 시각화
import seaborn as sns  # 시각화 보조
from PIL import Image  # 이미지 파일 열기
from torch.utils.data import Dataset, DataLoader  # 데이터셋 클래스와 배치 로더
import albumentations as A  # 이미지와 마스크를 함께 증강
import kagglehub  # Kaggle 데이터셋 다운로드

torch.manual_seed(42)  # 난수 시드 고정

if torch.cuda.is_available():  # NVIDIA GPU가 있으면
    device = torch.device("cuda")  # cuda 사용
elif torch.backends.mps.is_available():  # Apple Silicon GPU가 있으면
    device = torch.device("mps")  # mps 사용
else:  # 둘 다 없으면
    device = torch.device("cpu")  # cpu 사용

print(f"현재 사용 중인 연산 장치(device): {device}")  # 선택된 장치 출력
```

```
현재 사용 중인 연산 장치(device): mps
```

* `cuda` → `mps` → `cpu` 순서로 확인하므로 로컬(`mps`)과 Colab(`cuda`) 어디서든 코드 수정 없이 실행됨

## 2. 데이터셋 다운로드

* Kaggle의 `football-semantic-segmentation` 데이터셋을 `kagglehub`로 내려받음

```python
import kagglehub  # Kaggle 데이터셋 다운로드 라이브러리

# Download latest version
path = kagglehub.dataset_download("sadhliroomyprime/football-semantic-segmentation")  # 데이터셋을 내려받고 저장 경로를 반환

print("Path to dataset files:", path)  # 저장된 경로 출력
```

```
Path to dataset files: /Users/june/.cache/kagglehub/datasets/sadhliroomyprime/football-semantic-segmentation/versions/1
```

* 이 노트북에서는 데이터 폴더에 있는 COCO 형식 어노테이션(JSON)의 폴리곤 좌표로 정답 마스크를 직접 만듦

## 3. 어노테이션 로드와 클래스 매핑

* COCO JSON을 읽어 이미지별로 어노테이션을 묶고, 배경(0번)을 포함한 12개 클래스의 인덱스를 만듦

```python
json_paths = glob.glob(os.path.join(path, "**", "*.json"), recursive=True)  # 데이터 폴더 아래 모든 JSON 파일을 재귀 탐색
annotation_file = max(json_paths, key=os.path.getsize)  # 파일 크기가 가장 큰 JSON을 어노테이션 파일로 선택
print("annotation 파일:", os.path.relpath(annotation_file, path))  # 데이터 폴더 기준 상대 경로 출력

with open(annotation_file) as f:  # 어노테이션 파일 열기
    raw_data = json.load(f)  # JSON을 딕셔너리로 읽기

images_by_id = {img["id"]: img for img in raw_data["images"]}  # 이미지 id → 이미지 정보
annotations_by_image = defaultdict(list)  # 이미지 id → 어노테이션 목록 (기본값은 빈 리스트)
for ann in raw_data["annotations"]:  # 모든 어노테이션을 하나씩 확인
    annotations_by_image[ann["image_id"]].append(ann)  # 해당 이미지의 목록에 추가

print(f"이미지 {len(images_by_id)}장, annotation {len(raw_data['annotations'])}개")  # 이미지 수와 어노테이션 수 출력

categories = sorted(raw_data["categories"], key=lambda c: c["id"])  # 클래스 목록을 id 순으로 정렬
class_names = ["background"] + [c["name"] for c in categories]  # 0번에 배경을 추가한 클래스 이름 리스트
category_id_to_index = {c["id"]: idx + 1 for idx, c in enumerate(categories)}  # COCO 클래스 id → 학습용 인덱스(1~11)
num_classes = len(class_names)  # 배경 포함 클래스 수

print(f"\n클래스 수(배경 포함): {num_classes}")  # 클래스 수 출력
for idx, name in enumerate(class_names):  # 인덱스와 이름을 함께 순회
    print(f"  {idx:2d}: {name}")  # 인덱스: 이름 출력
```

```
annotation 파일: COCO_Football Pixel.json
이미지 100장, annotation 915개

클래스 수(배경 포함): 12
   0: background
   1: Team A
   2: Team B
   3: Goalkeeper A
   4: Goalkeeper B
   5: Audience
   6: Coaches & Officials
   7: Ball
   8: Ground
   9: Advertisements
  10: Referee
  11: Goal Bar
```

* `max(json_paths, key=os.path.getsize)`는 JSON이 여러 개일 때 용량이 가장 큰 파일(전체 어노테이션)을 고르는 방식임
* `defaultdict(list)`로 이미지 한 장에 속한 어노테이션을 모음. 이미지 100장에 915개이므로 한 장당 평균 9.15개의 객체가 있음
* 클래스는 배경(0번) + 11개이며, 사람 관련 7종(`Team A`, `Team B`, `Goalkeeper A`, `Goalkeeper B`, `Audience`, `Coaches & Officials`, `Referee`)과 사물·배경 5종(`Ball`, `Ground`, `Advertisements`, `Goal Bar`, `background`)으로 구성됨
* `category_id_to_index`로 COCO의 클래스 id를 1~11의 연속 인덱스로 바꿔 마스크 값으로 사용함. 배경은 아무 폴리곤도 칠하지 않은 0번으로 남음

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
