---
title: "NLP - 18. Dataset과 DataLoader"
date: 2027-02-09 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, dataset, dataloader, batch, pytorch, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Dataset과 DataLoader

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

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# train_tokens, train_labels, word2idx, MAX_LEN은 15편과 17편의 코드를 이어서 사용
import torch                                                    # 파이토치
from torch.utils.data import Dataset, DataLoader                # 데이터를 꺼내고 묶는 도구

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
