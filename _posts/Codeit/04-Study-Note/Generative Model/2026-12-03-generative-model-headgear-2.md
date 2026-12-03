---
title: "CGAN Headgear 02. 데이터 변환과 로드 (초기 세팅)"
date: 2026-12-03 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 데이터 변환과 로드 (초기 세팅)
- **핵심 역할:** 이미지를 같은 크기·같은 값 범위로 맞추고, `train`·`valid`·`test` 세 묶음을 배치 단위로 불러옵니다.
- **포인트**
  - 정규화는 `(x - 0.5) / 0.5`로 픽셀 값을 `[-1, 1]`로 바꿉니다. 생성자의 마지막 활성화 함수 `Tanh()`의 출력 범위와 맞추기 위해서입니다.
  - 평소 분류 문제처럼 학습·검증·테스트를 모두 구성한 초기 세팅입니다.

```python
image_size = 128                                  # 이미지 한 변의 크기(image_size)
latent_dim = 100                                  # 잠재 노이즈 차원(latent_dim), 생성자 입력에 쓰임

# 학습 데이터 변환 (증강 포함)
train_transform = transforms.Compose([
    transforms.Resize((128, 128)),                # 모든 이미지를 128×128로 통일
    transforms.RandomHorizontalFlip(p=0.5),       # 확률 0.5로 좌우 반전 (증강)
    transforms.ToTensor(),                        # 이미지 → 텐서, 픽셀 0~1, 모양 (채널, 높이, 너비)
    transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])   # (x - 0.5) / 0.5 → [-1, 1]
])

# 검증 데이터 변환 (증강 X)
valid_transform = transforms.Compose([
    transforms.Resize((128, 128)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])
])

# 테스트 데이터 변환 (증강 X)
test_transform = transforms.Compose([
    transforms.Resize((128, 128)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])
])

# ImageFolder: 폴더 이름을 클래스 이름으로 사용해 이미지와 레이블을 묶음
train_dataset = datasets.ImageFolder(root=os.path.join(path, "train"), transform=train_transform)
valid_dataset = datasets.ImageFolder(root=os.path.join(path, "valid"), transform=valid_transform)
test_dataset = datasets.ImageFolder(root=os.path.join(path, "test"), transform=test_transform)

# DataLoader: 배치 크기 64
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)    # 학습은 매 에폭 섞음
val_loader = DataLoader(valid_dataset, batch_size=64, shuffle=False)     # 검증은 섞지 않음
test_loader = DataLoader(test_dataset, batch_size=64, shuffle=False)     # 테스트도 섞지 않음

# 클래스 정보 확인
class_to_idx = train_dataset.class_to_idx                  # {클래스 이름: 번호}
idx_to_class = {v: k for k, v in class_to_idx.items()}     # {번호: 클래스 이름}
num_classes = len(class_to_idx)                            # 클래스 수(num_classes)

# 데이터셋 크기 출력
print(f"Train set size: {len(train_dataset)}")
print(f"Validation set size: {len(valid_dataset)}")
print(f"Test set size: {len(test_dataset)}")
print(f"Classes: {len(class_to_idx.keys())}")
print(f"Classes: {list(class_to_idx.keys())}")
```

```
Train set size: 3620
Validation set size: 100
Test set size: 100
Classes: 20
Classes: ['ASCOT CAP', 'BASEBALL CAP', 'BERET', 'BICORNE', 'BOATER', 'BOWLER', 'DEERSTALKER', 'FEDORA', 'FEZ', 'FOOTBALL HELMET', 'GARRISON CAP', 'HARD HAT', 'MILITARY HELMET', 'MOTARBOARD', 'PITH HELMET', 'PORK PIE', 'SOMBERO', 'SOUTHWESTER', 'TOP HAT', 'ZUCCHETTO']
```

- 학습 3620장, 검증 100장, 테스트 100장, 클래스 20개입니다.


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
