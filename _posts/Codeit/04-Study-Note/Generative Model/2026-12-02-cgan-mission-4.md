---
title: "CGAN 04. 손실 함수 설정과 학습"
date: 2026-12-02 15:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. 하이퍼파라미터, 손실 함수, 옵티마이저
- 판별자 출력이 확률(0~1)이므로 이진 교차 엔트로피 `BCELoss` 사용
- 생성자와 판별자에 각각 `Adam` 옵티마이저를 따로 둠

```python
num_epochs = 30
lr = 0.0002
betas = (0.5, 0.999)                       # GAN에서 자주 쓰는 beta1 = 0.5
criterion = nn.BCELoss()
optimizer_G = torch.optim.Adam(gen.parameters(), lr=lr, betas=betas)
optimizer_D = torch.optim.Adam(disc.parameters(), lr=lr, betas=betas)
```

## 2. 학습 루프
- 매 배치마다 판별자 업데이트 → 생성자 업데이트 순서
- 판별자: 진짜 이미지는 1, 가짜 이미지는 0으로 맞추도록 학습
- 생성자: 가짜 이미지에 판별자가 1을 내도록 학습
- 판별자 손실은 진짜 손실과 가짜 손실의 평균

```python
g_losses, d_losses = [], []

gen.train()
disc.train()

for epoch in range(num_epochs):
    epoch_d_loss, epoch_g_loss = 0.0, 0.0

    for real_imgs, labels in train_loader:
        batch_size = real_imgs.size(0)
        real_imgs, labels = real_imgs.to(device), labels.to(device)

        valid = torch.ones(batch_size, 1, device=device)     # 진짜 정답 1
        fake = torch.zeros(batch_size, 1, device=device)     # 가짜 정답 0

        # (1) Discriminator 업데이트
        optimizer_D.zero_grad()
        real_loss = criterion(disc(real_imgs, labels), valid)

        z = torch.randn(batch_size, latent_dim, device=device)
        gen_labels = torch.randint(0, num_classes, (batch_size,), device=device)  # 생성용 임의 레이블
        fake_imgs = gen(z, gen_labels)

        fake_loss = criterion(disc(fake_imgs.detach(), gen_labels), fake)  # detach: 생성자는 이 단계에서 학습하지 않음

        d_loss = (real_loss + fake_loss) / 2
        d_loss.backward()
        optimizer_D.step()

        # (2) Generator 업데이트
        optimizer_G.zero_grad()
        g_loss = criterion(disc(fake_imgs, gen_labels), valid)    # 가짜를 1로 판별하게 만드는 손실
        g_loss.backward()
        optimizer_G.step()

        epoch_d_loss += d_loss.item()
        epoch_g_loss += g_loss.item()

    avg_d = epoch_d_loss / len(train_loader)    # 에폭 평균
    avg_g = epoch_g_loss / len(train_loader)
    d_losses.append(avg_d)
    g_losses.append(avg_g)

    print(f"[Epoch {epoch+1:02d}/{num_epochs:02d}] D_loss: {avg_d:.4f} | G_loss: {avg_g:.4f}")
```

```
[Epoch 01/30] D_loss: 0.6526 | G_loss: 0.8599
[Epoch 02/30] D_loss: 0.6352 | G_loss: 0.8754
[Epoch 03/30] D_loss: 0.6510 | G_loss: 0.8403
[Epoch 04/30] D_loss: 0.6646 | G_loss: 0.8097
[Epoch 05/30] D_loss: 0.6692 | G_loss: 0.8046
[Epoch 06/30] D_loss: 0.6696 | G_loss: 0.8035
[Epoch 07/30] D_loss: 0.6699 | G_loss: 0.8059
[Epoch 08/30] D_loss: 0.6697 | G_loss: 0.8051
[Epoch 09/30] D_loss: 0.6706 | G_loss: 0.8068
[Epoch 10/30] D_loss: 0.6707 | G_loss: 0.8055
[Epoch 11/30] D_loss: 0.6722 | G_loss: 0.8024
[Epoch 12/30] D_loss: 0.6733 | G_loss: 0.7990
[Epoch 13/30] D_loss: 0.6747 | G_loss: 0.7968
[Epoch 14/30] D_loss: 0.6733 | G_loss: 0.7966
[Epoch 15/30] D_loss: 0.6757 | G_loss: 0.7925
[Epoch 16/30] D_loss: 0.6749 | G_loss: 0.7958
[Epoch 17/30] D_loss: 0.6753 | G_loss: 0.7951
[Epoch 18/30] D_loss: 0.6759 | G_loss: 0.7971
[Epoch 19/30] D_loss: 0.6756 | G_loss: 0.7961
[Epoch 20/30] D_loss: 0.6756 | G_loss: 0.7973
[Epoch 21/30] D_loss: 0.6749 | G_loss: 0.7970
[Epoch 22/30] D_loss: 0.6749 | G_loss: 0.7941
[Epoch 23/30] D_loss: 0.6750 | G_loss: 0.7987
[Epoch 24/30] D_loss: 0.6753 | G_loss: 0.7956
[Epoch 25/30] D_loss: 0.6744 | G_loss: 0.7976
[Epoch 26/30] D_loss: 0.6750 | G_loss: 0.7960
[Epoch 27/30] D_loss: 0.6748 | G_loss: 0.7948
[Epoch 28/30] D_loss: 0.6748 | G_loss: 0.7960
[Epoch 29/30] D_loss: 0.6765 | G_loss: 0.7948
[Epoch 30/30] D_loss: 0.6753 | G_loss: 0.7919
```

- 판별자가 진짜와 가짜를 구분하지 못해 0.5를 출력하면 BCE는 −ln 0.5 ≈ 0.693이므로, 손실이 이 값 근처면 두 모델이 균형을 이룬 상태
- 1에폭 D 0.6526 / G 0.8599 → 30에폭 D 0.6753 / G 0.7919
- 6에폭 이후 D_loss는 0.670~0.677, G_loss는 0.79~0.81 범위에서 거의 변하지 않음
- 한쪽 손실이 0으로 떨어지거나 폭주하지 않음


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
