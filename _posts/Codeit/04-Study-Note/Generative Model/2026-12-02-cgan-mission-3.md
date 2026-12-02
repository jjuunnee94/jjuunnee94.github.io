---
title: "CGAN 03. Discriminator 구현"
date: 2026-12-02 14:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. Discriminator 클래스
- 입력: 이미지와 레이블
- 레이블을 숫자 1개로 임베딩해 28×28로 펼친 뒤, 이미지와 채널 방향으로 이어 붙여 2채널로 만듦
- 출력: "이 레이블에 맞는 진짜 이미지일 확률"(0~1)

```python
class Discriminator(nn.Module):
    def __init__(self, num_classes=10, image_size=28):
        super().__init__()
        self.image_size = image_size
        self.label_emb = nn.Embedding(num_classes, 1)           # 레이블 → 숫자 1개
        self.conv_blocks = nn.Sequential(
            nn.Conv2d(2, 64, kernel_size=3, stride=2, padding=1),    # 28 → 14, 입력 2채널
            nn.LeakyReLU(0.2, inplace=True),
            nn.Conv2d(64, 128, kernel_size=3, stride=2, padding=1),  # 14 → 7
            nn.BatchNorm2d(128),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Flatten(),                                            # (B, 128, 7, 7) → (B, 6272)
            nn.Linear(128 * (image_size // 4) ** 2, 1),              # 6272 → 1
            nn.Sigmoid()                                             # 확률 0~1
        )

    def forward(self, img, labels):
        batch_size = img.size(0)
        # (B, 1) → (B, 1, 1, 1) → (B, 1, 28, 28): 같은 값을 모든 픽셀 위치에 펼침
        c = self.label_emb(labels).view(batch_size, 1, 1, 1).expand(batch_size, 1, self.image_size, self.image_size)
        d_in = torch.cat((img, c), dim=1)                            # (B, 2, 28, 28)
        validity = self.conv_blocks(d_in)
        return validity
```

- 합성곱은 `stride=2`, `padding=1`이라 크기가 (28 + 2 − 3) ÷ 2 → 13.5의 내림 13, 여기에 1을 더해 14, 같은 계산으로 14 → 7
- Generator는 7 → 14 → 28로 키우고, Discriminator는 28 → 14 → 7로 줄여 구조가 서로 대칭
- 레이블 표현은 Generator가 10차원 벡터, Discriminator가 숫자 1개(1채널)로 서로 다름

## 2. 출력 모양 확인
- 02편에서 만든 가짜 이미지와 레이블을 판별자에 넣어 확인

```python
disc = Discriminator(num_classes=num_classes, image_size=28).to(device)
validity = disc(fake_images, dummy_labels)

print(f"Validity shape: {validity.shape}")
print(f"Validity range: [{validity.min():.2f}, {validity.max():.2f}]")
```

```
Validity shape: torch.Size([128, 1])
Validity range: [0.30, 0.70]
```

- 배치 128장에 대해 확률 1개씩, (128, 1)로 출력
- `Sigmoid` 덕분에 값이 0~1 안에 있고, 학습 전이라 0.30~0.70 근처에 모여 있음


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
