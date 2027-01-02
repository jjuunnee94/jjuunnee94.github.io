---
title: "NLP - 16. 임베딩 행렬"
date: 2027-01-18 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, embedding-matrix, numpy, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 임베딩 행렬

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

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# word2idx는 15편의 코드를 이어서 사용
import numpy as np                                              # 표 계산 도구

wv = {"경기": [0.9, 0.1], "팀": [0.8, 0.2], "승리": [0.7, 0.1],     # 단어 벡터 (커피와 판매는 없음)
      "가격": [0.1, 0.9], "상승": [0.3, 0.6]}
DIM = 2                                                         # 벡터의 칸 수

def make_matrix(wv):                                            # 임베딩 행렬을 만드는 함수
    matrix = np.zeros((len(word2idx) + 1, DIM), dtype="float32")  # 0으로 채운 표 (단어 수 + 1줄)
    for word, idx in word2idx.items():                          # 단어와 번호를 짝으로 꺼냄
        if word in wv:                                          # 벡터가 있는 단어면
            matrix[idx] = wv[word]                              # 그 번호의 줄에 적음
    return matrix

print(make_matrix(wv))                                          # 0번 줄과 벡터가 없는 줄은 0
```

```
[[0.  0. ]
 [0.1 0.9]
 [0.9 0.1]
 [0.3 0.6]
 [0.7 0.1]
 [0.  0. ]
 [0.8 0.2]
 [0.  0. ]]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
