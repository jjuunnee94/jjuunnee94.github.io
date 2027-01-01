---
title: "NLP - 08. 단어 번호, 임베딩 행렬, 길이 맞추기"
date: 2027-01-10 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, embedding-matrix, padding, dataset, dataloader, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 단어 번호

- 단어 벡터로 뉴스 주제를 맞히는 모델 만들기: 사람이 붙인 주제가 정답인 **지도 학습**
- 모델은 글자를 읽지 못하므로 `단어 → 단어 번호 → 벡터` 순서로 바꿔서 넣음
- 번호는 표에서 **몇 번째 줄인지** 알려 주는 위치일 뿐이고, 뜻은 벡터에 있음

📍[예시] 글 두 편 `팀 경기`, `커피 경기`

| 단계 | 하는 일 | 결과 |
|:---:|:---:|:---:|
| **모으기** | 모든 글의 단어를 중복 없이 모음 | 팀, 경기, 커피 |
| **정렬** | 순서를 고정해 번호가 늘 같게 함 | 경기, 커피, 팀 |
| **번호** | 0부터 센 순서에 1을 더함 | 경기 1, 커피 2, 팀 3 |

- 1부터 시작하는 이유: **0번은 모르는 단어와 빈칸**의 자리
- 1을 더하지 않으면 경기가 0번이 되어 모르는 단어와 구별되지 않음
- `커피 팀 기차`(기차는 처음 보는 단어) → `2, 3, 0`

## 2. 짧은 코드에 숨은 뜻

📍[예시] 모든 글에서 단어 모으기: 글을 꺼내고, 그 글에서 단어를 꺼내므로 `for`가 두 개

```python
{w for tokens in train_tokens for w in tokens}

words = set()
for tokens in train_tokens:
    for w in tokens:
        words.add(w)
```

📍[예시] 글 하나를 단어 번호로 바꾸기

```python
[word2idx.get(w, 0) for w in tokens]

ids = []
for w in tokens:
    if w in word2idx:
        ids.append(word2idx[w])
    else:
        ids.append(0)
```

| 짧은 표현 | 숨은 뜻 |
|:---:|:---:|
| `{w for ...}` | 빈 주머니 만들기 + `add`, 같은 것은 한 번만 |
| `{w: i for ...}` | 빈 사전 만들기 + 짝 적기 (`:`가 있으면 사전) |
| `[w for ...]` | 빈 목록 만들기 + `append` |
| `.get(w, 0)` | 있으면 번호, 없으면 0 (`if`와 `else`) |
| `enumerate(vocab)` | 단어를 꺼낼 때 0부터 센 순서도 함께 꺼냄 |

## 3. 임베딩 행렬

- **임베딩 행렬**: $i$번 줄에 $i$번 단어의 벡터를 적은 표

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **모양** | (단어 수 + 1, 벡터의 칸 수) | $(V+1,\ D)$ |

- 1을 더하는 이유: 0번 줄이 하나 더 필요함 (단어 10개, 벡터 5칸이면 11줄 5칸)
- 처음에 표를 0으로 채우고, 벡터가 있는 단어만 자기 줄에 적음

📍[예시] 커피의 벡터만 없을 때

| 꺼낸 단어 | 벡터가 있나 | 하는 일 |
|:---:|:---:|:---:|
| 경기 (1번) | 있음 | 1번 줄에 [0.9, 0.1] 적기 |
| 커피 (2번) | **없음** | 건너뜀 → 처음의 [0, 0]이 남음 |
| 팀 (3번) | 있음 | 3번 줄에 [0.8, 0.2] 적기 |

- 벡터가 있는지 먼저 확인하지 않으면 없는 벡터를 꺼내려다 오류로 멈춤
- 미리 학습된 GloVe처럼 다른 글로 배운 벡터에는 우리 단어가 없을 수 있음

## 4. 글 길이 맞추기

- 여러 글을 한 표로 묶으려면 모든 글의 칸 수가 같아야 함 → 짧으면 0을 채우고(패딩), 길면 자름

| 정하는 길이 | 생기는 일 |
|:---:|:---:|
| **가장 긴 글** | 대부분의 글이 0으로 가득 차 느리고 낭비 |
| **너무 짧은 길이** | 글이 많이 잘려 내용을 잃음 |
| **95% 지점** | 대부분의 글은 온전하고 아주 긴 글만 조금 잘림 |

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **채울 0의 개수** | 맞출 칸 수 − 글의 단어 수 (음수면 0) | $\max(0,\ T-n)$ |

📍[예시] 5칸으로 맞추기

| 글의 단어 번호 | 앞에서 5개까지 | 채울 0 | 결과 |
|:---:|:---:|:---:|:---:|
| [7, 2, 9] | [7, 2, 9] | $5-3=2$개 | **[7, 2, 9, 0, 0]** |
| [4, 1, 8, 3, 5, 2] | [4, 1, 8, 3, 5] | $5-6=-1$ → 없음 | **[4, 1, 8, 3, 5]** |

## 5. Dataset과 DataLoader

| 이름 | 하는 일 | 실행되는 때 |
|:---:|:---:|:---:|
| **`__len__`** | 글이 모두 몇 편인지 알려 줌 | `len(ds)` |
| **`__getitem__`** | $i$번째 글과 정답을 줌 | `ds[i]` |
| **DataLoader** | 여러 편을 묶어 **배치**로 만듦 | `for`로 꺼낼 때 |

📍[예시] 글 10편을 4편씩 묶고, 글마다 6칸일 때

| 배치 | 글 수 | 단어 번호 표의 모양 |
|:---:|:---:|:---:|
| 1번째 | 4편 | (4, 6) |
| 2번째 | 4편 | (4, 6) |
| 3번째 | 남은 2편 | **(2, 6)** |

- 학습용은 섞음: 같은 주제가 잇달아 나와 한쪽으로 치우쳐 배우는 것을 막음
- 시험용은 섞지 않음: 예측과 정답을 차례대로 비교하기 위함

## 6. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import numpy as np                                              # 표 계산 도구
import torch                                                    # 파이토치
from torch.utils.data import Dataset, DataLoader                # 데이터를 꺼내고 묶는 도구

train_tokens = [["팀", "경기"], ["커피", "경기"],                     # 단어로 잘라 둔 글 네 편
                ["팀", "경기", "승리"], ["커피", "가격", "상승", "커피", "판매"]]
train_labels = [1, 2, 1, 2]                                     # 주제 (스포츠 1, 경제 2)
wv = {"경기": [0.9, 0.1], "팀": [0.8, 0.2], "승리": [0.7, 0.1],     # 단어 벡터 (커피와 판매는 없음)
      "가격": [0.1, 0.9], "상승": [0.3, 0.6]}
DIM = 2                                                         # 벡터의 칸 수

vocab = sorted({w for tokens in train_tokens for w in tokens})  # 단어를 중복 없이 모아 정렬
word2idx = {w: i + 1 for i, w in enumerate(vocab)}              # 1번부터 번호 붙이기
print(word2idx)

def make_matrix(wv):                                            # 임베딩 행렬을 만드는 함수
    matrix = np.zeros((len(word2idx) + 1, DIM), dtype="float32")  # 0으로 채운 표 (단어 수 + 1줄)
    for word, idx in word2idx.items():                          # 단어와 번호를 짝으로 꺼냄
        if word in wv:                                          # 벡터가 있는 단어면
            matrix[idx] = wv[word]                              # 그 번호의 줄에 적음
    return matrix

print(make_matrix(wv))                                          # 0번 줄과 벡터가 없는 줄은 0

lengths = [len(t) for t in train_tokens]                        # 글마다 단어 수 세기
MAX_LEN = int(np.percentile(lengths, 95))                       # 짧은 순으로 세웠을 때 95% 지점의 길이
print(lengths, MAX_LEN)

class NewsDataset(Dataset):                                     # 글을 한 편씩 꺼내 주는 상자
    def __init__(self, tokens, labels):                         # 처음 만들 때 실행
        self.tokens = tokens                                    # 글 보관
        self.labels = labels                                    # 주제 보관

    def __len__(self):                                          # len(ds)
        return len(self.tokens)                                 # 글의 수

    def __getitem__(self, i):                                   # ds[i]
        ids = [word2idx.get(w, 0) for w in self.tokens[i]]      # 단어 → 단어 번호 (없으면 0)
        ids = ids[:MAX_LEN] + [0] * (MAX_LEN - len(ids))        # 길면 자르고 짧으면 0 채우기
        return torch.tensor(ids), torch.tensor(self.labels[i])  # 모델이 계산할 수 있게 텐서로

loader = DataLoader(NewsDataset(train_tokens, train_labels),    # 상자에서 꺼내
                    batch_size=3, shuffle=False)                # 3편씩 묶음 (학습할 때는 shuffle=True)
for x, y in loader:                                             # 배치를 하나씩 꺼냄
    print(x.shape, y)                                           # 단어 번호 표의 모양과 주제
    print(x)                                                    # 단어 번호 표
```

```
{'가격': 1, '경기': 2, '상승': 3, '승리': 4, '커피': 5, '팀': 6, '판매': 7}
[[0.  0. ]
 [0.1 0.9]
 [0.9 0.1]
 [0.3 0.6]
 [0.7 0.1]
 [0.  0. ]
 [0.8 0.2]
 [0.  0. ]]
[2, 2, 3, 5] 4
torch.Size([3, 4]) tensor([1, 2, 1])
tensor([[6, 2, 0, 0],
        [5, 2, 0, 0],
        [6, 2, 4, 0]])
torch.Size([1, 4]) tensor([2])
tensor([[5, 1, 3, 5]])
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
