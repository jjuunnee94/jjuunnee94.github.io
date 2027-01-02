---
title: "Generative Model - 12. 잠재 공간 보간"
date: 2026-12-29 10:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, gan, dcgan, latent-space, interpolation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 잠재 공간 보간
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

## 2. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/gan_cgan_practice.ipynb)

```python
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
