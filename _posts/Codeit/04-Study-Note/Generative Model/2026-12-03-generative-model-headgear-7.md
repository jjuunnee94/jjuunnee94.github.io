---
title: "CGAN Headgear 07. 가중치 초기화, 손실 함수, 옵티마이저"
date: 2026-12-03 15:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission9, cgan, headgear, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 가중치 초기화, 손실 함수, 옵티마이저, 고정 노이즈
- **핵심 역할:** 모델을 만들고 가중치를 초기화한 뒤, 학습에 쓸 손실 함수·옵티마이저와 결과 비교용 고정 노이즈를 준비합니다.
- **왜 쓰는가**
  - GAN은 초기 가중치가 크거나 불안정하면 학습 초반에 한쪽이 무너지기 쉽습니다. 작은 정규분포로 초기화하는 것이 DCGAN 이후의 관행입니다.
  - 판별자 학습률을 생성자보다 크게 둬서(4배) 판별자가 뒤처지지 않게 합니다.
  - 학습 중 같은 노이즈로 이미지를 생성해야 에폭 사이의 변화가 학습 효과로 비교됩니다.
- **참고:** 판별자의 스펙트럴 정규화 층은 순전파마다 원본 가중치(`weight_orig`)를 최대 특이값으로 나눈 값을 가중치(`weight`)로 씁니다. 이 초기화는 `apply` 시점에 `weight_orig`와 같은 메모리를 공유하는 `weight.data`에 적용되므로, 생성자와 판별자 모두에 반영됩니다.

```python
def weights_init_normal(m):
    classname = m.__class__.__name__                    # 층의 클래스 이름 (예: Conv2d, BatchNorm2d)
    if classname.find("Conv") != -1:                    # 이름에 Conv가 들어간 층
        nn.init.normal_(m.weight.data, 0.0, 0.02)       # 가중치를 평균 0, 표준편차 0.02의 정규분포로
    elif classname.find("BatchNorm2d") != -1:           # BatchNorm2d 층
        nn.init.normal_(m.weight.data, 1.0, 0.02)       # 가중치를 평균 1.0, 표준편차 0.02로
        nn.init.constant_(m.bias.data, 0.0)             # 편향은 0

generator = Generator().to(device)                      # 생성자를 만들어 장치(device)에 올림
discriminator = Discriminator().to(device)              # 판별자도 같은 장치로
generator.apply(weights_init_normal)                    # apply: 모든 하위 층에 초기화 함수 적용
discriminator.apply(weights_init_normal)

adversarial_loss = nn.BCEWithLogitsLoss()               # 시그모이드 + 이진 교차 엔트로피 (판별자 출력이 로짓이라 사용)
optimizer_G = torch.optim.Adam(generator.parameters(), lr=0.0001, betas=(0.5, 0.999))       # 생성자 학습률 0.0001
optimizer_D = torch.optim.Adam(discriminator.parameters(), lr=0.0004, betas=(0.5, 0.999))   # 판별자 학습률 0.0004

fixed_z = torch.randn(3 * num_classes, latent_dim, device=device)             # 고정 노이즈: 클래스당 3장, 총 60개
fixed_labels = torch.arange(num_classes, device=device).repeat_interleave(3)  # 0,0,0,1,1,1,...,19,19,19
os.makedirs("samples", exist_ok=True)                   # 생성 이미지를 저장할 폴더
```


&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션 심화과정을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
