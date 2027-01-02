---
title: "NLP - 09. 양방향 GRU로 뉴스 분류하기"
date: 2027-01-11 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-classification, bidirectional-gru, dropout, training-loop, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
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

## 3. 모델의 부품과 모양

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

- **Linear 층**: 주제마다 가진 가중치와 요약을 내적하고 편향을 더해 점수를 냄

📍[예시] 요약 [1, 2, 4, 3]으로 점수 내기

| 주제 | 가중치, 편향 | 점수 |
|:---:|:---:|:---:|
| 스포츠 | [1, 1, 0, 1], 0.5 | $1+2+0+3+0.5=$ **6.5** |
| 경제 | [0, 1, 1, −1], 0 | $0+2+4-3=$ **3** |

- **드롭아웃**: 학습할 때 요약의 칸을 무작위로 0으로 만들어 몇 칸만 외우지 않게 함

📍[예시] 확률 0.5: [1, 2, 4, 3] → 2번째와 4번째가 지워짐 → 남은 칸을 2배로 → **[2, 0, 8, 0]**

- 2배로 키우는 이유: 칸이 사라져 작아진 전체 크기를 비슷하게 맞춤

## 4. 학습

| 순서 | 코드 | 하는 일 |
|:---:|:---:|:---:|
| **순전파** | `model(x)` | 글만 넣어 주제별 점수를 냄 |
| **손실** | `loss_fn(점수, y)` | 정답 주제와 비교해 틀린 정도를 잼 |
| **지우기** | `optimizer.zero_grad()` | 지난 배치의 기울기를 지움 |
| **역전파** | `loss.backward()` | 손실에서 거슬러 올라가며 기울기를 계산함 |
| **고치기** | `optimizer.step()` | 가중치를 실제로 고침 |

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **손실** | −log(정답 주제의 확률) | $L=-\log\hat y_o$ |
| **가중치 고치기** | 지금 가중치 − 학습률 × 기울기 | $w_{new}=w-\eta g$ |

📍[예시] 점수 [0.3, 4.1, 0.8, 0.5]의 손실 (세계, 스포츠, 경제, 과학기술 순서)

| 정답 | 정답의 확률 | 손실 |
|:---:|:---:|:---:|
| 스포츠 | 0.920 | **0.083** |
| 경제 | 0.034 | **3.383** |

📍[예시] 가중치 하나가 바뀌는 과정 (학습률 0.1)

| 순서 | 가중치 | 기울기 |
|:---:|:---:|:---:|
| 시작 (지난 배치의 기울기가 남음) | 0.5 | 3 |
| `zero_grad()` | 0.5 | 0 |
| `backward()` | 0.5 | −1 |
| `step()` | $0.5-0.1\times(-1)=$ **0.6** | −1 |

- 빼는 이유: 기울기는 손실이 **커지는** 방향이라 반대로 가야 함
- 학습률을 곱하는 이유: 한 번에 너무 크게 움직이지 않게 함
- 지우지 않으면 새 기울기가 지난 기울기에 더해져 $3+(-1)=2$가 되고, 반대 방향으로 고치게 됨
- `backward()`는 계산만 하므로 `step()`이 없으면 가중치가 그대로임

## 5. 예측과 채점

- DataLoader는 **글과 정답을 짝으로** 주므로 받을 이름도 두 개가 필요함

| 이름 | 들어 있는 것 | 예측할 때 |
|:---:|:---:|:---:|
| `x` | 글 묶음 | 모델에 넣음 |
| `_` | 정답 묶음 | 받기만 하고 쓰지 않음 |

- 모델에는 언제나 글만 넣고, 점수는 모델이 만들어 냄
- `argmax`는 가장 큰 점수가 아니라 그 점수의 **자리 번호**(= 주제 번호)를 줌

📍[예시] 정답이 세계(0)인 글의 점수 [2.5, 0.4, 3.8, 1.1] → `argmax` 2(경제) → 틀림

| 스위치 | 하는 일 |
|:---:|:---:|
| `model.train()` | 드롭아웃 켜기 (학습할 때) |
| `model.eval()` | 드롭아웃 끄기 (예측할 때), 켜 두면 같은 글도 답이 달라질 수 있음 |
| `torch.no_grad()` | 역전파용 계산 기록을 하지 않음 → 빠르고 메모리를 아낌 |

## 6. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import numpy as np                                              # 표 계산 도구
import torch                                                    # 파이토치
import torch.nn as nn                                           # 모델의 층
from torch.utils.data import TensorDataset, DataLoader          # 글과 정답을 짝짓고, 여러 편씩 묶는 도구

torch.manual_seed(42)                                           # 랜덤의 시작 번호 고정
device = "cuda" if torch.cuda.is_available() else "cpu"         # GPU가 있으면 GPU 사용

matrix = np.array([[0, 0], [0.9, 0.1], [0.8, 0.2], [0.7, 0.1],  # 0 빈칸, 1 경기, 2 팀, 3 승리
                   [0.1, 0.9], [0.2, 0.8], [0.3, 0.7]], dtype="float32")  # 4 가격, 5 주가, 6 상승
train_x = torch.tensor([[2, 1, 3, 0], [1, 3, 0, 0], [2, 3, 0, 0],   # 스포츠 글 세 편의 단어 번호
                        [4, 6, 0, 0], [5, 6, 0, 0], [5, 4, 6, 0]])  # 경제 글 세 편의 단어 번호
train_y = torch.tensor([0, 0, 0, 1, 1, 1])                      # 정답 (스포츠 0, 경제 1)
test_x = torch.tensor([[2, 1, 0, 0], [4, 5, 0, 0]])             # 시험용 글 두 편
test_y = torch.tensor([0, 1])                                   # 시험용 정답
train_loader = DataLoader(TensorDataset(train_x, train_y), batch_size=2, shuffle=True)  # 2편씩, 섞음
test_loader = DataLoader(TensorDataset(test_x, test_y), batch_size=2, shuffle=False)    # 섞지 않음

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

loss_fn = nn.CrossEntropyLoss()                                 # 손실을 재는 도구 만들어 두기

def train_one_epoch(model, loader, optimizer):                  # 한 바퀴 학습
    model.train()                                               # 드롭아웃 켜기
    total = 0                                                   # 손실을 모을 통
    for x, y in loader:                                         # 글 묶음과 정답 묶음을 꺼냄
        x, y = x.to(device), y.to(device)                       # 모델과 같은 장치로 옮김
        loss = loss_fn(model(x), y)                             # 점수를 내고 정답과 비교
        optimizer.zero_grad()                                   # 지난 기울기 지우기
        loss.backward()                                         # 역전파로 기울기 계산
        optimizer.step()                                        # 가중치 고치기
        total += loss.item()                                    # 잘 배우는지 보려고 손실 숫자만 기록
    return total / len(loader)                                  # 배치 개수로 나눈 평균 손실

def predict(model, loader):                                     # 답 모으기
    model.eval()                                                # 드롭아웃 끄기
    preds = []                                                  # 모델의 답을 모을 목록
    with torch.no_grad():                                       # 계산 기록 끄기
        for x, _ in loader:                                     # 글만 쓰고 정답은 쓰지 않음
            preds += model(x.to(device)).argmax(dim=1).tolist()  # 점수가 가장 큰 자리를 목록에 이어 붙임
    return preds

model = NewsGRU(matrix).to(device)                              # 모델 만들기
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)       # 가중치를 고치는 도구
for epoch in range(1, 41):                                      # 40바퀴 학습
    loss = train_one_epoch(model, train_loader, optimizer)      # 한 바퀴의 평균 손실
    if epoch % 10 == 0:                                         # 10바퀴마다
        print(epoch, round(loss, 3))                            # 바퀴 수와 손실 출력

preds = predict(model, test_loader)                             # 시험용 글의 답
correct = sum(p == y for p, y in zip(preds, test_y.tolist()))   # 정답과 같은 개수
print(preds, correct / len(preds))                              # 답과 정확도
```

```
10 0.532
20 0.022
30 0.001
40 0.004
[0, 1] 1.0
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
