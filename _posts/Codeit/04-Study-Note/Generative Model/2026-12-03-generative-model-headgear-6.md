---
title: "CGAN Headgear 06. Discriminator 설계"
date: 2026-12-03 14:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Discriminator(판별자) 설계
- **핵심 역할:** 이미지와 클래스 레이블을 받아 "이 레이블에 맞는 진짜 이미지인가"를 점수(로짓)로 냅니다.
- **판별 방식**
  1. 합성곱 5번(`stride=2`)으로 이미지를 128 → 4로 줄이며 특징(h)을 뽑습니다.
  2. 특징 맵을 공간 방향으로 합쳐(`torch.sum`) 1024차원 벡터(h)로 만듭니다.
  3. `Linear`가 이 벡터에서 "진짜처럼 보이는 정도"를 계산합니다.
  4. 레이블 임베딩(e)과 특징(h)을 곱해 합한 값으로 "레이블과 맞는 정도"를 계산합니다.
  5. 3번과 4번을 더한 값이 최종 점수입니다.
- **최종 점수:** 로짓 = 선형층 출력 + (레이블 임베딩(e) · 합산 특징(h)) / $\text{logit}=w^\top h+b+e_y^\top h$
- **모양 변화** (배치 크기(B), `Conv2d` 커널 4·stride 2·패딩 1: 크기 $(n+2-4)/2+1$)

| 단계 | 출력 모양 |
|:---:|:---:|
| 입력 이미지 | (B, 3, 128, 128) |
| `Conv2d`(3→64) | (B, 64, 64, 64) |
| `Conv2d`(64→128) | (B, 128, 32, 32) |
| `Conv2d`(128→256) | (B, 256, 16, 16) |
| `Conv2d`(256→512) | (B, 512, 8, 8) |
| `Conv2d`(512→1024) | (B, 1024, 4, 4) |
| 공간 합산 | (B, 1024) |
| 선형층 + 레이블 투영 | **(B, 1)** |

- **포인트**
  - 스펙트럴 정규화(`spectral_norm`)는 각 층 가중치를 최대 특이값으로 나눠 층의 변화 폭을 제한합니다. 판별자가 너무 강해지는 것을 막아 학습을 안정시킵니다.
  - 출력에 `Sigmoid`가 없습니다. 손실 함수 `BCEWithLogitsLoss`가 시그모이드를 함께 처리합니다.
  - 본편(FashionMNIST)은 레이블을 이미지 채널로 이어 붙였고, 이번에는 레이블 임베딩을 특징과 곱하는 투영 방식을 씁니다.

```python
class Discriminator(nn.Module):
    def __init__(self):
        super().__init__()
        self.label_emb = nn.utils.spectral_norm(nn.Embedding(num_classes, 1024))   # 클래스 번호 → 1024차원 벡터(e), 특징(h)과 같은 차원

        self.model = nn.Sequential(
            nn.utils.spectral_norm(nn.Conv2d(3, 64, kernel_size=4, stride=2, padding=1)),      # 128 → 64
            nn.LeakyReLU(0.2, inplace=True),                    # 음수 쪽 기울기 0.2를 남기는 활성화 함수
            nn.utils.spectral_norm(nn.Conv2d(64, 128, kernel_size=4, stride=2, padding=1)),    # 64 → 32
            nn.LeakyReLU(0.2, inplace=True),
            nn.utils.spectral_norm(nn.Conv2d(128, 256, kernel_size=4, stride=2, padding=1)),   # 32 → 16
            nn.LeakyReLU(0.2, inplace=True),
            nn.utils.spectral_norm(nn.Conv2d(256, 512, kernel_size=4, stride=2, padding=1)),   # 16 → 8
            nn.LeakyReLU(0.2, inplace=True),
            nn.utils.spectral_norm(nn.Conv2d(512, 1024, kernel_size=4, stride=2, padding=1)),  # 8 → 4
            nn.LeakyReLU(0.2, inplace=True)
        )

        self.adv_layer = nn.utils.spectral_norm(nn.Linear(1024, 1))   # 합산 특징 1024 → 점수 1

    def forward(self, img, labels):
        h = self.model(img)                                     # (B, 1024, 4, 4)
        h = torch.sum(h, dim=[2, 3])                            # 공간(높이·너비) 방향 합산 → (B, 1024)
        out = self.adv_layer(h)                                 # "진짜처럼 보이는 정도" → (B, 1)
        label_emb = self.label_emb(labels)                      # 레이블 임베딩(e) → (B, 1024)
        validity = out + torch.sum(h * label_emb, dim=1, keepdim=True)   # + "레이블과 맞는 정도"(e·h) → (B, 1)
        return validity                                         # 로짓 (Sigmoid 없음)
```


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
