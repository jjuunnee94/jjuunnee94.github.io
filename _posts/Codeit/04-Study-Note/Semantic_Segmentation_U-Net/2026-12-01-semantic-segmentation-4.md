---
title: "Semantic Segmentation - 04. 손실 함수와 평가 지표"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. Dice 손실과 평가 함수

* **복합 손실(`CE + Dice`):** 픽셀 단위 분류를 보는 `CrossEntropyLoss`와 클래스 간 면적 불균형(잔디·배경은 많고 공·골대는 적음)을 보정하는 `Dice` 손실을 합산해 사용함
* **평가 지표(`mIoU`):** 클래스별 IoU(교집합 ÷ 합집합)를 구한 뒤, 평가 세트에 실제로 등장한 클래스만 평균함

```python
def dice_loss(logits, targets, smooth=1.0):  # Dice 손실: 예측과 정답이 겹치는 정도를 손실로 변환
    num_classes = logits.shape[1]  # 클래스 수 (로짓의 채널 수)
    probabilities = F.softmax(logits, dim=1)  # 클래스 방향으로 softmax → 확률
    targets_onehot = F.one_hot(targets, num_classes).permute(0, 3, 1, 2).float()  # 정답을 one-hot으로 바꾸고 (B, C, H, W) 순서로 정렬

    dims = (0, 2, 3)  # 배치·세로·가로 방향으로 합산
    intersection = (probabilities * targets_onehot).sum(dims)  # 클래스별 교집합 (확률 × 정답)
    cardinality = probabilities.sum(dims) + targets_onehot.sum(dims)  # 클래스별 예측 크기 + 정답 크기
    dice_per_class = (2.0 * intersection + smooth) / (cardinality + smooth)  # 클래스별 Dice (smooth로 0 나누기 방지)
    return 1.0 - dice_per_class.mean()  # 클래스 평균 Dice를 1에서 뺀 값이 손실


@torch.no_grad()  # 기울기 계산을 끄는 데코레이터 (평가용)
def evaluate(model, loader, num_classes):  # 클래스별 IoU를 계산하는 평가 함수
    model.eval()  # 평가 모드
    intersection = torch.zeros(num_classes)  # 클래스별 교집합 픽셀 수 누적용
    union = torch.zeros(num_classes)  # 클래스별 합집합 픽셀 수 누적용

    for images, masks in loader:  # 배치 단위로 순회
        predictions = model(images.to(device)).argmax(dim=1).cpu()  # 확률이 가장 높은 클래스를 예측값으로 선택
        for class_index in range(num_classes):  # 클래스별로 계산
            pred_pixels = (predictions == class_index)  # 해당 클래스로 예측한 픽셀
            target_pixels = (masks == class_index)  # 정답이 해당 클래스인 픽셀
            intersection[class_index] += (pred_pixels & target_pixels).sum()  # 둘 다 해당하는 픽셀 수 누적
            union[class_index] += (pred_pixels | target_pixels).sum()  # 둘 중 하나라도 해당하는 픽셀 수 누적

    iou = intersection / union.clamp(min=1)  # 클래스별 IoU (합집합이 0이어도 나누기 오류가 없도록 최소 1)
    present = union > 0  # 정답이나 예측에 한 번이라도 나온 클래스
    return iou, present  # 클래스별 IoU와 등장 여부 반환
```

* `dice_loss`는 `softmax` 확률과 정답 `one-hot`을 클래스별로 비교하고, `smooth=1.0`을 더해 정답이 없는 클래스에서도 0으로 나누지 않게 함
* `evaluate`는 배치마다 IoU를 구해 평균하지 않고, 클래스별 교집합과 합집합 픽셀 수를 전체 데이터에 누적한 뒤 마지막에 한 번 나눔
* `union.clamp(min=1)`은 합집합이 0인 클래스의 0 나누기를 막고, `present = union > 0`은 정답과 예측 모두에 없는 클래스를 평균에서 빼는 데 사용함
* 예측은 `argmax(dim=1)`으로 클래스 방향에서 점수가 가장 높은 클래스를 고르며, `masks`가 CPU에 있어서 예측도 `.cpu()`로 옮겨 비교함

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
