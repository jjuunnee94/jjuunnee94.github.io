---
title: "NLP - 19. 양방향 GRU와 Linear, 드롭아웃"
date: 2027-02-10 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, bidirectional-gru, linear-layer, dropout, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 모델이 글을 읽는 순서

| 순서 | 층 | 하는 일 |
|:---:|:---:|:---:|
| **1** | 임베딩 층 | 단어 번호마다 벡터를 꺼냄 (룩업) |
| **2** | 양방향 GRU | 차례로 읽으며 요약함 |
| **3** | Linear 층 | 요약을 보고 주제마다 점수를 냄 |

- GRU는 `지금까지의 요약 + 새 단어`로 요약을 계속 고쳐 씀 → 마지막 **은닉 상태($h$)**가 글 전체의 요약
- 차례로 읽으므로 "개가 사람을 물었다"와 "사람이 개를 물었다"를 다르게 읽음

## 2. 양방향 GRU

- 한 방향으로만 읽으면 **먼저 읽은 내용이 흐려짐** → 앞에서 한 번, 뒤에서 한 번 읽어 보완

| 읽는 방향 | 나중에 읽는 쪽 | 또렷하게 남는 것 |
|:---:|:---:|:---:|
| **앞 → 뒤** | 글의 끝 | 끝부분의 단어 |
| **뒤 → 앞** | 글의 처음 | 첫 부분의 단어 |

- 두 은닉 상태를 더하지 않고 **이어 붙임**: 두 내용이 섞이지 않고 그대로 남음 → 칸 수가 2배

| 0을 채우는 위치 | 앞 → 뒤 | 뒤 → 앞 |
|:---:|:---:|:---:|
| **뒤쪽** (팀, 우승, 0, 0) | 빈칸을 나중에 읽어 흐림 | **또렷함** |
| **앞쪽** (0, 0, 팀, 우승) | **또렷함** | 흐림 |

- 0도 한 칸씩 읽으므로 요약이 조금씩 바뀜, 양방향이면 어느 쪽에 채워도 한 방향은 또렷함

## 3. Linear 층과 드롭아웃

- **Linear 층**: 주제마다 가진 가중치와 요약을 내적하고 편향을 더해 점수를 냄

📍[예시] 요약 [1, 2, 4, 3]으로 점수 내기

| 주제 | 가중치, 편향 | 점수 |
|:---:|:---:|:---:|
| 스포츠 | [1, 1, 0, 1], 0.5 | $1+2+0+3+0.5=$ **6.5** |
| 경제 | [0, 1, 1, −1], 0 | $0+2+4-3=$ **3** |

- **드롭아웃**: 학습할 때 요약의 칸을 무작위로 0으로 만들어 몇 칸만 외우지 않게 함

📍[예시] 확률 0.5: [1, 2, 4, 3] → 2번째와 4번째가 지워짐 → 남은 칸을 2배로 → **[2, 0, 8, 0]**

- 2배로 키우는 이유: 칸이 사라져 작아진 전체 크기를 비슷하게 맞춤

## 4. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import torch                                                    # 파이토치
import torch.nn as nn                                           # 모델의 층

torch.manual_seed(4)                                            # 랜덤의 시작 번호 고정

summary = torch.tensor([1.0, 2.0, 4.0, 3.0])                    # 두 방향을 이은 작은 요약
dropout = nn.Dropout(0.5)                                       # 칸마다 절반의 확률로 가림
dropout.train()                                                 # 학습 모드: 드롭아웃 켜기
print(dropout(summary))                                         # 일부는 0, 남은 칸은 2배
dropout.eval()                                                  # 예측 모드: 드롭아웃 끄기
print(dropout(summary))                                         # 그대로
```

```
tensor([2., 0., 8., 0.])
tensor([1., 2., 4., 3.])
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
