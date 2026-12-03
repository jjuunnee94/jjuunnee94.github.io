---
title: "CGAN Headgear 08. 1에폭 학습 테스트"
date: 2026-12-03 16:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 1에폭 학습 테스트와 소요 시간 확인
- **핵심 역할:** 본 학습 전에 1에폭만 돌려 학습 루프가 정상 동작하는지, 한 에폭에 몇 초 걸리는지 확인합니다.
- **학습 루프 (배치마다 판별자 → 생성자 순서)**
  1. 진짜 이미지의 정답은 `0.9`(라벨 스무딩), 가짜 이미지의 정답은 `0`으로 둡니다.
  2. **판별자 학습:** 진짜 손실 + 가짜 손실을 더해 판별자를 업데이트합니다. 가짜 이미지에는 `detach()`를 써서 이 단계에서 생성자가 학습되지 않게 합니다.
  3. **생성자 학습:** 가짜 이미지가 진짜(`1`)로 판별되도록 하는 손실로 생성자를 업데이트합니다.
  4. 생성 이미지는 배치의 실제 레이블로 만듭니다(`generator(z, labels)`).
- **시간 측정:** `mps`와 `cuda`는 연산이 비동기로 진행되므로, 시작과 끝에 `synchronize()`를 호출한 뒤 시간을 재야 정확합니다.

```python
import time                                             # 소요 시간 측정

epochs = 1   # 소요 시간 측정용 1 에포크 테스트

for epoch in range(epochs):
    if device.type == "mps":                            # GPU 연산이 모두 끝날 때까지 기다린 뒤 시작 시간 기록
        torch.mps.synchronize()
    elif device.type == "cuda":
        torch.cuda.synchronize()
    start_time = time.time()

    for i, (real_imgs, labels) in enumerate(train_loader):          # 배치(64장)마다 반복, 마지막 배치는 20장
        current_batch_size = real_imgs.shape[0]
        real_imgs, labels = real_imgs.to(device), labels.to(device) # 이미지와 레이블을 장치로

        real_smooth = torch.full((current_batch_size, 1), 0.9, device=device)   # 진짜 정답 0.9 (라벨 스무딩)
        real_ones = torch.ones(current_batch_size, 1, device=device)            # 생성자가 노리는 정답 1
        fake_zeros = torch.zeros(current_batch_size, 1, device=device)          # 가짜 정답 0

        # 1. 판별자(Discriminator) 학습
        optimizer_D.zero_grad()                                                  # 이전 기울기 초기화
        real_loss = adversarial_loss(discriminator(real_imgs, labels), real_smooth)   # 진짜 이미지 손실

        z = torch.randn(current_batch_size, latent_dim, device=device)          # 잠재 노이즈(z)
        gen_imgs = generator(z, labels)                                          # 배치의 실제 레이블로 가짜 이미지 생성
        fake_loss = adversarial_loss(discriminator(gen_imgs.detach(), labels), fake_zeros)   # detach: 생성자는 이 단계에서 학습 X

        d_loss = real_loss + fake_loss                                           # 판별자 손실 = 진짜 손실 + 가짜 손실
        d_loss.backward()                                                        # 기울기 계산
        optimizer_D.step()                                                       # 판별자 가중치 갱신

        # 2. 생성자(Generator) 학습
        optimizer_G.zero_grad()
        g_loss = adversarial_loss(discriminator(gen_imgs, labels), real_ones)   # 가짜를 진짜(1)로 판별하게 만드는 손실
        g_loss.backward()
        optimizer_G.step()                                                       # 생성자 가중치 갱신

    if device.type == "mps":                            # 연산이 끝날 때까지 기다린 뒤 종료 시간 기록
        torch.mps.synchronize()
    elif device.type == "cuda":
        torch.cuda.synchronize()
    epoch_time = time.time() - start_time               # 1에폭 소요 시간

    print(f"Epoch [{epoch+1}/{epochs}] | 소요 시간: {epoch_time:.2f}초 | D Loss: {d_loss.item():.4f} | G Loss: {g_loss.item():.4f}")
```

```
Epoch [1/1] | 소요 시간: 35.97초 | D Loss: 1.1212 | G Loss: 1.0629
```

- 1에폭에 약 **35.97초**가 걸렸습니다. 출력된 D 손실 1.1212 / G 손실 1.0629는 에폭 평균이 아니라 마지막 배치의 값입니다.
- 계산: 35.97초 × 50에폭 ≈ 1,798초(약 30분). 100에폭은 1시간이 넘어 50에폭으로 먼저 학습하기로 했습니다.


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
