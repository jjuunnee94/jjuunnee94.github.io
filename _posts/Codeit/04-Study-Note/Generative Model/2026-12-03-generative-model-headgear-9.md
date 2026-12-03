---
title: "CGAN Headgear 09. 모델 재생성"
date: 2026-12-03 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 모델과 옵티마이저 재생성
- **핵심 역할:** 1에폭 테스트로 학습된 가중치를 지우고, 초기 상태에서 본 학습을 시작합니다.
- **구성:** 07편과 같은 코드입니다. 생성자·판별자·옵티마이저·고정 노이즈를 새로 만듭니다.
- **포인트:** 이 셀을 다시 실행하지 않으면 1에폭이 이미 학습된 모델로 50에폭을 돌려 총 51에폭이 됩니다. 고정 노이즈도 새로 만들어지지만, 본 학습 안에서는 같은 값이 유지되므로 비교에는 영향이 없습니다.

```python
def weights_init_normal(m):
    classname = m.__class__.__name__                    # 층의 클래스 이름
    if classname.find("Conv") != -1:
        nn.init.normal_(m.weight.data, 0.0, 0.02)       # 합성곱 가중치: 평균 0, 표준편차 0.02
    elif classname.find("BatchNorm2d") != -1:
        nn.init.normal_(m.weight.data, 1.0, 0.02)       # BatchNorm 가중치: 평균 1.0, 표준편차 0.02
        nn.init.constant_(m.bias.data, 0.0)             # 편향 0

generator = Generator().to(device)                      # 1에폭 학습된 모델을 버리고 새 모델 생성
discriminator = Discriminator().to(device)
generator.apply(weights_init_normal)                    # 가중치 다시 초기화
discriminator.apply(weights_init_normal)

adversarial_loss = nn.BCEWithLogitsLoss()               # 손실 함수
optimizer_G = torch.optim.Adam(generator.parameters(), lr=0.0001, betas=(0.5, 0.999))       # 옵티마이저도 새로 생성
optimizer_D = torch.optim.Adam(discriminator.parameters(), lr=0.0004, betas=(0.5, 0.999))

fixed_z = torch.randn(3 * num_classes, latent_dim, device=device)             # 고정 노이즈 새로 생성 (클래스당 3장)
fixed_labels = torch.arange(num_classes, device=device).repeat_interleave(3)  # 0,0,0,1,1,1,...,19,19,19
os.makedirs("samples", exist_ok=True)                   # 생성 이미지 저장 폴더
```


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
