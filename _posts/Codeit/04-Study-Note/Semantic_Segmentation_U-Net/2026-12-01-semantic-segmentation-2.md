---
title: "Semantic Segmentation - 02. 전처리와 Dataset 구축"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 입력 해상도, 증강, 마스크 생성 함수

* **입력 해상도:** 공과 원거리 선수 같은 작은 객체의 해상도 손실을 줄이려고 256 대신 `512 x 512`로 설정함
* **증강:** 학습 데이터에는 좌우 반전, 밝기·대비 조절, 아핀 변환(이동·크기·회전)을 적용하고, 검증·테스트 데이터에는 크기 조정(`Resize`)만 적용함
* **`build_mask`:** COCO 폴리곤을 `(H, W)` 크기의 클래스 인덱스 마스크로 바꾸는 함수. 면적(`area`)이 큰 객체부터 칠해서, 나중에 칠해지는 작은 객체(공, 골대)가 큰 객체에 덮이지 않게 함

```python
image_size = 512  # 모델 입력 크기 (가로·세로 512)

train_transform = A.Compose([  # 학습용 변환: 아래 변환을 순서대로 적용
    A.Resize(image_size, image_size),  # 이미지와 마스크를 512×512로 크기 조정
    A.HorizontalFlip(p=0.5),  # 50% 확률로 좌우 반전
    A.RandomBrightnessContrast(p=0.3),  # 30% 확률로 밝기·대비를 무작위 조절
    A.Affine(scale=(0.9, 1.1), translate_percent=(-0.05, 0.05), rotate=(-10, 10), p=0.5),  # 50% 확률로 크기 0.9~1.1배, 이동 ±5%, 회전 ±10도
])

# 검증 및 테스트용 변환
eval_transform = A.Compose([  # 크기 조정만 하는 변환
    A.Resize(image_size, image_size)  # 이미지와 마스크를 512×512로 크기 조정
])

def build_mask(image_info, annotations):  # COCO 폴리곤을 클래스 인덱스 마스크로 바꾸는 함수
    """COCO 다각형 라벨을 (H, W) 크기의 클래스 인덱스 마스크로 변환"""
    mask = np.zeros((image_info["height"], image_info["width"]), dtype=np.uint8)  # 원본 크기의 빈 마스크 (0 = 배경)

    sorted_anns = sorted(  # 어노테이션을 정렬
        annotations,  # 정렬 대상
        key=lambda ann: ann.get("area", 0),  # 면적(area)을 기준으로
        reverse=True  # 큰 것부터 (내림차순)
    )

    for ann in sorted_anns:  # 큰 객체부터 하나씩 처리
        segmentation = ann["segmentation"]  # 폴리곤 좌표 정보
        if not isinstance(segmentation, list):  # 폴리곤 목록이 아닌 형식이면
            continue  # 건너뜀
        class_index = int(category_id_to_index[ann["category_id"]])  # COCO 클래스 id를 1~11 인덱스로 변환
        for polygon in segmentation:  # 객체를 이루는 폴리곤을 하나씩 처리
            points = np.array(polygon, dtype=np.float32).reshape(-1, 2)  # [x1, y1, x2, y2, ...]를 (N, 2) 좌표 배열로 변환
            points = np.round(points).astype(np.int32)  # 반올림 후 정수 좌표로 변환
            cv2.fillPoly(mask, [points], color=class_index)  # 폴리곤 안쪽을 클래스 인덱스 값으로 채움

    return mask  # 완성된 마스크 반환

print("Transform 및 build_mask 정의 완료")  # 정의 완료 확인
```

```
Transform 및 build_mask 정의 완료
```

* `Albumentations`는 `mask=`로 넘긴 마스크에도 이미지와 같은 기하 변환(반전, 이동, 회전, 크기 조정)을 적용하고, 마스크 크기 조정은 클래스 값이 섞이지 않는 최근접 보간이 기본임
* 밝기·대비 변환은 이미지에만 적용되고 마스크는 그대로 둠
* `segmentation`이 리스트가 아닌 경우(RLE 형식)는 건너뛰고, 폴리곤 좌표 `[x1, y1, x2, y2, ...]`는 `reshape(-1, 2)`로 `(x, y)` 쌍으로 바꾼 뒤 `cv2.fillPoly`로 칠함

## 2. Dataset 정의와 Train / Val / Test 분할

* **Dataset:** 이미지를 RGB로 열고 `build_mask`로 만든 마스크와 함께 변환해서, 이미지는 `(C, H, W)` `float32`, 마스크는 `(H, W)` `long` 텐서로 반환함
* **분할:** 파일명 순으로 정렬한 뒤 앞 70장(학습), 다음 15장(검증), 마지막 15장(테스트)으로 나눔. 무작위로 섞지 않아서 비슷한 연속 프레임이 서로 다른 세트에 흩어지는 것을 줄임

```python
class FootballSegmentationDataset(Dataset):  # 이미지와 마스크를 쌍으로 돌려주는 Dataset
    def __init__(self, image_ids, image_index, transform):  # 이미지 id 목록, 파일 경로 사전, 변환을 받음
        self.image_ids = image_ids  # 이 데이터셋에 속한 이미지 id 목록
        self.image_index = image_index  # 파일명 → 경로 사전
        self.transform = transform  # 적용할 변환

    def __len__(self):  # 데이터 개수
        return len(self.image_ids)  # 이미지 id 개수 반환

    def __getitem__(self, index):  # index번째 데이터를 만드는 함수
        image_info = images_by_id[self.image_ids[index]]  # 이미지 정보(파일명, 크기 등) 조회
        image_path = self.image_index[os.path.basename(image_info["file_name"])]  # 파일명으로 실제 이미지 경로 찾기
        image = Image.open(image_path).convert("RGB")  # 이미지를 열어 RGB로 변환

        mask = build_mask(image_info, annotations_by_image[image_info["id"]])  # 폴리곤으로 클래스 마스크 생성

        transformed = self.transform(image=np.array(image), mask=mask)  # 이미지와 마스크에 같은 변환 적용
        image_tensor = torch.from_numpy(transformed["image"]).permute(2, 0, 1).float() / 255.0  # (H, W, C) → (C, H, W), 0~1 범위 float로 변환
        mask_tensor = torch.from_numpy(transformed["mask"]).long()  # 마스크를 정수(long) 텐서로 변환

        return image_tensor, mask_tensor  # (이미지, 마스크) 반환

image_index = {}  # 파일명 → 경로 사전
for ext in ("*.jpg", "*.jpeg", "*.png"):  # 이미지 확장자별로 탐색
    for file_path in glob.glob(os.path.join(path, "**", ext), recursive=True):  # 데이터 폴더 아래 해당 확장자 파일을 모두 찾음
        image_index.setdefault(os.path.basename(file_path), file_path)  # 파일명이 처음 나온 경우에만 경로 저장

image_ids = [  # 사용할 이미지 id 목록
    img_id for img_id, img_info in images_by_id.items()  # 모든 이미지 중에서
    if len(annotations_by_image[img_id]) > 0 and os.path.basename(img_info["file_name"]) in image_index  # 어노테이션이 있고 이미지 파일이 실제로 있는 것만
]
image_ids = sorted(image_ids, key=lambda img_id: images_by_id[img_id]["file_name"])  # 파일명 순으로 정렬

train_end = int(len(image_ids) * 0.70)  # 앞 70%의 끝 위치 (70)
val_end = int(len(image_ids) * 0.85)  # 85% 지점 (85)

train_ids = image_ids[:train_end]  # 앞 70장: 학습
validation_ids = image_ids[train_end:val_end]  # 다음 15장: 검증
test_ids = image_ids[val_end:]  # 마지막 15장: 테스트

train_set = FootballSegmentationDataset(train_ids, image_index, train_transform)  # 학습 세트 (증강 적용)
validation_set = FootballSegmentationDataset(validation_ids, image_index, eval_transform)  # 검증 세트 (크기 조정만)
test_set = FootballSegmentationDataset(test_ids, image_index, eval_transform)  # 테스트 세트 (크기 조정만)

train_loader = DataLoader(train_set, batch_size=4, shuffle=True)  # 학습 로더: 4장씩, 매 에폭 섞음
validation_loader = DataLoader(validation_set, batch_size=4, shuffle=False)  # 검증 로더: 순서 고정
test_loader = DataLoader(test_set, batch_size=4, shuffle=False)  # 테스트 로더: 순서 고정

print(f"분할 결과 -> Train: {len(train_set)}장 | Validation: {len(validation_set)}장 | Test: {len(test_set)}장")  # 세트별 장수 출력
```

```
분할 결과 -> Train: 70장 | Validation: 15장 | Test: 15장
```

* `/ 255.0`으로 픽셀값 0~255를 0~1 범위로 맞추고, 마스크를 `long`(정수)으로 바꾸는 것은 `CrossEntropyLoss`가 정답으로 정수 클래스 인덱스를 받기 때문임
* `image_index`는 데이터 폴더 아래 모든 이미지의 `파일명 → 경로` 사전이고, `setdefault`로 같은 파일명이 여러 개여도 처음 것만 저장함
* `int(100 * 0.70) = 70`, `int(100 * 0.85) = 85`이므로 `[:70]`, `[70:85]`, `[85:]` 슬라이싱이 70 / 15 / 15장이 됨
* 학습 로더만 `shuffle=True`로 매 에폭 순서를 섞고, 검증·테스트 로더는 순서를 고정함

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
