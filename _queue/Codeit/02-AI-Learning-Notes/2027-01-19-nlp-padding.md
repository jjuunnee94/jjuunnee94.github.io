---
title: "NLP - 17. 글 길이 맞추기"
date: 2027-01-19 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, padding, truncation, percentile, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 글 길이 맞추기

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

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# train_tokens는 15편의 코드를 이어서 사용
import numpy as np                                              # 표 계산 도구

lengths = [len(t) for t in train_tokens]                        # 글마다 단어 수 세기
MAX_LEN = int(np.percentile(lengths, 95))                       # 짧은 순으로 세웠을 때 95% 지점의 길이
print(lengths, MAX_LEN)

def pad(ids, max_len):                                          # 칸 수를 맞추는 함수
    return ids[:max_len] + [0] * (max_len - len(ids))           # 길면 자르고 짧으면 0 채우기

print(pad([7, 2, 9], 5))                                        # 짧은 글
print(pad([4, 1, 8, 3, 5, 2], 5))                               # 긴 글
```

```
[2, 2, 3, 5] 4
[7, 2, 9, 0, 0]
[4, 1, 8, 3, 5]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
