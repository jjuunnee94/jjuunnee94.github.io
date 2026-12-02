---
title: "CGAN 02. Generator 구현"
date: 2026-12-02 13:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, mission9, cgan, fashionmnist, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. Generator 클래스
- 입력: 노이즈(z, 100차원)와 클래스 레이블(정수 0~9)
- 레이블을 `nn.Embedding`으로 벡터로 바꿔 노이즈와 이어 붙임
- `Linear`로 7×7 특징 맵을 만든 뒤 `Upsample` + `Conv2d`로 7 → 14 → 28 크기로 키움

```python
class Generator(nn.Module):
    def __init__(self, latent_dim=100, num_classes=10, embed_dim=10, image_size=28):
        super().__init__()

        self.init_size = image_size // 4                        # 28 // 4 = 7, 첫 특징 맵 크기

        self.label_emb = nn.Embedding(num_classes, embed_dim)   # 레이블 정수 → 10차원 벡터

        self.l1 = nn.Sequential(
            nn.Linear(latent_dim + embed_dim, 128 * self.init_size ** 2)   # 110 → 128*7*7
        )

        self.conv_blocks = nn.Sequential(
            nn.BatchNorm2d(128),
            nn.Upsample(scale_factor=2),                                   # 7 → 14
            nn.Conv2d(128, 128, kernel_size=3, stride=1, padding=1),
            nn.BatchNorm2d(128, momentum=0.8),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Upsample(scale_factor=2),                                   # 14 → 28
            nn.Conv2d(128, 64, kernel_size=3, stride=1, padding=1),
            nn.BatchNorm2d(64, momentum=0.8),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Conv2d(64, 1, kernel_size=3, stride=1, padding=1),          # 1채널 이미지
            nn.Tanh()                                                      # 출력 범위 -1~1
        )

    def forward(self, noise, labels):
        gen_input = torch.cat((self.label_emb(labels), noise), dim=1)      # (B, 110)
        out = self.l1(gen_input)                                           # (B, 6272)
        out = out.view(out.size(0), 128, self.init_size, self.init_size)   # (B, 128, 7, 7)
        img = self.conv_blocks(out)                                        # (B, 1, 28, 28)
        return img
```

- 레이블 임베딩 10차원 + 노이즈 100차원 = 110차원 입력, `Linear` 출력은 128 × 7 × 7 = 6,272
- 활성화 함수는 중간층 `LeakyReLU(0.2)`, 마지막 `Tanh`(−1~1)로 01편의 정규화 범위와 같음
- ⚠️ baseline의 `nn.BatchNorm2d(64, 0.8)`은 두 번째 인자(`eps`)에 0.8을 준 것이고, 여기서는 `momentum=0.8`로 씀. 기본 momentum은 0.1

## 2. 입출력 모양 확인
- 학습 전 모델에 노이즈와 임의 레이블을 넣어 출력 모양과 범위 확인

```python
latent_dim = 100
num_classes = 10
embed_dim = 10

gen = Generator(latent_dim=latent_dim, num_classes=num_classes, embed_dim=embed_dim).to(device)

dummy_noise = torch.randn(128, latent_dim, device=device)                  # 표준정규분포 노이즈
dummy_labels = torch.randint(0, num_classes, (128,), device=device)        # 0~9 임의 레이블
fake_images = gen(dummy_noise, dummy_labels)

print(f"Generated images shape: {fake_images.shape}")
print(f"Generated pixel range: [{fake_images.min():.1f}, {fake_images.max():.1f}]")
```

```
Generated images shape: torch.Size([128, 1, 28, 28])
Generated pixel range: [-0.9, 0.9]
```

- 출력 모양이 (128, 1, 28, 28)로 실제 이미지 배치와 같음
- 학습 전이지만 값은 `Tanh` 범위(−1~1) 안에 있음


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
