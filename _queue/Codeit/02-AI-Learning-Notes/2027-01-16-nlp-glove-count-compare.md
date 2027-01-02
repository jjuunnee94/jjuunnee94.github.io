---
title: "NLP - 14. GloVe의 횟수 세기와 세 방법 비교"
date: 2027-01-16 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, glove, word2vec, fasttext, co-occurrence, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 세 방법 비교

| 방법 | 배우는 재료 | 정답 | 처음 보는 단어 |
|:---:|:---:|:---:|:---:|
| **Word2Vec** | 지나가며 보는 이웃 | 이웃 단어 | 불가능 |
| **FastText** | 이웃 + 글자 조각 | 이웃 단어 | **가능** |
| **GloVe** | 전체 글에서 센 값 | log(함께 나온 정도) | 불가능 |

- GloVe는 위키백과처럼 큰 글로 **미리 학습된 벡터**를 내려받아 쓰는 경우가 많음
- 내려받은 벡터의 칸 수는 모델에 넣을 표의 칸 수와 같아야 함 (100칸 표에 50칸 벡터는 넣을 수 없음)

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
from collections import Counter                                 # 개수를 세는 도구

def count_pairs(tokens, window=2):                              # 함께 나온 정도를 세는 함수
    counts = Counter()                                          # 짝마다 값을 적을 빈 장부
    for i, a in enumerate(tokens):                              # 단어 a를 자리 번호 i와 함께 꺼냄
        for d in range(1, window + 1):                          # 거리 1부터 window까지
            if i + d < len(tokens):                             # 문장 끝을 넘지 않을 때만
                b = tokens[i + d]                               # d칸 뒤의 단어
                counts[a, b] += 1 / d                           # 가까울수록 많이 더함
                counts[b, a] += 1 / d                           # 뒤쪽만 보므로 반대 짝도 함께 적음
    return counts

total = Counter()                                               # 전체 글의 장부
for tokens in [["아침", "커피", "한잔", "마시다"], ["카페", "커피", "마시다"]]:  # 문장 두 개
    total.update(count_pairs(tokens))                           # 문장마다 센 값을 더함
print(total["커피", "마시다"])                                     # 0.5 + 1
```

```
1.5
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
