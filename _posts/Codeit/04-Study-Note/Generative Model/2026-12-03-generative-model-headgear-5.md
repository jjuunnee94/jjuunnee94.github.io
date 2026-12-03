---
title: "CGAN Headgear 05. Generator 설계"
date: 2026-12-03 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Generator(생성자) 설계
- **핵심 역할:** 잠재 노이즈(z)와 클래스 레이블을 받아 128×128 RGB 이미지를 만듭니다.
- **생성 방식**
  1. 클래스 번호를 `nn.Embedding`으로 100차원 벡터(레이블 임베딩)로 바꿉니다.
  2. 잠재 노이즈(z, 100차원)와 레이블 임베딩을 이어 붙여 200차원 입력을 만듭니다. 같은 노이즈라도 레이블에 따라 다른 클래스 이미지가 만들어집니다.
  3. `Linear`로 펼쳐 8×8×512 특징 맵을 만듭니다.
  4. "2배 확대(`Upsample`) → 합성곱(`Conv2d`) → 정규화(`BatchNorm2d`) → `ReLU`"를 4번 반복해 8 → 128로 키웁니다.
  5. 마지막 합성곱으로 3채널을 만들고 `Tanh()`로 `[-1, 1]`에 맞춥니다.
- **모양 변화** (배치 크기(B))

| 단계 | 연산 | 출력 모양 |
|:---:|:---:|:---:|
| 입력 | 노이즈(z) + 레이블 임베딩 이어 붙이기 | (B, 200) |
| `Linear` + `ReLU` | 200 → 512×8×8 | (B, 32768) |
| `view` | 8×8 특징 맵으로 변환 | (B, 512, 8, 8) |
| 1단계 | 확대 + `Conv2d`(512→256) | (B, 256, 16, 16) |
| 2단계 | 확대 + `Conv2d`(256→128) | (B, 128, 32, 32) |
| 3단계 | 확대 + `Conv2d`(128→64) | (B, 64, 64, 64) |
| 4단계 | 확대 + `Conv2d`(64→32) | (B, 32, 128, 128) |
| 출력 | `Conv2d`(32→3) + `Tanh` | **(B, 3, 128, 128)** |

- **포인트**
  - 확대는 값을 복제하는 `nearest` 방식으로 하고, 디테일은 뒤따르는 합성곱이 채웁니다. 전치 합성곱보다 격자 무늬가 덜 생긴다고 알려져 있습니다.
  - 합성곱(커널 3, 패딩 1)은 크기를 유지하고 채널 수만 줄입니다. 크기는 `Upsample`만 키웁니다.
  - 마지막 `Tanh()`의 출력 범위(`[-1, 1]`)는 데이터 정규화 범위와 같습니다.

```python
class Generator(nn.Module):
    def __init__(self):
        super().__init__()
        embed_dim = 100                                         # 레이블 임베딩 차원(embed_dim)
        self.label_emb = nn.Embedding(num_classes, embed_dim)   # 클래스 번호(0~19) → 100차원 벡터, 학습되는 표
        self.init_size = image_size // 16                       # 128 ÷ 16 = 8, 처음 특징 맵의 한 변

        self.l1 = nn.Sequential(
            nn.Linear(latent_dim + embed_dim, 512 * self.init_size * self.init_size),   # 200 → 512×8×8 = 32768
            nn.ReLU(inplace=True)
        )

        self.conv_blocks = nn.Sequential(
            nn.BatchNorm2d(512),                                # 512채널 정규화

            # 1단계: 8 -> 16
            nn.Upsample(scale_factor=2, mode='nearest'),        # 가로·세로 2배 확대 (값 복제)
            nn.Conv2d(512, 256, kernel_size=3, stride=1, padding=1),   # 채널 512 → 256, 크기 유지
            nn.BatchNorm2d(256),
            nn.ReLU(inplace=True),

            # 2단계: 16 -> 32
            nn.Upsample(scale_factor=2, mode='nearest'),
            nn.Conv2d(256, 128, kernel_size=3, stride=1, padding=1),   # 채널 256 → 128
            nn.BatchNorm2d(128),
            nn.ReLU(inplace=True),

            # 3단계: 32 -> 64
            nn.Upsample(scale_factor=2, mode='nearest'),
            nn.Conv2d(128, 64, kernel_size=3, stride=1, padding=1),    # 채널 128 → 64
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),

            # 4단계: 64 -> 128
            nn.Upsample(scale_factor=2, mode='nearest'),
            nn.Conv2d(64, 32, kernel_size=3, stride=1, padding=1),     # 채널 64 → 32
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),

            # 최종 RGB 출력: 32채널 -> 3채널
            nn.Conv2d(32, 3, kernel_size=3, stride=1, padding=1),      # RGB 3채널
            nn.Tanh()                                                  # 출력 범위 [-1, 1]
        )

    def forward(self, z, labels):
        label_input = self.label_emb(labels)                    # (B,) → (B, 100)
        x = torch.cat([z, label_input], dim=1)                  # 노이즈(z) 100 + 레이블 100 → (B, 200)
        out = self.l1(x)                                        # (B, 32768)
        out = out.view(x.size(0), 512, self.init_size, self.init_size)   # (B, 512, 8, 8)
        img = self.conv_blocks(out)                             # (B, 3, 128, 128)
        return img
```


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
