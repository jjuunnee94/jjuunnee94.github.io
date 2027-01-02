---
title: "NLP - 11. 네거티브 샘플링과 Word2Vec 학습"
date: 2027-01-13 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, word2vec, negative-sampling, gensim, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 네거티브 샘플링

- 문제점: 단어가 3만 개면 문제 하나마다 후보 3만 개의 점수를 내고 고쳐야 함
- **네거티브 샘플링**: 정답 1개는 가깝게, 무작위로 뽑은 **가짜 몇 개만** 멀게 고치는 방법

| 구분 | 모든 후보와 비교 | 네거티브 샘플링 (가짜 5개) |
|:---:|:---:|:---:|
| **가깝게** | 정답 1개 | 정답 1개 |
| **멀게** | 나머지 29,999개 | 무작위 5개 |
| **고치는 후보 벡터** | 30,000개 | **6개** |

- 가짜는 문제마다 새로 뽑으므로 반복하면 상관없는 단어들이 골고루 멀어짐
- 뽑히지 않은 단어는 이번 문제에서 그대로 둠
- 가짜가 없으면 가깝게 당기기만 해서 모든 단어가 한곳에 뭉침

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
from gensim.models import Word2Vec                              # Word2Vec 학습 도구

sentences = [["아침", "커피", "한잔"], ["아침", "우유", "한잔"],        # 커피와 우유는 이웃이 같음
             ["카페", "커피", "마시다"], ["카페", "우유", "마시다"],
             ["도로", "버스", "정류장"], ["도로", "택시", "정류장"]] * 100  # 글이 적어 100번 반복

w2v = Word2Vec(
    sentences=sentences,                                        # 단어로 잘라 둔 글, 문제와 정답이 여기서 나옴
    vector_size=10,                                             # 단어 하나를 숫자 10개로 나타냄
    window=1,                                                   # 앞뒤로 1단어까지 봄
    min_count=1,                                                # 1번만 나온 단어도 표에 넣음
    sg=1,                                                       # 1이면 Skip-gram, 0이면 CBOW
    negative=5,                                                 # 가짜 단어를 5개 뽑음 (적지 않아도 5)
    epochs=100,                                                 # 전체 글을 100바퀴 반복
    seed=42,                                                    # 랜덤의 시작 번호 고정
    workers=1,                                                  # 일꾼 1개로 계산 (여러 개면 빠르지만 결과가 조금씩 달라짐)
)

print(w2v.wv["커피"].shape)                                       # 임베딩표(wv)에서 커피 줄의 모양
print(round(float(w2v.wv.similarity("커피", "우유")), 2))           # 이웃이 같은 두 단어의 코사인 유사도
print(round(float(w2v.wv.similarity("커피", "버스")), 2))           # 이웃이 다른 두 단어의 코사인 유사도
print(w2v.wv.most_similar("커피", topn=1)[0][0])                  # 커피와 가장 비슷한 단어
```

```
(10,)
0.98
0.27
우유
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
