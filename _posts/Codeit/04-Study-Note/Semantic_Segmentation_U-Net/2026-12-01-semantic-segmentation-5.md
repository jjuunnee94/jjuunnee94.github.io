---
title: "Semantic Segmentation - 05. 1에폭 벤치마크와 50에폭 학습"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 1에폭 소요 시간 측정

* `512 x 512` 입력, `mps`, `batch_size = 4` 기준으로 1에폭(학습 + 검증)이 걸리는 시간을 재서 전체 학습 시간을 가늠함

```python
import time  # 시간 측정

test_model = UNet(n_classes=num_classes).to(device)  # 측정용 새 모델 생성
optimizer = torch.optim.Adam(test_model.parameters(), lr=1e-3)  # Adam 옵티마이저, 학습률 1e-3
cross_entropy = nn.CrossEntropyLoss()  # 픽셀별 분류 손실

start_time = time.time()  # 시작 시각 기록

test_model.train()  # 학습 모드
running_loss = 0.0  # 손실 누적값 초기화
for images, masks in train_loader:  # 학습 데이터를 배치 단위로 순회
    images, masks = images.to(device), masks.to(device)  # 입력과 정답을 장치로 이동
    logits = test_model(images)  # 순전파: 클래스별 점수 계산
    loss = cross_entropy(logits, masks) + dice_loss(logits, masks)  # 복합 손실 = CrossEntropy + Dice

    optimizer.zero_grad()  # 이전 기울기 초기화
    loss.backward()  # 역전파로 기울기 계산
    optimizer.step()  # 가중치 갱신
    running_loss += loss.item()  # 배치 손실 누적

val_iou, present = evaluate(test_model, validation_loader, num_classes)  # 검증 세트 클래스별 IoU
val_miou = val_iou[present].mean().item()  # 등장한 클래스만 평균해 mIoU 계산

elapsed = time.time() - start_time  # 경과 시간(초)
print(f"1 Epoch 소요 시간: {elapsed:.2f}초 | Train Loss: {running_loss / len(train_loader):.3f} | Val mIoU: {val_miou:.3f}")  # 시간, 평균 학습 손실, 검증 mIoU 출력
```

```
1 Epoch 소요 시간: 12.43초 | Train Loss: 2.642 | Val mIoU: 0.072
```

* 1에폭이 12.43초이므로 50에폭은 약 10분(12.43 × 50 ≈ 622초)으로 예상함
* 이 측정은 워밍업과 스케줄러 없이 학습률 1e-3으로 1에폭만 돌린 값이라, 아래 본 학습의 1에폭 값(Loss 3.040, Val mIoU 0.010)과는 다름

## 2. 50에폭 학습

* **학습 설정:** `512 x 512` 입력, `batch_size = 4`, `Adam`(`lr = 1e-3`), `CrossEntropy + Dice` 복합 손실
* **학습률 스케줄:** 1에폭 동안 `LinearLR`로 학습률을 0.1배에서 1배까지 올리는 워밍업을 하고, 이후 `CosineAnnealingLR`로 점진적으로 줄임
* **체크포인트:** 1에폭과 5에폭마다 검증 `mIoU`를 계산해 최고 기록을 갱신하면 가중치를 `best_unet_model.pth`로 저장함

```python
model = UNet(n_classes=num_classes).to(device)  # 새 모델 생성 (처음부터 학습)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)  # Adam 옵티마이저, 학습률 1e-3
cross_entropy = nn.CrossEntropyLoss()  # 픽셀별 분류 손실

num_epochs = 50  # 전체 에폭 수
warmup = torch.optim.lr_scheduler.LinearLR(  # 워밍업: 학습률을 서서히 키우는 스케줄러
    optimizer, start_factor=0.1, total_iters=len(train_loader)  # 0.1배(1e-4)에서 시작해 1에폭(배치 수) 동안 1배까지 증가
)
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(  # 코사인 곡선으로 학습률을 줄이는 스케줄러
    optimizer, T_max=num_epochs - 1  # 마지막 에폭에서 학습률 0에 도달
)

best_miou = 0.0  # 지금까지의 최고 검증 mIoU
history = {"train_loss": [], "val_miou": [], "val_epochs": []}  # 그래프용 기록 저장소

for epoch in range(num_epochs):  # 에폭 반복
    model.train()  # 학습 모드
    running_loss = 0.0  # 에폭 손실 누적값 초기화

    for images, masks in train_loader:  # 배치 단위로 학습
        images, masks = images.to(device), masks.to(device)  # 입력과 정답을 장치로 이동
        logits = model(images)  # 순전파
        loss = cross_entropy(logits, masks) + dice_loss(logits, masks)  # 복합 손실 = CrossEntropy + Dice

        optimizer.zero_grad()  # 이전 기울기 초기화
        loss.backward()  # 역전파
        optimizer.step()  # 가중치 갱신
        running_loss += loss.item()  # 배치 손실 누적

        if epoch == 0:  # 첫 에폭에서만
            warmup.step()  # 배치마다 워밍업 진행 (학습률 상승)

    if epoch > 0:  # 두 번째 에폭부터
        scheduler.step()  # 에폭마다 코사인 스케줄 진행

    avg_loss = running_loss / len(train_loader)  # 에폭 평균 손실
    history["train_loss"].append(avg_loss)  # 손실 기록

    if epoch == 0 or (epoch + 1) % 5 == 0:  # 1에폭과 5의 배수 에폭마다 검증
        val_iou, present = evaluate(model, validation_loader, num_classes)  # 검증 세트 클래스별 IoU
        val_miou = val_iou[present].mean().item()  # 등장한 클래스 평균 = 검증 mIoU
        current_lr = optimizer.param_groups[0]["lr"]  # 현재 학습률

        history["val_miou"].append(val_miou)  # 검증 mIoU 기록
        history["val_epochs"].append(epoch + 1)  # 검증한 에폭 번호 기록

        saved_msg = ""  # 저장 표시 초기화
        if val_miou > best_miou:  # 최고 기록을 넘으면
            best_miou = val_miou  # 최고 기록 갱신
            torch.save(model.state_dict(), "best_unet_model.pth")  # 가중치 저장
            saved_msg = " [Best 저장]"  # 저장 표시

        print(  # 로그 출력
            f"Epoch {epoch+1:2d}/{num_epochs} | "  # 에폭 번호
            f"Loss: {avg_loss:.3f} | "  # 평균 학습 손실
            f"Val mIoU: {val_miou:.3f} | "  # 검증 mIoU
            f"LR: {current_lr:.5f}{saved_msg}"  # 현재 학습률과 저장 표시
        )
```

```
Epoch  1/50 | Loss: 3.040 | Val mIoU: 0.010 | LR: 0.00100 [Best 저장]
Epoch  5/50 | Loss: 1.754 | Val mIoU: 0.238 | LR: 0.00098 [Best 저장]
Epoch 10/50 | Loss: 1.318 | Val mIoU: 0.319 | LR: 0.00092 [Best 저장]
Epoch 15/50 | Loss: 1.085 | Val mIoU: 0.366 | LR: 0.00081 [Best 저장]
Epoch 20/50 | Loss: 1.000 | Val mIoU: 0.421 | LR: 0.00067 [Best 저장]
Epoch 25/50 | Loss: 0.905 | Val mIoU: 0.466 | LR: 0.00052 [Best 저장]
Epoch 30/50 | Loss: 0.860 | Val mIoU: 0.502 | LR: 0.00036 [Best 저장]
Epoch 35/50 | Loss: 0.788 | Val mIoU: 0.555 | LR: 0.00021 [Best 저장]
Epoch 40/50 | Loss: 0.676 | Val mIoU: 0.567 | LR: 0.00010 [Best 저장]
Epoch 45/50 | Loss: 0.681 | Val mIoU: 0.570 | LR: 0.00003 [Best 저장]
Epoch 50/50 | Loss: 0.693 | Val mIoU: 0.577 | LR: 0.00000 [Best 저장]
```

* `len(train_loader)`가 18(70장 ÷ 4장, 올림)이라 1에폭 동안 `warmup.step()`이 18번 호출되어 학습률이 1e-4에서 1e-3까지 올라가고, `scheduler.step()`은 2에폭부터 에폭마다 한 번 호출됨
* `T_max=num_epochs - 1`이라 마지막(50) 에폭의 학습률이 0.00000이 됨
* Train Loss는 3.040에서 0.693으로 줄었고, Val mIoU는 평가할 때마다 올라 0.010에서 0.577(50에폭)이 최고였음

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
