---
title: "CGAN Headgear 03. 검증·테스트 데이터 제거"
date: 2026-12-03 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 데이터 변환과 로드 (생성 모델용으로 수정)
- **핵심 역할:** 생성 모델에는 검증·테스트 데이터가 필요 없어 `train`만 남깁니다.
- **변경점:** `valid_transform`, `test_transform`, 검증·테스트용 `ImageFolder`와 `DataLoader`를 모두 주석 처리했습니다. 학습 변환과 `train` 로더는 그대로입니다.
- **포인트**
  - 분류 모델은 정답 레이블과 예측을 비교해 정확도를 재므로, 학습에 쓰지 않은 검증·테스트 데이터가 필요합니다.
  - 생성 모델은 비교할 정답 이미지가 따로 없습니다. 판별자와 경쟁하며 학습하고, 결과도 생성된 이미지를 직접 보고 평가하므로 데이터를 나눌 이유가 없습니다.
  - 클래스 이름 사전(`class_to_idx`)과 클래스 수(`num_classes`)도 `train`에서 얻습니다.

```python
image_size = 128                                  # 이미지 한 변의 크기(image_size)
latent_dim = 100                                  # 잠재 노이즈 차원(latent_dim)

# 데이터 변환 설정 (훈련 데이터: 증강 포함)
train_transform = transforms.Compose([
    transforms.Resize((128, 128)),                # 128×128로 통일
    transforms.RandomHorizontalFlip(p=0.5),       # 확률 0.5 좌우 반전
    transforms.ToTensor(),                        # 텐서 변환, 0~1
    transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])   # [-1, 1]로 정규화
])

# # 검증 데이터 변환 (증강 X)                       ← 검증·테스트 관련 코드는 모두 주석 처리
# valid_transform = transforms.Compose([
#     transforms.Resize((128, 128)),
#     transforms.ToTensor(),
#     transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])
# ])

# # 테스트 데이터 변환 (증강 X)
# test_transform = transforms.Compose([
#     transforms.Resize((128, 128)),
#     transforms.ToTensor(),
#     transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])
# ])

# ImageFolder 활용하여 데이터셋 로드
train_dataset = datasets.ImageFolder(root=os.path.join(path, "train"), transform=train_transform)   # train만 사용
# valid_dataset = datasets.ImageFolder(root=os.path.join(path,"valid"),transform=valid_transform)
# test_dataset = datasets.ImageFolder(root=os.path.join(path,"test"),transform=test_transform)

# DataLoader 설정 (배치 크기 64, 셔플링 적용)
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)    # 배치 64장, 매 에폭 섞음
# val_loader = DataLoader(valid_dataset, batch_size=64, shuffle=False)
# test_loader = DataLoader(test_dataset, batch_size=64, shuffle=False)

# 클래스 정보 확인
class_to_idx = train_dataset.class_to_idx                  # {클래스 이름: 번호}
idx_to_class = {v: k for k, v in class_to_idx.items()}     # {번호: 클래스 이름}
num_classes = len(class_to_idx)                            # 클래스 수(num_classes) = 20

# 데이터셋 크기 출력
print(f"Train set size: {len(train_dataset)}")
# print(f"Validation set size: {len(valid_dataset)}")
# print(f"Test set size: {len(test_dataset)}")
print(f"Classes: {len(class_to_idx.keys())}")
print(f"Classes: {list(class_to_idx.keys())}")
```

```
Train set size: 3620
Classes: 20
Classes: ['ASCOT CAP', 'BASEBALL CAP', 'BERET', 'BICORNE', 'BOATER', 'BOWLER', 'DEERSTALKER', 'FEDORA', 'FEZ', 'FOOTBALL HELMET', 'GARRISON CAP', 'HARD HAT', 'MILITARY HELMET', 'MOTARBOARD', 'PITH HELMET', 'PORK PIE', 'SOMBERO', 'SOUTHWESTER', 'TOP HAT', 'ZUCCHETTO']
```

- 학습 3620장, 클래스 20개와 클래스 이름 목록이 출력됩니다. 검증·테스트 출력 줄은 주석 처리되어 나오지 않습니다.


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
