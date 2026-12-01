---
title: "Semantic Segmentation - 08. 100에폭 테스트 평가와 후기"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 테스트 세트 정량 평가 (100에폭)

* 100에폭 학습에서 검증 `mIoU`가 가장 높았던 가중치(`best_unet_model_100.pth`)로 테스트 15장을 평가함

```python
model.load_state_dict(torch.load("best_unet_model_100.pth", map_location=device))  # 검증 기준 최고 가중치를 불러옴

test_iou, present = evaluate(model, test_loader, num_classes)  # 테스트 세트 클래스별 IoU
test_miou = test_iou[present].mean().item()  # 등장한 클래스 평균 = Test mIoU

print(f"최종 Test mIoU (15장 기준): {test_miou:.4f}\n")  # Test mIoU 출력
print("클래스별 Test IoU:")  # 클래스별 결과 제목
for idx in range(num_classes):  # 클래스별로 출력
    if present[idx]:  # 테스트에 등장한 클래스면
        print(f"  {idx:2d}. {class_names[idx]:22s} | IoU: {test_iou[idx]:.4f}")  # 클래스 이름과 IoU 출력
    else:  # 등장하지 않았으면
        print(f"  {idx:2d}. {class_names[idx]:22s} | Test 세트 내 미등장")  # 미등장 표시
```

```
최종 Test mIoU (15장 기준): 0.6744

클래스별 Test IoU:
   0. background             | IoU: 0.0000
   1. Team A                 | IoU: 0.7199
   2. Team B                 | IoU: 0.8486
   3. Goalkeeper A           | IoU: 0.5544
   4. Goalkeeper B           | IoU: 0.6745
   5. Audience               | IoU: 0.9185
   6. Coaches & Officials    | Test 세트 내 미등장
   7. Ball                   | IoU: 0.5576
   8. Ground                 | IoU: 0.9743
   9. Advertisements         | IoU: 0.8388
  10. Referee                | IoU: 0.5629
  11. Goal Bar               | IoU: 0.7687
```

| 클래스 | 50 Epoch | 100 Epoch |
|:---:|:---:|:---:|
| background | 0.0000 | 0.0000 |
| Team A | 0.6024 | 0.7199 |
| Team B | 0.8355 | 0.8486 |
| Goalkeeper A | 0.4597 | 0.5544 |
| Goalkeeper B | 0.5750 | 0.6745 |
| Audience | 0.9072 | 0.9185 |
| Coaches & Officials | 미등장 | 미등장 |
| Ball | 0.0000 | **0.5576** |
| Ground | 0.9733 | 0.9743 |
| Advertisements | 0.8195 | 0.8388 |
| Referee | 0.0000 | **0.5629** |
| Goal Bar | 0.5997 | 0.7687 |
| **Test mIoU (11개)** | 0.5247 | **0.6744** |
| 배경 제외 평균 (10개) | 0.5772 | 0.7418 |

* Test mIoU는 0.5247에서 0.6744로 0.1497 올랐고, 그중 `Ball`과 `Referee`가 0에서 0.56 안팎이 된 효과가 (0.5576 + 0.5629) ÷ 11 ≈ 0.102로 상승폭의 약 68%임
* 나머지 클래스도 대부분 올랐으며(`Team A` +0.12, `Goalkeeper A·B` +0.09~0.10, `Goal Bar` +0.17), `Ground`는 이미 0.97이라 거의 그대로임
* 검증 `mIoU`는 0.014 올랐는데 테스트는 0.15 올라 개선폭이 크게 다름. 테스트 15장이 사실상 5개 장면이고 공과 심판은 화면에서 매우 작아서, 몇 프레임에서 잡히느냐에 따라 IoU가 0과 0.56 사이에서 크게 달라질 수 있음
* `background`는 여전히 0.0000이며, 이 값 때문에 평균이 0.7418에서 0.6744로 내려감

## 2. 예측 결과 시각화

* 100에폭 모델로 테스트 15장의 원본 이미지, 정답 마스크, 예측 마스크를 나란히 그림

```python
palette = plt.cm.tab20(np.linspace(0, 1, num_classes))[:, :3]  # 클래스별 색상 12개 (RGB)

def colorize(mask):  # 클래스 인덱스 마스크를 색상 이미지로 변환
    return palette[mask]  # 인덱스 → 색상

def show_all_predictions(model, dataset):  # 이미지·정답·예측을 나란히 그리는 함수
    model.eval()  # 평가 모드
    num_samples = len(dataset)  # 샘플 수 (전체 15장)
    fig, axes = plt.subplots(num_samples, 3, figsize=(15, 4.2 * num_samples))  # 샘플 수 × 3열 그래프 영역

    for row in range(num_samples):  # 샘플마다 한 행씩
        image, mask = dataset[row]  # 이미지와 정답 마스크 가져오기
        with torch.no_grad():  # 기울기 계산 끔
            pred = model(image.unsqueeze(0).to(device)).argmax(dim=1)[0].cpu().numpy()  # 배치 차원을 추가해 예측하고 클래스 인덱스 마스크로 변환

        axes[row, 0].imshow(image.permute(1, 2, 0).numpy())  # 1열: 원본 이미지 ((C, H, W) → (H, W, C))
        axes[row, 0].set_title(f"Test [{row:02d}] Original Image", fontweight="bold")  # 제목

        axes[row, 1].imshow(colorize(mask.numpy()))  # 2열: 정답 마스크
        axes[row, 1].set_title(f"Test [{row:02d}] Ground Truth", fontweight="bold")  # 제목

        axes[row, 2].imshow(colorize(pred))  # 3열: 예측 마스크
        axes[row, 2].set_title(f"Test [{row:02d}] U-Net Prediction", fontweight="bold")  # 제목

        for col in range(3):  # 세 칸 모두
            axes[row, col].axis("off")  # 축 숨기기

    plt.tight_layout()  # 간격 자동 조정
    plt.show()  # 그림 출력

show_all_predictions(model, test_set)  # 테스트 세트 15장 전체 시각화
```

![100 Epoch 모델의 테스트 15장 예측 결과 (원본 / 정답 / 예측)](/assets/mission/12-01-image-segmentation-8_test_100.png)

* **강점 영역:** 넓은 면적을 차지하는 경기장 잔디(`Ground`), 관중석(`Audience`), 광고판(`Advertisements`)과 근거리 선수(`Team A/B`)의 실루엣과 경계를 안정적으로 분할함. 50 Epoch에서 검출되지 않던 `Referee`(IoU 0.5629)와 `Ball`(IoU 0.5576)이 일부 프레임에서 정답 위치에 예측되기 시작함
* **한계 및 오분류 영역:** 광고판 글자가 있는 구간(Test [00], [01])에서 광고판과 잔디가 섞여 점 노이즈 형태로 오분류됨. `Goalkeeper A`(0.5544)와 `Ball`은 프레임에 따라 예측이 누락되거나 위치가 어긋남

## 3. 평가 후기 및 개선할 점

* **평가 후기 및 개선할 점:**   
    모델 선택은 검증 세트 `mIoU` 기준으로 했으나, 50 Epoch 모델의 테스트 평가까지 수행한 뒤 검증 성능이 계속 증가하는 것을 보고 100 Epoch으로 개선한 것과 개선을 1가지만 한 것이 아쉬웠습니다. 검증성능을 더 분석한 뒤 더 다양한 개선을 하고 마지막에 테스트를 진행해야겠습니다.

    **- AI 평가 -**

    * **개선할 점:** 이번에는 에폭 수(50 → 100)만 조정했으며, 아래 항목은 시도하지 않았음
        * **증강 가장자리 처리:** 증강 적용 학습 마스크에만 배경이 3.67% 생기고 테스트 정답에는 0%여서 `background` IoU가 0이 됨 (`Affine`의 가장자리 처리 수정 필요)
        * **희귀 클래스 대응:** `Ball`(0.14%), `Referee`(0.37%) 등 픽셀 비율이 낮은 클래스에 클래스 가중치나 Focal Loss 적용
        * **모델 구조:** 사전학습 인코더나 `UNet++` 등 개선된 구조 적용
        * **하이퍼파라미터 튜닝:** 학습률, 배치 크기 비교 실험
        * **평가 신뢰도:** 테스트 15장이 사실상 5개 장면이라 작은 객체 IoU의 변동이 큼 (장면 단위 분할 필요)

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
