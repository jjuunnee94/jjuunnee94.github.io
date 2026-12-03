---
title: "CGAN Headgear 10. 50에폭 학습"
date: 2026-12-03 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 50에폭 학습과 에폭별 결과 저장
- **핵심 역할:** 50에폭을 학습하면서 10에폭마다 체크포인트와 생성 이미지를 저장합니다.
- **구성**
  - 학습 루프: 08편과 같습니다(판별자 → 생성자 순서). 에폭마다 소요 시간과 D·G 손실을 출력합니다.
  - 체크포인트: 10에폭마다 생성자·판별자·두 옵티마이저의 상태, 에폭 번호, 고정 노이즈를 `checkpoints/cgan_epoch_N.pth`에 저장합니다.
  - 시각화: 1, 10, 20, 30, 40, 50에폭에 고정 노이즈로 클래스당 3장을 생성하고 `samples/epoch_NNN.png`로 저장합니다.
  - 마지막에 생성자 가중치만 `checkpoints/generator_final.pth`로 저장합니다.
- **포인트**
  - 에폭 사이 변화를 비교하려고 매번 같은 고정 노이즈를 씁니다.
  - 50에폭으로 먼저 학습하고, 결과가 계속 좋아지면 체크포인트에서 이어 학습할 수 있습니다.

```python
epochs = 50                                             # 총 50에폭
os.makedirs("checkpoints", exist_ok=True)               # 체크포인트 저장 폴더

start_epoch = 0                                         # 처음부터 시작

for epoch in range(start_epoch, epochs):
    if device.type == "mps":                            # 시작 시간 기록 (GPU 연산 동기화 후)
        torch.mps.synchronize()
    elif device.type == "cuda":
        torch.cuda.synchronize()
    start_time = time.time()

    for i, (real_imgs, labels) in enumerate(train_loader):
        current_batch_size = real_imgs.shape[0]
        real_imgs, labels = real_imgs.to(device), labels.to(device)

        real_smooth = torch.full((current_batch_size, 1), 0.9, device=device)   # 진짜 정답 0.9 (라벨 스무딩)
        real_ones = torch.ones(current_batch_size, 1, device=device)
        fake_zeros = torch.zeros(current_batch_size, 1, device=device)

        # 1. 판별자(Discriminator) 학습
        optimizer_D.zero_grad()
        real_loss = adversarial_loss(discriminator(real_imgs, labels), real_smooth)

        z = torch.randn(current_batch_size, latent_dim, device=device)
        gen_imgs = generator(z, labels)
        fake_loss = adversarial_loss(discriminator(gen_imgs.detach(), labels), fake_zeros)

        d_loss = real_loss + fake_loss
        d_loss.backward()
        optimizer_D.step()

        # 2. 생성자(Generator) 학습
        optimizer_G.zero_grad()
        g_loss = adversarial_loss(discriminator(gen_imgs, labels), real_ones)
        g_loss.backward()
        optimizer_G.step()

    if device.type == "mps":                            # 종료 시간 기록
        torch.mps.synchronize()
    elif device.type == "cuda":
        torch.cuda.synchronize()
    epoch_time = time.time() - start_time

    print(f"Epoch [{epoch+1}/{epochs}] | 소요 시간: {epoch_time:.2f}초 | D Loss: {d_loss.item():.4f} | G Loss: {g_loss.item():.4f}")

    # 10 에포크마다 중간 체크포인트(.pth) 저장
    if (epoch + 1) % 10 == 0:
        torch.save({
            "epoch": epoch + 1,                                         # 에폭 번호
            "generator_state_dict": generator.state_dict(),             # 생성자 가중치
            "discriminator_state_dict": discriminator.state_dict(),     # 판별자 가중치
            "optimizer_G_state_dict": optimizer_G.state_dict(),         # 옵티마이저 상태
            "optimizer_D_state_dict": optimizer_D.state_dict(),
            "fixed_z": fixed_z,                                         # 이어 돌려도 같은 노이즈로 비교하기 위해 저장
        }, f"checkpoints/cgan_epoch_{epoch+1}.pth")
        print(f"--> 체크포인트 저장 완료: checkpoints/cgan_epoch_{epoch+1}.pth")

    # 1 에포크와 10 에포크마다 시각화
    if (epoch + 1) % 10 == 0 or epoch == 0:
        generator.eval()                                # BatchNorm을 평가 모드로

        real_samples = {}                               # 클래스별 진짜 이미지 한 장씩 수집
        for images, labs in train_loader:
            for idx, lab in enumerate(labs):
                cl = lab.item()
                if cl not in real_samples:
                    real_samples[cl] = images[idx].cpu().detach()
            if len(real_samples) == num_classes:        # 20개 클래스를 모두 모으면 중단
                break
        real_imgs_sorted = [real_samples[i] for i in range(num_classes)]   # 클래스 번호 순으로 정렬

        with torch.no_grad():                           # 기울기 계산 없이 생성
            fake = generator(fixed_z, fixed_labels).cpu()      # (60, 3, 128, 128), 고정 노이즈로 생성
        generator.train()                               # 다시 학습 모드로

        fig, ax = plt.subplots(4, num_classes, figsize=(num_classes, 4.6))
        for j in range(num_classes):
            img = np.clip(real_imgs_sorted[j].numpy() * 0.5 + 0.5, 0, 1)   # [-1, 1] → [0, 1]
            ax[0, j].imshow(np.transpose(img, (1, 2, 0)))                  # 맨 윗줄: 진짜 이미지
            ax[0, j].axis("off")
            ax[0, j].set_title(idx_to_class[j], fontsize=6)
            for k in range(3):
                img = np.clip(fake[j * 3 + k].numpy() * 0.5 + 0.5, 0, 1)   # j번 클래스의 k번째 가짜 이미지
                ax[k + 1, j].imshow(np.transpose(img, (1, 2, 0)))
                ax[k + 1, j].axis("off")

        plt.tight_layout()
        plt.savefig(f"samples/epoch_{epoch+1:03d}.png", dpi=80, bbox_inches="tight")   # 블로그용 그림 저장
        plt.show()

torch.save(generator.state_dict(), "checkpoints/generator_final.pth")   # 이후 평가(FID 등)용 생성자만 저장
```

```
Epoch [1/50] | 소요 시간: 35.37초 | D Loss: 0.9985 | G Loss: 1.1582
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_1:50.png)

```
Epoch [2/50] | 소요 시간: 35.98초 | D Loss: 0.9547 | G Loss: 1.3000
Epoch [3/50] | 소요 시간: 34.87초 | D Loss: 1.1478 | G Loss: 1.0742
Epoch [4/50] | 소요 시간: 35.63초 | D Loss: 1.0656 | G Loss: 1.0717
Epoch [5/50] | 소요 시간: 36.41초 | D Loss: 1.1031 | G Loss: 1.1463
Epoch [6/50] | 소요 시간: 36.54초 | D Loss: 1.1859 | G Loss: 1.8738
Epoch [7/50] | 소요 시간: 34.68초 | D Loss: 1.3032 | G Loss: 1.0648
Epoch [8/50] | 소요 시간: 35.67초 | D Loss: 1.3145 | G Loss: 0.9390
Epoch [9/50] | 소요 시간: 36.34초 | D Loss: 1.0918 | G Loss: 0.8363
Epoch [10/50] | 소요 시간: 35.87초 | D Loss: 1.0961 | G Loss: 1.8808
--> 체크포인트 저장 완료: checkpoints/cgan_epoch_10.pth
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_10:50.png)

```
Epoch [11/50] | 소요 시간: 35.44초 | D Loss: 1.1402 | G Loss: 1.5340
Epoch [12/50] | 소요 시간: 36.54초 | D Loss: 1.1759 | G Loss: 1.0284
Epoch [13/50] | 소요 시간: 33.93초 | D Loss: 1.0443 | G Loss: 3.0656
Epoch [14/50] | 소요 시간: 32.99초 | D Loss: 1.0994 | G Loss: 1.3628
Epoch [15/50] | 소요 시간: 33.19초 | D Loss: 1.0731 | G Loss: 1.1714
Epoch [16/50] | 소요 시간: 33.00초 | D Loss: 1.2781 | G Loss: 1.2972
Epoch [17/50] | 소요 시간: 33.25초 | D Loss: 1.1971 | G Loss: 1.0448
Epoch [18/50] | 소요 시간: 33.11초 | D Loss: 0.9238 | G Loss: 1.4710
Epoch [19/50] | 소요 시간: 33.04초 | D Loss: 1.0452 | G Loss: 1.4360
Epoch [20/50] | 소요 시간: 33.12초 | D Loss: 1.0627 | G Loss: 1.4787
--> 체크포인트 저장 완료: checkpoints/cgan_epoch_20.pth
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_20:50.png)

```
Epoch [21/50] | 소요 시간: 33.00초 | D Loss: 1.0483 | G Loss: 1.4290
Epoch [22/50] | 소요 시간: 32.80초 | D Loss: 0.9272 | G Loss: 1.0503
Epoch [23/50] | 소요 시간: 32.71초 | D Loss: 1.0851 | G Loss: 1.2996
Epoch [24/50] | 소요 시간: 32.90초 | D Loss: 0.9951 | G Loss: 1.3804
Epoch [25/50] | 소요 시간: 32.77초 | D Loss: 0.8423 | G Loss: 1.4402
Epoch [26/50] | 소요 시간: 32.76초 | D Loss: 1.3280 | G Loss: 2.7950
Epoch [27/50] | 소요 시간: 32.70초 | D Loss: 0.8780 | G Loss: 1.7972
Epoch [28/50] | 소요 시간: 32.72초 | D Loss: 1.2502 | G Loss: 1.1828
Epoch [29/50] | 소요 시간: 32.85초 | D Loss: 0.9652 | G Loss: 1.5046
Epoch [30/50] | 소요 시간: 32.74초 | D Loss: 0.8606 | G Loss: 2.1064
--> 체크포인트 저장 완료: checkpoints/cgan_epoch_30.pth
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_30:50.png)

```
Epoch [31/50] | 소요 시간: 35.24초 | D Loss: 0.9057 | G Loss: 1.5460
Epoch [32/50] | 소요 시간: 34.88초 | D Loss: 0.8039 | G Loss: 2.2060
Epoch [33/50] | 소요 시간: 35.92초 | D Loss: 0.7200 | G Loss: 2.1921
Epoch [34/50] | 소요 시간: 35.34초 | D Loss: 0.7075 | G Loss: 2.2658
Epoch [35/50] | 소요 시간: 36.01초 | D Loss: 0.8103 | G Loss: 2.1475
Epoch [36/50] | 소요 시간: 33.76초 | D Loss: 0.6827 | G Loss: 1.7962
Epoch [37/50] | 소요 시간: 34.91초 | D Loss: 0.7315 | G Loss: 1.9755
Epoch [38/50] | 소요 시간: 35.08초 | D Loss: 0.8277 | G Loss: 2.8699
Epoch [39/50] | 소요 시간: 35.08초 | D Loss: 0.7637 | G Loss: 1.9412
Epoch [40/50] | 소요 시간: 35.20초 | D Loss: 1.1536 | G Loss: 0.6967
--> 체크포인트 저장 완료: checkpoints/cgan_epoch_40.pth
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_40:50.png)

```
Epoch [41/50] | 소요 시간: 35.12초 | D Loss: 1.1950 | G Loss: 0.5834
Epoch [42/50] | 소요 시간: 34.78초 | D Loss: 0.8363 | G Loss: 2.1989
Epoch [43/50] | 소요 시간: 34.57초 | D Loss: 0.8758 | G Loss: 1.8046
Epoch [44/50] | 소요 시간: 34.56초 | D Loss: 0.7550 | G Loss: 3.0043
Epoch [45/50] | 소요 시간: 34.82초 | D Loss: 1.0655 | G Loss: 1.8305
Epoch [46/50] | 소요 시간: 34.77초 | D Loss: 0.6983 | G Loss: 2.5751
Epoch [47/50] | 소요 시간: 34.50초 | D Loss: 0.8815 | G Loss: 3.4042
Epoch [48/50] | 소요 시간: 34.63초 | D Loss: 0.8286 | G Loss: 2.4108
Epoch [49/50] | 소요 시간: 34.75초 | D Loss: 0.6718 | G Loss: 2.8868
Epoch [50/50] | 소요 시간: 34.74초 | D Loss: 1.0917 | G Loss: 1.1543
--> 체크포인트 저장 완료: checkpoints/cgan_epoch_50.pth
```

![10 에폭별 이미지)](/assets/mission/2026-12-03-cgan-headgear-10_1:50.png)

- 에폭당 소요 시간은 32.70~36.54초, 50에폭 전체는 약 1,722초(약 28분 42초)였습니다.
- 손실은 마지막 배치 값입니다. 10에폭 단위로 평균을 내면 아래와 같고, 뒤로 갈수록 D 손실은 낮아지고 G 손실은 높아집니다.

| 에폭 | D 손실 평균 | G 손실 평균 |
|:---:|:---:|:---:|
| 1~10 | 1.13 | 1.24 |
| 11~20 | 1.10 | 1.49 |
| 21~30 | 1.02 | 1.60 |
| 31~40 | 0.81 | 1.96 |
| 41~50 | 0.89 | 2.19 |

## 2. 에폭별 생성 결과
- 각 그림의 맨 윗줄은 진짜 이미지, 아래 3줄은 같은 클래스에 노이즈 3개를 넣어 생성한 이미지입니다.

| 에폭 | 생성 이미지 |
|:---:|:---|
| 1 | 클래스와 상관없이 주황·검정·흰색 얼룩이 비슷하게 나옴 |
| 10 | 흰 배경 위에 색 덩어리가 생기고, 페즈(FEZ)·주케토(ZUCCHETTO)는 빨강, 안전모(HARD HAT)는 노랑·주황처럼 클래스의 대표 색이 나타남 |
| 20 | 덩어리 윤곽이 뚜렷해지지만 여러 클래스에 파란 얼룩이 섞임 |
| 30 | 윤곽선이 생기고 일부 클래스에서 모자에 가까운 형태가 나타남 |
| 40 | 빨강·자홍·노랑 계열 색이 다양해지고, 페즈·주케토는 둥근 모자 모양이 보임 |
| **50** | 페즈·주케토 같은 단순한 모양은 알아볼 수 있으나, 챙이 있는 모자와 헬멧은 형태가 뭉개짐 |

- 같은 클래스에 노이즈 3개를 넣어도 10에폭 이후에는 세 이미지가 거의 같아서, 노이즈에 따른 다양성이 거의 없습니다.

## 3. 결론 및 소감

생성 모델에서 50에폭은 너무나 부족한 수치였다.  
분류 모델과 달리 생성 모델은 1에폭당 걸리는 시간이 훨씬 오래 걸려서, 적은 데이터량에도 불구하고 50에폭 이상을 학습시키기에는 상당한 시간이 소요되어 더 진행하지 못하였다. 그러다 보니 약간의 실루엣만 나오는 데 그쳤다.  


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
