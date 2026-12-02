---
title: "CGAN 06. 배치 크기 32와 손실 스케일 변경 후 재학습"
date: 2026-12-02 17:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 배치 크기 변경과 모델 재생성
- 배치 크기를 128 → 32로 줄여 에폭당 가중치 업데이트 횟수를 늘림
- 이전 학습 가중치가 남지 않도록 `gen`, `disc`, 옵티마이저를 새로 만듦

```python
train_loader = torch.utils.data.DataLoader(train_dataset, batch_size=32, shuffle=True)

gen = Generator(latent_dim=100, num_classes=10, embed_dim=10, image_size=28).to(device)    # 초기 가중치로 재생성
disc = Discriminator(num_classes=10, image_size=28).to(device)

num_epochs = 30
lr = 0.0002
betas = (0.5, 0.999)

criterion = nn.BCELoss()
optimizer_G = torch.optim.Adam(gen.parameters(), lr=lr, betas=betas)
optimizer_D = torch.optim.Adam(disc.parameters(), lr=lr, betas=betas)

print(f"배치 크기: {train_loader.batch_size} | 1에폭당 업데이트 횟수: {len(train_loader)}회")
```

```
배치 크기: 32 | 1에폭당 업데이트 횟수: 1875회
```

- 60,000 ÷ 32 = 1,875회로, 128일 때(469회)의 약 4배
- 하이퍼파라미터(에폭 30, 학습률 0.0002, betas)는 그대로

## 2. 판별자 손실 스케일 변경
- 이전에는 `d_loss = (real_loss + fake_loss) / 2`로 판별자 손실을 평균내어, 생성자 손실과 크기를 맞추고 판별자 기울기를 절반으로 줄였음
- 1차 학습에서 판별자 손실이 0.675 근처에서 멈춘 것으로 보고, 나눗셈을 없애 `real_loss + fake_loss`로 바꿈
- ⚠️ 배치 크기와 손실 스케일을 동시에 바꿨기 때문에 각각의 효과는 따로 확인하지 못함

```python
g_losses, d_losses = [], []

gen.train()
disc.train()

for epoch in range(num_epochs):
    epoch_d_loss, epoch_g_loss = 0.0, 0.0

    for real_imgs, labels in train_loader:
        batch_size = real_imgs.size(0)
        real_imgs, labels = real_imgs.to(device), labels.to(device)

        valid = torch.ones(batch_size, 1, device=device)
        fake = torch.zeros(batch_size, 1, device=device)

        # (1) Discriminator 업데이트
        optimizer_D.zero_grad()
        real_loss = criterion(disc(real_imgs, labels), valid)

        z = torch.randn(batch_size, latent_dim, device=device)
        gen_labels = torch.randint(0, num_classes, (batch_size,), device=device)
        fake_imgs = gen(z, gen_labels)

        fake_loss = criterion(disc(fake_imgs.detach(), gen_labels), fake)

        d_loss = real_loss + fake_loss          # 나누기 2 제거
        d_loss.backward()
        optimizer_D.step()

        # (2) Generator 업데이트
        optimizer_G.zero_grad()
        g_loss = criterion(disc(fake_imgs, gen_labels), valid)
        g_loss.backward()
        optimizer_G.step()

        epoch_d_loss += d_loss.item()
        epoch_g_loss += g_loss.item()

    avg_d = epoch_d_loss / len(train_loader)
    avg_g = epoch_g_loss / len(train_loader)
    d_losses.append(avg_d)
    g_losses.append(avg_g)

    print(f"[Epoch {epoch+1:02d}/{num_epochs:02d}] D_loss: {avg_d:.4f} | G_loss: {avg_g:.4f}")
```

```
[Epoch 01/30] D_loss: 1.1584 | G_loss: 1.0271
[Epoch 02/30] D_loss: 1.3127 | G_loss: 0.8935
[Epoch 03/30] D_loss: 1.3511 | G_loss: 0.8334
[Epoch 04/30] D_loss: 1.3390 | G_loss: 0.8434
[Epoch 05/30] D_loss: 1.3425 | G_loss: 0.8411
[Epoch 06/30] D_loss: 1.3459 | G_loss: 0.8349
[Epoch 07/30] D_loss: 1.3466 | G_loss: 0.8326
[Epoch 08/30] D_loss: 1.3471 | G_loss: 0.8321
[Epoch 09/30] D_loss: 1.3496 | G_loss: 0.8288
[Epoch 10/30] D_loss: 1.3460 | G_loss: 0.8310
[Epoch 11/30] D_loss: 1.3416 | G_loss: 0.8348
[Epoch 12/30] D_loss: 1.3408 | G_loss: 0.8380
[Epoch 13/30] D_loss: 1.3397 | G_loss: 0.8368
[Epoch 14/30] D_loss: 1.3371 | G_loss: 0.8431
[Epoch 15/30] D_loss: 1.3317 | G_loss: 0.8486
[Epoch 16/30] D_loss: 1.3311 | G_loss: 0.8507
[Epoch 17/30] D_loss: 1.3282 | G_loss: 0.8546
[Epoch 18/30] D_loss: 1.3278 | G_loss: 0.8556
[Epoch 19/30] D_loss: 1.3238 | G_loss: 0.8611
[Epoch 20/30] D_loss: 1.3249 | G_loss: 0.8613
[Epoch 21/30] D_loss: 1.3243 | G_loss: 0.8629
[Epoch 22/30] D_loss: 1.3236 | G_loss: 0.8672
[Epoch 23/30] D_loss: 1.3205 | G_loss: 0.8702
[Epoch 24/30] D_loss: 1.3213 | G_loss: 0.8693
[Epoch 25/30] D_loss: 1.3187 | G_loss: 0.8723
[Epoch 26/30] D_loss: 1.3210 | G_loss: 0.8712
[Epoch 27/30] D_loss: 1.3168 | G_loss: 0.8746
[Epoch 28/30] D_loss: 1.3174 | G_loss: 0.8776
[Epoch 29/30] D_loss: 1.3157 | G_loss: 0.8814
[Epoch 30/30] D_loss: 1.3138 | G_loss: 0.8809
```

- 판별자 손실이 두 항의 합이라 균형점은 0.693 × 2 ≈ 1.386, 생성자 손실의 균형점은 0.693
- D_loss는 3에폭에 1.3511까지 올랐다가 1.3138까지 천천히 내려가고, G_loss는 9에폭 0.8288에서 0.8809까지 천천히 올라감
- 판별자가 조금씩 우위를 가져가는 방향으로 움직이지만 한쪽이 무너지지는 않음


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
