---
title: "CGAN 07. 재학습 후 클래스별 생성 결과"
date: 2026-12-03 17:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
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

- 1차 결과에 있던 배경의 하얀 얼룩과 흐릿한 경계선이 사라짐
- T-shirt/top부터 Ankle boot까지 클래스별 실루엣과 내부 디테일이 또렷해짐
- 같은 구조의 모델이 배치 크기 128 → 32, 판별자 손실 `/ 2` 제거만으로 결과가 달라짐


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
