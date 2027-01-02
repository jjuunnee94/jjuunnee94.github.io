---
title: "NLP - 23. 학습한 모델로 예측하기"
date: 2027-02-14 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-classification, prediction, argmax, no-grad, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 로더에서 글만 꺼내기

- 학습이 끝난 모델에 시험용 글을 넣어 주제를 답하게 하는 단계
- 몇 편씩 꺼낼지는 로더를 만들 때 정한 `batch_size`에 따름
- DataLoader는 **글과 정답을 짝으로** 주므로 받을 이름도 두 개가 필요함

📍[예시] 시험용 글 4편을 2편씩 묶었을 때 `for x, _ in loader`

| 차례 | `x`에 담기는 것 | `_`에 담기는 것 |
|:---:|:---:|:---:|
| 1번째 | 글 1, 글 2의 단어 번호 | 글 1, 글 2의 정답 |
| 2번째 | 글 3, 글 4의 단어 번호 | 글 3, 글 4의 정답 |

- `_`는 받기만 하고 쓰지 않는다는 표시
- 정답을 모델에 넣지 않는 이유: 답을 보고 푸는 시험이 되어 실력을 알 수 없음 → 정답은 채점할 때만 사용

## 2. 점수에서 답 고르기

- 점수는 글에 들어 있는 것이 아니라 **모델이 만들어 냄**
- `argmax`: 가장 큰 점수의 값이 아니라 그 점수가 있는 **자리 번호**(= 주제 번호)를 줌

📍[예시] 주제 순서가 세계 0, 스포츠 1, 경제 2, 과학기술 3일 때

| 단계 | 내용 | 결과 |
|:---:|:---:|:---:|
| 모델의 점수 | [2.5, 0.4, 3.8, 1.1] | 가장 큰 값 3.8 |
| `argmax` | 3.8이 있는 자리 | **2 (경제)** |
| 정답과 비교 | 정답은 0 (세계) | **틀림** |

## 3. 예측할 때 켜고 끄는 것

| 스위치 | 하는 일 |
|:---:|:---:|
| `model.train()` | 드롭아웃 켜기 (학습할 때) |
| `model.eval()` | 드롭아웃 끄기 (예측할 때) |
| `torch.no_grad()` | 역전파에 쓸 계산 기록을 하지 않음 |

- 드롭아웃을 끄는 이유: 켜 두면 가려지는 칸이 매번 달라져 같은 글에도 답이 바뀔 수 있음
- 계산 기록을 끄는 이유: 예측할 때는 가중치를 고치지 않으므로 기록이 필요 없고, 끄면 빠르고 메모리를 아낌

## 4. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# model, device, TensorDataset, DataLoader는 20편과 22편의 코드를 이어서 사용
test_x = torch.tensor([[2, 1, 0, 0], [5, 4, 0, 0],              # 글 1 스포츠, 글 2 경제
                       [3, 1, 2, 0], [4, 5, 6, 0]])             # 글 3 스포츠, 글 4 경제
test_y = torch.tensor([0, 1, 0, 1])                             # 정답 (스포츠 0, 경제 1)
test_loader = DataLoader(TensorDataset(test_x, test_y), batch_size=2, shuffle=False)  # 2편씩, 섞지 않음

def predict(model, loader):                                     # 모델의 답을 모으는 함수
    model.eval()                                                # 드롭아웃 끄기
    preds = []                                                  # 답을 모을 빈 목록
    with torch.no_grad():                                       # 계산 기록 끄기
        for x, _ in loader:                                     # 글 묶음만 쓰고 정답은 쓰지 않음
            scores = model(x.to(device))                        # 글마다 주제별 점수 내기
            preds += scores.argmax(dim=1).tolist()              # 글마다 가장 큰 점수의 자리를 목록에 이어 붙임
    return preds                                                # 모든 글의 답

preds = predict(model, test_loader)                             # loader 자리에 시험용 로더를 넣음
print(preds)                                                    # 모델의 답
print(test_y.tolist())                                          # 정답
```

```
[0, 1, 0, 1]
[0, 1, 0, 1]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
