---
title: "Semantic Segmentation - 07. 100에폭 재학습"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 100에폭 재학습

* 50에폭까지 검증 `mIoU`가 계속 올라서, 에폭을 늘려 처음부터 다시 학습함
* 바뀐 곳은 `num_epochs`(50 → 100)와 체크포인트 파일명(`best_unet_model_100.pth`) 두 곳이며, 모델·옵티마이저·스케줄러를 새로 만들어 처음부터 학습함

```python
model = UNet(n_classes=num_classes).to(device)  # 새 모델 생성 (처음부터 학습)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)  # Adam 옵티마이저, 학습률 1e-3
cross_entropy = nn.CrossEntropyLoss()  # 픽셀별 분류 손실

num_epochs = 100  # 전체 에폭 수 (50 → 100으로 변경)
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
            torch.save(model.state_dict(), "best_unet_model_100.pth")  # 가중치 저장 (파일명을 100에폭용으로 변경)
            saved_msg = " [Best 저장]"  # 저장 표시

        print(  # 로그 출력
            f"Epoch {epoch+1:2d}/{num_epochs} | "  # 에폭 번호
            f"Loss: {avg_loss:.3f} | "  # 평균 학습 손실
            f"Val mIoU: {val_miou:.3f} | "  # 검증 mIoU
            f"LR: {current_lr:.5f}{saved_msg}"  # 현재 학습률과 저장 표시
        )
```

```
Epoch  1/100 | Loss: 3.052 | Val mIoU: 0.010 | LR: 0.00100 [Best 저장]
Epoch  5/100 | Loss: 1.624 | Val mIoU: 0.219 | LR: 0.00100 [Best 저장]
Epoch 10/100 | Loss: 1.241 | Val mIoU: 0.356 | LR: 0.00098 [Best 저장]
Epoch 15/100 | Loss: 1.052 | Val mIoU: 0.383 | LR: 0.00095 [Best 저장]
Epoch 20/100 | Loss: 0.984 | Val mIoU: 0.409 | LR: 0.00091 [Best 저장]
Epoch 25/100 | Loss: 0.902 | Val mIoU: 0.441 | LR: 0.00086 [Best 저장]
Epoch 30/100 | Loss: 0.869 | Val mIoU: 0.463 | LR: 0.00080 [Best 저장]
Epoch 35/100 | Loss: 0.756 | Val mIoU: 0.553 | LR: 0.00074 [Best 저장]
Epoch 40/100 | Loss: 0.687 | Val mIoU: 0.519 | LR: 0.00066
Epoch 45/100 | Loss: 0.649 | Val mIoU: 0.528 | LR: 0.00059
Epoch 50/100 | Loss: 0.649 | Val mIoU: 0.521 | LR: 0.00051
Epoch 55/100 | Loss: 0.605 | Val mIoU: 0.553 | LR: 0.00043
Epoch 60/100 | Loss: 0.565 | Val mIoU: 0.553 | LR: 0.00035
Epoch 65/100 | Loss: 0.517 | Val mIoU: 0.556 | LR: 0.00028 [Best 저장]
Epoch 70/100 | Loss: 0.502 | Val mIoU: 0.573 | LR: 0.00021 [Best 저장]
Epoch 75/100 | Loss: 0.477 | Val mIoU: 0.558 | LR: 0.00015
Epoch 80/100 | Loss: 0.482 | Val mIoU: 0.574 | LR: 0.00010 [Best 저장]
Epoch 85/100 | Loss: 0.456 | Val mIoU: 0.562 | LR: 0.00006
Epoch 90/100 | Loss: 0.445 | Val mIoU: 0.585 | LR: 0.00002 [Best 저장]
Epoch 95/100 | Loss: 0.428 | Val mIoU: 0.585 | LR: 0.00001 [Best 저장]
Epoch 100/100 | Loss: 0.553 | Val mIoU: 0.591 | LR: 0.00000 [Best 저장]
```

* `T_max=num_epochs - 1`이므로 코사인 스케줄이 100에폭에서 학습률 0에 도달하며, 50에폭 시점의 학습률은 0.00051로 50에폭 학습 때의 같은 시점(0.00000)보다 높게 유지됨
* 검증 `mIoU`는 35에폭 0.553 이후 40~50에폭에 0.519~0.528로 내려갔다가 회복했고, 90에폭 이후 0.585 → 0.585 → 0.591로 수렴함

## 2. 학습 곡선

* 에폭별 `Train Loss`와 5에폭마다 측정한 검증 `mIoU`를 그래프로 그림

```python
fig, axes = plt.subplots(1, 2, figsize=(13, 4))  # 1행 2열 그래프 영역 생성

axes[0].plot(range(1, num_epochs + 1), history["train_loss"], color="#1f77b4", linewidth=2)  # 에폭별 학습 손실 곡선
axes[0].set_title("Train Loss (CE + Dice)", fontsize=12, fontweight="bold")  # 제목
axes[0].set_xlabel("Epoch")  # x축 이름
axes[0].set_ylabel("Loss")  # y축 이름
axes[0].grid(True, linestyle="--", alpha=0.5)  # 점선 격자

axes[1].plot(history["val_epochs"], history["val_miou"], marker="o", color="#2ca02c", linewidth=2)  # 5에폭마다 측정한 검증 mIoU
axes[1].set_title("Validation mIoU", fontsize=12, fontweight="bold")  # 제목
axes[1].set_xlabel("Epoch")  # x축 이름
axes[1].set_ylabel("mIoU")  # y축 이름
axes[1].set_ylim(0, 0.7)  # y축 범위를 0~0.7로 고정
axes[1].grid(True, linestyle="--", alpha=0.5)  # 점선 격자

plt.tight_layout()  # 그래프 간격 자동 조정
plt.show()  # 그래프 출력
```

![100 Epoch 학습 손실(Train Loss) 및 검증 mIoU 곡선](/assets/mission/12-01-image-segmentation-7_graph.png)

* **`Train Loss`:** 초기 3.052에서 시작해 100에폭에 0.553까지 줄었음. 출력된 에폭 중 최저는 0.428(95에폭)이고, 95에폭에서 100에폭으로 0.428에서 0.553으로 올랐으나 원인은 확인하지 못함. 100에폭의 학습률이 거의 0이고 같은 에폭의 검증 mIoU는 최고값임
* **`Validation mIoU`:** 최고 0.591(100에폭)로 50에폭(0.577) 대비 0.014 올랐음
* **해석:** 검증 세트가 15장이라 에폭 사이 변동폭(최대 약 0.03)이 개선폭보다 커서, 검증 성능만으로는 100에폭의 효과를 단정하기 어려움

| 구분 | 50 Epoch | 100 Epoch |
|:---:|:---:|:---:|
| 최종 Train Loss | 0.693 | 0.553 |
| 최고 Val mIoU | 0.577 | **0.591** |

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
