---
title: "CGAN Headgear 04. 클래스별 샘플 확인"
date: 2026-12-03 12:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 클래스별 샘플 이미지 확인
- **핵심 역할:** 학습 전에 클래스마다 이미지 한 장씩 뽑아 데이터가 어떻게 생겼는지 눈으로 확인합니다.
- **샘플을 먼저 보는 이유**
  - 생성 모델은 정답 점수가 없어서, 학습 결과를 평가할 기준이 결국 "진짜 이미지가 어떻게 생겼는가"입니다.
  - 전처리(리사이즈, 정규화)가 이미지를 망가뜨리지 않았는지, 레이블과 이미지가 맞는지 바로 확인할 수 있습니다.
  - 클래스마다 배경과 구도가 제각각이라(흰 배경 제품 사진부터 사람 얼굴이나 글자가 함께 찍힌 사진까지) 생성 결과를 해석할 때 참고가 됩니다.

```python
class_samples = {}                                      # 클래스 번호 → 샘플 이미지 저장

for img, label in train_dataset:                        # 데이터셋을 순서대로 순회
    if label not in class_samples:                      # 그 클래스의 첫 이미지만 저장
        class_samples[label] = img.pnf
    if len(class_samples) == len(class_to_idx):         # 20개 클래스를 모두 모으면 중단
        break

num_classes = len(class_samples)                        # 클래스 수(num_classes) = 20
fig, axs = plt.subplots(1, num_classes, figsize=(num_classes * 3, 3))   # 클래스 수만큼 한 줄로 배치

for label in range(num_classes):
    img = class_samples[label].permute(1, 2, 0).numpy() # (채널, 높이, 너비) → (높이, 너비, 채널)
    img = img * 0.5 + 0.5                               # [-1, 1]로 정규화한 값을 [0, 1]로 되돌림
    axs[label].imshow(img)
    axs[label].axis('off')                              # 축 눈금 숨기기
    axs[label].set_title(idx_to_class[label], fontsize=10)   # 클래스 이름 표시

plt.tight_layout()
plt.show()
```

![클래스별 샘플 이미지)](/assets/mission/2026-12-03-cgan-headgear-4_output.png)


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
