---
title: "NLP - 03. BoW, TF-IDF, N-gram"
date: 2027-01-05 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, bag-of-words, tf-idf, n-gram, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. BoW (Bag of Words)

- 글을 단어가 담긴 가방으로 보고 **어떤 단어가 몇 번 나왔는지만** 세는 방법, 순서는 버림
- **어휘(vocab)**: 모든 글의 단어를 중복 없이 모아 순서를 고정한 목록
- 순서를 고정하는 이유: 모든 글의 같은 칸이 같은 단어를 뜻해야 글끼리 비교할 수 있음

📍[예시] 글 세 편

| 글 | 내용 |
|:---:|:---:|
| **글 1** | 오늘 커피 커피 맛있다 |
| **글 2** | 오늘 빵 맛있다 |
| **글 3** | 오늘 날씨 춥다 |

| 어휘 | 날씨 | 맛있다 | 빵 | 오늘 | 춥다 | 커피 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **글 1의 BoW** | 0 | 1 | 0 | 1 | 0 | **2** |

- "오늘"과 "맛있다"가 똑같이 1이라, 모든 글에 나오는 흔한 단어를 가려내지 못함

## 2. TF-IDF

- 이 글에는 자주 나오고 다른 글에는 드문 단어에 높은 점수를 주는 방법

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **단어 빈도(TF)** | 이 글에 단어가 나온 횟수 | $tf(t,d)$ |
| **문서 빈도(df)** | 단어가 나온 글의 수 | $df(t)$ |
| **역문서 빈도(IDF)** | log(전체 글 수 ÷ 문서 빈도) | $\log\dfrac{N}{df(t)}$ |
| **TF-IDF** | 단어 빈도 × 역문서 빈도 | $tf(t,d)\times\log\dfrac{N}{df(t)}$ |

- TF의 단위는 "번", df의 단위는 "편"
- df를 셀 때 **한 글 안의 중복을 없애는 이유**: 글 1에 커피가 두 번 나와도 커피가 나온 글은 한 편

| 읽은 글 | 오늘 | 커피 | 맛있다 |
|:---:|:---:|:---:|:---:|
| 글 1을 읽고 | 1 | 1 | 1 |
| 글 2를 읽고 | 2 | 1 | 2 |
| 글 3을 읽고 | **3** | **1** | **2** |

- 나누는 이유: 드문 단어일수록 값이 커짐
- log를 씌우는 이유: 모든 글에 나온 단어는 $\log 1=0$이 되고, 값이 지나치게 커지는 것을 막음
- 곱하는 이유: 이 글에 자주 나오면서 드물기도 해야 점수가 높아짐

📍[예시] 글 1의 TF-IDF

| 단어 | TF | IDF | 점수 |
|:---:|:---:|:---:|:---:|
| 오늘 | 1 | $\log(3/3)=0$ | **0** |
| 맛있다 | 1 | $\log(3/2)=0.405$ | **0.405** |
| 커피 | 2 | $\log(3/1)=1.099$ | **2.197** |

- 점수가 0인 경우는 두 가지: 이 글에 없는 단어(TF가 0), 모든 글에 나온 단어(IDF가 0)

## 3. N-gram

- BoW와 TF-IDF는 순서를 몰라 아래 두 문장을 같은 벡터로 봄
- **N-gram**: 이어진 N개를 한 덩어리로 세어 순서를 일부 살리는 방법 (1개 유니그램, 2개 바이그램, 3개 트라이그램)

📍[예시] 바이그램

| 순서 | 형 이 동생 을 업었다 | 동생 이 형 을 업었다 |
|:---:|:---:|:---:|
| 1 | **형 이** | **동생 이** |
| 2 | 이 동생 | 이 형 |
| 3 | 동생 을 | 형 을 |
| 4 | 을 업었다 | 을 업었다 |

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **묶음 개수** | 토큰 수 − 묶음 크기 + 1 | $L-n+1$ |

- 토큰 5개를 2개씩 묶으면 $5-2+1=4$개, 마지막 단어에서 시작하면 짝이 없어 묶을 수 없음
- 1을 더하지 않으면 마지막 묶음 "을 업었다"가 빠짐
- "안 좋다"는 유니그램으로 세면 "안"이 "좋다"를 부정하는지 알 수 없고, 바이그램 "안 좋다"로 세면 드러남
- N을 키우면 조합의 종류가 빠르게 늘고 글끼리 겹치는 묶음이 거의 없어져 보통 2나 3까지만 사용

## 4. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import math                                                    # log 계산 도구
from collections import Counter                                # 개수를 세는 도구

corpus = ["오늘 커피 커피 맛있다", "오늘 빵 맛있다", "오늘 날씨 춥다"]   # 글 세 편
vocab = sorted({w for doc in corpus for w in doc.split()})     # 단어를 중복 없이 모아 순서 고정
N = len(corpus)                                                # 전체 글 수

df = Counter()                                                 # 단어마다 나온 글의 수를 적을 곳
for doc in corpus:                                             # 글을 한 편씩 꺼내기
    df.update(set(doc.split()))                                # 한 글 안의 중복을 없애고 1씩 더하기

def bow_vector(text):                                          # 글을 BoW 벡터로 바꾸는 함수
    count = Counter(text.split())                              # 단어마다 나온 횟수 세기
    return [count[w] for w in vocab]                           # 어휘 순서대로 횟수 늘어놓기

def tfidf_vector(text):                                        # 글을 TF-IDF 벡터로 바꾸는 함수
    tf = Counter(text.split())                                 # 횟수를 세야 하므로 중복을 남김
    return [round(tf[w] * math.log(N / df[w]), 3) for w in vocab]  # 횟수 × IDF, 소수 셋째 자리까지

def ngrams(tokens, n):                                         # 이어진 n개씩 묶는 함수
    return [" ".join(tokens[i:i + n]) for i in range(len(tokens) - n + 1)]  # 시작 자리를 한 칸씩 밀기

print(vocab)                                                   # 어휘
print(bow_vector(corpus[0]))                                   # 글 1의 BoW
print(tfidf_vector(corpus[0]))                                 # 글 1의 TF-IDF
print(ngrams("형 이 동생 을 업었다".split(), 2))                   # 바이그램
```

```
['날씨', '맛있다', '빵', '오늘', '춥다', '커피']
[0, 1, 0, 1, 0, 2]
[0.0, 0.405, 0.0, 0.0, 0.0, 2.197]
['형 이', '이 동생', '동생 을', '을 업었다']
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
