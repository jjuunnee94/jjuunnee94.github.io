---
title: "NLP - 10. 모델 학습과 역전파"
date: 2027-01-12 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-classification, cross-entropy, backpropagation, optimizer, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 한 배치를 배우는 순서

| 순서 | 코드 | 하는 일 |
|:---:|:---:|:---:|
| **순전파** | `model(x)` | 글만 넣어 주제별 점수를 냄 |
| **손실** | `loss_fn(점수, y)` | 정답 주제와 비교해 틀린 정도를 잼 |
| **지우기** | `optimizer.zero_grad()` | 지난 배치의 기울기를 지움 |
| **역전파** | `loss.backward()` | 손실에서 거슬러 올라가며 기울기를 계산함 |
| **고치기** | `optimizer.step()` | 가중치를 실제로 고침 |

- 모델에는 언제나 **글만** 넣고, 정답은 모델이 답을 낸 뒤 비교할 때만 씀
- **순전파**는 단어 번호 → 임베딩 층 → GRU → Linear 층, **역전파**는 그 반대 방향

## 2. 손실

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **손실** | −log(정답 주제의 확률) | $L=-\log\hat y_o$ |

📍[예시] 점수 [0.3, 4.1, 0.8, 0.5]의 손실 (세계, 스포츠, 경제, 과학기술 순서)

| 정답 | 정답의 확률 | 손실 |
|:---:|:---:|:---:|
| 스포츠 | 0.920 | **0.083** |
| 경제 | 0.034 | **3.383** |

- 정답 주제의 확률이 낮을수록, 즉 많이 틀릴수록 손실이 커짐
- `nn.CrossEntropyLoss()`는 점수를 확률로 바꾸고 −log를 씌우는 일을 한 번에 함

## 3. 가중치 고치기

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **새 가중치** | 지금 가중치 − 학습률 × 기울기 | $w_{new}=w-\eta g$ |

| 기울기 | 뜻 | 고치는 쪽 |
|:---:|:---:|:---:|
| **양수** | 가중치를 올리면 손실이 커짐 | 내림 |
| **음수** | 가중치를 올리면 손실이 작아짐 | 올림 |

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

## 4. 한 바퀴의 평균 손실

- `loss`에는 숫자와 **계산 기록**이 함께 들어 있음 → `backward()`는 기록이 필요하고, 더할 때는 `loss.item()`으로 **숫자만** 꺼냄
- 손실을 모으는 것은 가중치를 고치는 데 쓰지 않고, 잘 배우는지 **사람이 확인**하려는 것

📍[예시] 배치 3개의 손실이 0.9, 0.6, 0.3일 때

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 모으기 | $0.9+0.6+0.3$ | 1.8 |
| 배치 개수로 나누기 | $1.8\div3$ | **0.6** |

- 다음 바퀴의 평균이 0.4로 줄었다면 학습용 글을 더 잘 맞히는 것
- `len(loader)`는 글 수가 아니라 **배치의 개수**
- `model.train()`은 학습을 시작하는 것이 아니라 드롭아웃을 켜는 스위치

## 5. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# NewsGRU와 matrix는 09편의 코드를 이어서 사용
from torch.utils.data import TensorDataset, DataLoader          # 글과 정답을 짝짓고, 여러 편씩 묶는 도구

torch.manual_seed(42)                                           # 랜덤의 시작 번호 고정
device = "cuda" if torch.cuda.is_available() else "cpu"         # GPU가 있으면 GPU 사용

train_x = torch.tensor([[2, 1, 3, 0], [1, 3, 0, 0], [2, 3, 0, 0],   # 스포츠 글 세 편의 단어 번호
                        [4, 6, 0, 0], [5, 6, 0, 0], [5, 4, 6, 0]])  # 경제 글 세 편의 단어 번호
train_y = torch.tensor([0, 0, 0, 1, 1, 1])                      # 정답 (스포츠 0, 경제 1)
train_loader = DataLoader(TensorDataset(train_x, train_y), batch_size=2, shuffle=True)  # 2편씩, 섞음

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

model = NewsGRU(matrix).to(device)                              # 모델 만들기
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)       # 가중치를 고치는 도구
for epoch in range(1, 41):                                      # 40바퀴 학습
    loss = train_one_epoch(model, train_loader, optimizer)      # 한 바퀴의 평균 손실
    if epoch % 10 == 0:                                         # 10바퀴마다
        print(epoch, round(loss, 3))                            # 바퀴 수와 손실 출력
```

```
10 0.532
20 0.022
30 0.001
40 0.004
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
