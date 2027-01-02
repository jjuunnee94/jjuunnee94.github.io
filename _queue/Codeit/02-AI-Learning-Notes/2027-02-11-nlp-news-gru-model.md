---
title: "NLP - 20. 뉴스 분류 모델의 부품과 모양"
date: 2027-02-11 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-classification, bidirectional-gru, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 모델의 부품과 모양

| 설정 | 뜻 |
|:---:|:---:|
| `freeze=False` | 단어 벡터도 뉴스를 배우며 함께 고침 (`True`면 벡터만 그대로, GRU와 Linear는 배움) |
| `padding_idx=0` | 0번 줄은 고치지 않고 0으로 둠 |
| `matrix.shape[1]` | 모양 (줄 수, 칸 수)에서 1번 자리 = 벡터의 칸 수 |
| `hidden_dim * 2` | 은닉 상태가 두 방향으로 두 개라서 2배 |

📍[예시] 글 3편, 38칸, 벡터 100칸, 은닉 상태 128칸, 주제 4개

| 단계 | 모양 |
|:---:|:---:|
| 단어 번호 `x` | (3, 38) |
| 임베딩 층을 지난 뒤 | (3, 38, 100) |
| 마지막 은닉 상태 `hidden` | (2, 3, 128) |
| 두 방향을 이은 요약 | (3, **256**) |
| 주제별 점수 | (3, 4) |

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import numpy as np                                              # 표 계산 도구
import torch                                                    # 파이토치
import torch.nn as nn                                           # 모델의 층

torch.manual_seed(42)                                           # 랜덤의 시작 번호 고정

matrix = np.array([[0, 0], [0.9, 0.1], [0.8, 0.2], [0.7, 0.1],  # 0 빈칸, 1 경기, 2 팀, 3 승리
                   [0.1, 0.9], [0.2, 0.8], [0.3, 0.7]], dtype="float32")  # 4 가격, 5 주가, 6 상승

class NewsGRU(nn.Module):                                       # 뉴스 분류 모델
    def __init__(self, matrix, hidden_dim=8, num_classes=2):    # 표, 은닉 상태 칸 수, 주제 수
        super().__init__()                                      # nn.Module 준비
        self.embedding = nn.Embedding.from_pretrained(          # 이미 배운 벡터로 시작
            torch.tensor(matrix), freeze=False, padding_idx=0)  # 벡터도 고치되 0번 줄은 그대로
        self.gru = nn.GRU(matrix.shape[1], hidden_dim,          # 벡터 칸 수 → 은닉 상태 칸 수
                          batch_first=True, bidirectional=True)  # (글 수, 칸 수, 벡터) 순서, 양방향
        self.fc = nn.Linear(hidden_dim * 2, num_classes)        # 두 방향을 이은 요약 → 주제별 점수
        self.dropout = nn.Dropout(0.5)                          # 학습할 때 칸의 절반 정도를 가림

    def forward(self, x):                                       # 글이 지나가는 순서
        emb = self.embedding(x)                                 # 단어 번호 → 벡터
        _, hidden = self.gru(emb)                               # 마지막 은닉 상태만 사용
        summary = torch.cat([hidden[-2], hidden[-1]], dim=1)    # 앞 → 뒤, 뒤 → 앞을 옆으로 이음
        return self.fc(self.dropout(summary))                   # 일부를 가리고 점수 내기

model = NewsGRU(matrix)                                         # 모델 만들기
x = torch.tensor([[2, 1, 3, 0], [1, 3, 0, 0], [4, 6, 0, 0]])    # 글 3편, 4칸의 단어 번호
emb = model.embedding(x)                                        # 단어 번호를 벡터로
_, hidden = model.gru(emb)                                      # 두 방향의 마지막 은닉 상태
print(emb.shape)                                                # (글 수, 칸 수, 벡터 칸 수)
print(hidden.shape)                                             # (방향 수, 글 수, 은닉 상태 칸 수)
print(model(x).shape)                                           # (글 수, 주제 수)
```

```
torch.Size([3, 4, 2])
torch.Size([2, 3, 8])
torch.Size([3, 2])
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
