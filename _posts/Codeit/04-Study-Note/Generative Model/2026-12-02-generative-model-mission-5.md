---
title: "CGAN 05. 결과 확인"
date: 2026-12-02 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, generative-model, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 에폭별 손실 그래프

```python
plt.figure(figsize=(10, 4))

plt.plot(d_losses, label="Discriminator Loss")   # 판별자 손실
plt.plot(g_losses, label="Generator Loss")       # 생성자 손실

plt.title("CGAN Training Loss over 30 Epochs")
plt.xlabel("Epoch")
plt.ylabel("Loss")
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

![에폭별 손실 그래프)](/assets/mission/2026-12-02-cgan-mission-5_graph.png)

- 5에폭 안에서 모양이 잡힌 뒤, 두 곡선 모두 거의 평평하게 이어짐
- 손실만 보면 안정적으로 수렴한 것처럼 보임

## 2. 클래스별 생성 이미지
- 생성자를 평가 모드(`eval()`)로 바꾸고, 클래스 0~9를 5번씩 반복해 총 50장 생성
- 노이즈는 장마다 새로 뽑음
- 출력을 −1~1에서 0~1로 되돌려(`(x + 1) / 2`) 흑백으로 표시

```python
idx_to_class = {i: class_name for i, class_name in enumerate(train_dataset.classes)}

gen.eval()          # BatchNorm을 평가 모드로

n_samples = 5       # 클래스당 5장

with torch.no_grad():
    z = torch.randn(n_samples * num_classes, latent_dim, device=device)
    labels = torch.arange(num_classes, device=device).repeat(n_samples)   # 0~9를 5번 반복
    gen_imgs = gen(noise=z, labels=labels)
    gen_imgs = (gen_imgs + 1) / 2        # -1~1 → 0~1

gen_imgs = gen_imgs.cpu().squeeze(1)     # (50, 1, 28, 28) → (50, 28, 28)

fig, axes = plt.subplots(n_samples, num_classes, figsize=(15, 8))
for row in range(n_samples):
    for col in range(num_classes):
        idx = row * num_classes + col
        axes[row, col].imshow(gen_imgs[idx], cmap="gray")
        axes[row, col].axis("off")
        if row == 0:
            axes[row, col].set_title(idx_to_class[col], fontsize=9)       # 맨 윗줄에 클래스 이름

plt.tight_layout()
plt.show()
```

![클래스별 생성 이미지)](/assets/mission/2026-12-02-cgan-mission-5_output.png)

- 레이블 순서대로 T-shirt/top부터 Ankle boot까지 클래스별 이미지가 생성됨
- 의류 모양은 나오지만 배경에 하얀 얼룩이 있고 경계선이 흐릿함
- 손실이 안정적이어도 이미지 품질은 만족스럽지 않았음


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
