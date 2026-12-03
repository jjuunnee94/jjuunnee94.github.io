---
title: "CGAN 07. 재학습 후 클래스별 생성 결과"
date: 2026-12-02 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, generative-model, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 재학습한 생성자로 클래스별 이미지 생성
- 05편과 같은 방식으로 클래스 0~9를 5번씩 생성해 1차 결과와 비교
- 이번에는 `imshow`에 `vmin=0, vmax=1`을 지정해 0~1 범위를 고정

```python
idx_to_class = {i: class_name for i, class_name in enumerate(train_dataset.classes)}

gen.eval()

n_samples = 5

with torch.no_grad():
    z = torch.randn(n_samples * num_classes, latent_dim, device=device)
    labels = torch.arange(num_classes, device=device).repeat(n_samples)
    gen_imgs = gen(noise=z, labels=labels)
    gen_imgs = (gen_imgs + 1) / 2

gen_imgs = gen_imgs.cpu().squeeze(1)

fig, axes = plt.subplots(n_samples, num_classes, figsize=(15, 8))
for row in range(n_samples):
    for col in range(num_classes):
        idx = row * num_classes + col
        axes[row, col].imshow(gen_imgs[idx], cmap="gray", vmin=0, vmax=1)    # 밝기 범위 고정
        axes[row, col].axis("off")
        if row == 0:
            axes[row, col].set_title(idx_to_class[col], fontsize=9)

plt.tight_layout()
plt.show()
```

![재학습한 클래스별 생성 이미지)](/assets/mission/2026-12-02-cgan-mission-7_output.png)

## 2. 결론
- **두 조건 동시 변경에 따른 화질 개선 확인:** 배치 크기 축소(`128 → 32`)와 판별자 손실의 `/ 2` 제거를 함께 적용한 결과, 1차 학습 대비 배경 노이즈가 사라지고 클래스별 의류 실루엣이 뚜렷하게 개선됨
- **시각화 기준 고정:** `imshow`에 `vmin=0, vmax=1`을 지정해 자동 스케일링으로 인한 명암 차이를 막음
- **실험 설계상 아쉬웠던 점 (원인 분리 불가):** 06편에서 **배치 크기 축소**와 **판별자 손실 수식 수정(`/ 2` 제거)**을 동시에 적용했기 때문에, 어느 한쪽의 단독 효과인지 두 요소의 결합 효과인지 분리해 단정할 수 없다는 점이 아쉬움

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
