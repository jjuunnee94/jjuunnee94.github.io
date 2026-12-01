---
title: "Semantic Segmentation - 06. 50에폭 테스트 평가와 결과 분석"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 테스트 세트 정량 평가 (50에폭)

* 검증 `mIoU`가 가장 높았던 가중치(`best_unet_model.pth`)로 테스트 15장을 평가함

```python
model.load_state_dict(torch.load("best_unet_model.pth", map_location=device))  # 검증 기준 최고 가중치를 불러옴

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
최종 Test mIoU (15장 기준): 0.5247

클래스별 Test IoU:
   0. background             | IoU: 0.0000
   1. Team A                 | IoU: 0.6024
   2. Team B                 | IoU: 0.8355
   3. Goalkeeper A           | IoU: 0.4597
   4. Goalkeeper B           | IoU: 0.5750
   5. Audience               | IoU: 0.9072
   6. Coaches & Officials    | Test 세트 내 미등장
   7. Ball                   | IoU: 0.0000
   8. Ground                 | IoU: 0.9733
   9. Advertisements         | IoU: 0.8195
  10. Referee                | IoU: 0.0000
  11. Goal Bar               | IoU: 0.5997
```

* Test mIoU 0.5247은 테스트에 등장한 11개 클래스(`Coaches & Officials`는 미등장)의 평균임
* `Ground`(0.9733), `Audience`(0.9072), `Team B`(0.8355), `Advertisements`(0.8195)는 높고, `background`, `Ball`, `Referee`는 IoU가 0.0000임

## 2. 예측 결과 시각화

* 테스트 세트 15장에 대해 원본 이미지, 정답 마스크, 예측 마스크를 나란히 그림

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

![50 Epoch 모델의 테스트 15장 예측 결과 (원본 / 정답 / 예측)](/assets/mission/12-01-image-segmentation-6_test_50.png)

* **강점 영역:** 넓은 면적을 차지하는 경기장 잔디(`Ground`), 관중석(`Audience`), 광고판(`Advertisements`)과 근거리 선수(`Team A/B`)의 실루엣과 경계를 비교적 안정적으로 분할함
* **한계 및 오분류 영역:** 유니폼 색상이 비슷하거나 겹친 선수 경계와 픽셀 비중이 극히 작은 객체(`Ball`, 원거리 `Goal Bar`)에서 경계 뭉개짐이나 미탐지가 보임. `Referee`는 정답과 다른 클래스로 예측되는 프레임이 많았고(Test [02]~[08]), 광고판 글자 구간(Test [00], [01])에는 점 노이즈가 섞임

## 3. IoU가 0인 클래스 원인 확인

* `background`, `Ball`, `Referee`의 IoU가 0이라서 학습·테스트 정답의 클래스별 픽셀 비율을 확인함 (`train_set`은 증강이 적용된 상태)

```python
def class_pixel_ratio(dataset):  # 클래스별 픽셀 비율(%)을 구하는 함수
    counts = np.zeros(num_classes)  # 클래스별 픽셀 수를 담을 칸 12개
    for _, mask in dataset:  # 데이터셋의 (이미지, 마스크)를 하나씩 꺼냄
        counts += np.bincount(mask.numpy().ravel(), minlength=num_classes)  # 마스크 픽셀을 한 줄로 펴서 클래스별 개수를 셈
    return counts / counts.sum() * 100  # 전체 대비 비율(%)로 변환

for name, ds in [("train", train_set), ("test", test_set)]:  # 분할별로 확인
    ratio = class_pixel_ratio(ds)  # 클래스별 비율 계산
    print(name, {class_names[i]: round(r, 2) for i, r in enumerate(ratio)})  # 클래스 이름: 비율(%) 출력
```

```
train {'background': np.float64(3.67), 'Team A': np.float64(6.25), 'Team B': np.float64(7.41), 'Goalkeeper A': np.float64(1.38), 'Goalkeeper B': np.float64(0.45), 'Audience': np.float64(19.22), 'Coaches & Officials': np.float64(0.0), 'Ball': np.float64(0.14), 'Ground': np.float64(44.93), 'Advertisements': np.float64(15.28), 'Referee': np.float64(0.37), 'Goal Bar': np.float64(0.9)}
test {'background': np.float64(0.0), 'Team A': np.float64(2.3), 'Team B': np.float64(4.42), 'Goalkeeper A': np.float64(0.41), 'Goalkeeper B': np.float64(1.0), 'Audience': np.float64(27.74), 'Coaches & Officials': np.float64(0.0), 'Ball': np.float64(0.08), 'Ground': np.float64(47.59), 'Advertisements': np.float64(14.37), 'Referee': np.float64(0.75), 'Goal Bar': np.float64(1.34)}
```

* `background`는 train 3.67%, test 0.00%임. 테스트 정답에는 배경이 없는데 학습 마스크에는 있어서, 모델이 배경을 예측하면 그 클래스의 IoU가 0이 됨
* `Ball`(train 0.14%, test 0.08%), `Referee`(0.37%, 0.75%), `Goalkeeper B`(0.45%, 1.00%)는 픽셀 비율이 1% 안팎이거나 그보다 작음
* `Coaches & Officials`는 train과 test 모두 소수점 둘째 자리까지 0.0%임

* 학습 마스크의 배경이 증강 때문인지 확인하려고, 증강 없이(`eval_transform`) 만든 train·val 마스크의 배경 비율을 다시 계산함

```python
for name, ids in [("train", train_ids), ("val", validation_ids)]:  # 증강 없이 확인할 분할
    ds = FootballSegmentationDataset(ids, image_index, eval_transform)  # Resize만 적용하는 변환으로 데이터셋 생성
    print(name, "background(%):", round(class_pixel_ratio(ds)[0], 2))  # 클래스 0(background) 비율만 출력
```

```
train background(%): 0.0
val background(%): 0.0
```

* 증강이 없는 train·val 마스크에는 배경이 0.0%이므로, 학습 마스크의 배경 3.67%는 증강으로 생긴 것임. 이동·회전(`Affine`)으로 비게 된 가장자리가 클래스 0(배경)으로 채워진 것으로 판단함

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
