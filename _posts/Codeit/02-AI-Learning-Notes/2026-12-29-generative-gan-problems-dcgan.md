---
title: "Generative Model - 06. GAN 학습 문제와 DCGAN"
date: 2026-12-29 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, gan, dcgan, mode-collapse, interpolation, latent-space, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. GAN 학습의 문제
- 세 가지 문제가 자주 생김

| 문제 | 뜻 | 대응 |
|:---:|:---:|:---:|
| 학습 불안정 | 한쪽이 너무 강해지면 학습이 망가짐 | 배치 정규화, 학습률 조절 |
| 모드 붕괴 | 생성자가 판별자를 속이기 쉬운 그림 몇 종류만 반복 생성 | 다양한 잡음 사용 등 |
| 손실 확인 어려움 | 손실값만으로 좋아졌는지 알 수 없음 | 눈으로 보고 판단(주관적) |

- 모드 붕괴 예시: CIFAR-10에서 개 이미지만 계속 생성. 이때 손실은 정상처럼 보임
- 그래서 손실과 별개로 FID 같은 평가 지표가 필요 (08편)

## 2. DCGAN
- 합성곱(CNN)으로 GAN 학습을 안정화한 구조. 아래 규칙을 따름

| 규칙 | 내용 |
|:---:|:---:|
| 풀링 대신 스트라이드 합성곱 | 줄일 때(판별자)와 키울 때(생성자) 모두 사용 |
| 배치 정규화 | 층 입력을 정규화. 생성자 출력층과 판별자 입력층에는 제외 |
| 완전 연결층 제거 | 파라미터 수를 줄이고 공간 정보 보존 |
| 활성화 함수 | 생성자는 ReLU, 출력층은 tanh(픽셀 −1~1) / 판별자는 LeakyReLU |

- 생성자 모양 변화: 잡음 $100\times1\times1$ → $4\to8\to16\to32\to64$ → 이미지 $3\times64\times64$ (한 층마다 가로세로 2배)
- tanh를 쓰는 이유: 출력을 −1~1로 제한해 정규화한 데이터의 픽셀 범위와 맞추기 위해
- 판별자는 입력층을 평평하게 펴서 시그모이드 출력 하나로 진짜/가짜 판단

## 3. 잠재 공간 보간
- 잡음이 비슷하면 얼굴도 비슷함 → 두 잡음 사이를 일정 간격으로 이으면 얼굴이 천천히 변함 (모델이 의미 있는 표현을 배웠다는 증거)

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 선형 보간 | (1−비율)×시작 잡음 + 비율×끝 잡음 | $z=(1-t)\,z_a+t\,z_b$ |

- 📍[예시] $z_a=[1.0,-2.0]$, $z_b=[3.0,2.0]$ 5단계

| 보간 비율 $t$ | 첫째 칸 계산 | 둘째 칸 계산 | 결과 |
|:---:|:---:|:---:|:---:|
| 0 | $1\cdot1+0\cdot3$ | $1\cdot(-2)+0\cdot2$ | **[1.0, −2.0]** |
| 0.25 | $0.75\cdot1+0.25\cdot3$ | $0.75\cdot(-2)+0.25\cdot2$ | **[1.5, −1.0]** |
| 0.5 | $0.5\cdot1+0.5\cdot3$ | $0.5\cdot(-2)+0.5\cdot2$ | **[2.0, 0.0]** |
| 0.75 | $0.25\cdot1+0.75\cdot3$ | $0.25\cdot(-2)+0.75\cdot2$ | **[2.5, 1.0]** |
| 1 | $0\cdot1+1\cdot3$ | $0\cdot(-2)+1\cdot2$ | **[3.0, 2.0]** |

- 처음 항에는 $1-t$, 끝 항에는 $t$를 곱한 뒤 **두 항을 모두 더함**
- $t=0$은 $z_a$, $t=1$은 $z_b$

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/gan_cgan_practice.ipynb)

```python
class FaceGenerator(nn.Module):                                        # DCGAN 생성자
    def __init__(self, nz=LATENT_DIM, ngf=64, nc=3):                   # 잡음 100, 기준 채널 64, 출력 채널 3(컬러)
        super().__init__()
        self.model = nn.Sequential(
            nn.ConvTranspose2d(nz, ngf * 8, 4, 1, 0, bias=False),      # 크기 1 → 4
            nn.BatchNorm2d(ngf * 8), nn.ReLU(True),                    # 배치 정규화 + ReLU
            nn.ConvTranspose2d(ngf * 8, ngf * 4, 4, 2, 1, bias=False), # 4 → 8
            nn.BatchNorm2d(ngf * 4), nn.ReLU(True),
            nn.ConvTranspose2d(ngf * 4, ngf * 2, 4, 2, 1, bias=False), # 8 → 16
            nn.BatchNorm2d(ngf * 2), nn.ReLU(True),
            nn.ConvTranspose2d(ngf * 2, ngf, 4, 2, 1, bias=False),     # 16 → 32
            nn.BatchNorm2d(ngf), nn.ReLU(True),
            nn.ConvTranspose2d(ngf, nc, 4, 2, 1, bias=False),          # 32 → 64
            nn.Tanh(),                                                 # 출력 범위 -1~1
        )

    def forward(self, z):
        return self.model(z)                                           # 잡음 → 이미지

ts = torch.linspace(0, 1, 8).view(-1, 1, 1, 1)                         # 보간 비율 8개를 (8,1,1,1) 모양으로
z_line = z_a * (1 - ts) + z_b * ts                                     # 두 잡음 사이를 8단계로 잇기
print(tuple(z_line.shape))                                             # 잡음 모양 확인
with torch.no_grad():                                                  # 기울기 계산 끄기
    imgs = G_face(z_line.to(device)).cpu()                             # 생성한 뒤 CPU 텐서로
```

```
(8, 100, 1, 1)
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
