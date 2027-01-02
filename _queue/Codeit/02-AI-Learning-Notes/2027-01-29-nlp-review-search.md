---
title: "NLP - 07. TF-IDF 리뷰 검색기"
date: 2027-01-29 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, tf-idf, text-search, tokenization, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 리뷰 검색기

- 순서: 정제 → 형태소로 자르기 → TF-IDF 벡터 → 코사인 유사도 → 점수 높은 순으로 정렬

| 번호 | 리뷰 | 자른 결과 |
|:---:|:---:|:---:|
| 1 | 배송이 정말 빨라요! | 배송, 정말, 빠르다 |
| 2 | 포장이 꼼꼼하고 배송도 빨라요 | 포장, 꼼꼼, 배송, 빠르다 |
| 3 | 색상이 사진과 달라요... | 색상, 사진, 다르다 |
| 4 | 가격이 저렴하고 색상이 예뻐요 | 가격, 저렴, 색상, 예쁘다 |

- 검색어도 **리뷰와 똑같은 방법**으로 잘라야 함: "빠른"을 그대로 두면 어휘에 있는 "빠르다"와 만나지 못해 무시됨

📍[예시] "빠른 배송" 검색

| 리뷰 | 점수 |
|:---:|:---:|
| 1번 | **0.577** |
| 2번 | 0.447 |
| 3번, 4번 | 0 |

- 1번과 2번 모두 "배송, 빠르다"가 있지만, 2번은 포장 이야기가 더 섞여 방향이 검색어에서 멀어짐

## 2. 통계 기반 방법의 한계

| 검색어 | 1등 리뷰 | 점수 | 문제 |
|:---:|:---:|:---:|:---:|
| 신속한 배달 | 없음 | 0 | 같은 뜻인데 찾지 못함 |
| 포장이 엉성해요 | 포장이 꼼꼼하고 배송도 빨라요 | 0.632 | 반대 뜻인데 1등으로 찾음 |

- 공통 원인: 뜻이 아니라 **같은 단어가 겹치는지**만 봄
- 필요한 것: 뜻이 비슷한 단어끼리 벡터도 가까운 표현 → 임베딩

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
# cosine은 06편의 코드를 이어서 사용
import re                                                       # 정규표현식 도구
import math                                                     # log, 제곱근 계산 도구
from collections import Counter                                 # 개수를 세는 도구
from kiwipiepy import Kiwi                                      # 한국어 형태소 분석기

kiwi = Kiwi()                                                   # 형태소 분석기 만들기
CONTENT = ("NN", "VV", "VA", "XR", "MAG")                       # 명사, 동사, 형용사, 어근, 부사

def tokenize_ko(text):                                          # 글을 기본형 리스트로 바꾸는 함수
    text = re.sub(r"[^가-힣 ]", " ", text)                       # 한글과 공백만 남기기
    return [t.lemma for t in kiwi.tokenize(text) if t.tag.startswith(CONTENT)]  # 뜻이 있는 품사만 기본형으로

reviews = ["배송이 정말 빨라요!", "포장이 꼼꼼하고 배송도 빨라요",
           "색상이 사진과 달라요...", "가격이 저렴하고 색상이 예뻐요"]   # 리뷰 네 편
docs = [tokenize_ko(r) for r in reviews]                        # 리뷰마다 자르기
vocab = sorted({w for d in docs for w in d})                    # 어휘 순서 고정
N = len(docs)                                                   # 전체 리뷰 수
df = Counter(w for d in docs for w in set(d))                   # 단어마다 나온 리뷰 수

def tfidf_vector(tokens):                                       # 단어 리스트를 TF-IDF 벡터로
    tf = Counter(tokens)                                        # 단어마다 횟수 세기
    return [tf[w] * math.log(N / df[w]) for w in vocab]         # 어휘 순서대로 횟수 × IDF

vectors = [tfidf_vector(d) for d in docs]                       # 리뷰 벡터를 미리 만들어 두기

def search(query, topn=2):                                      # 비슷한 리뷰를 찾는 함수
    vector = tfidf_vector(tokenize_ko(query))                   # 검색어도 같은 방법으로 벡터로
    scores = [(round(cosine(vector, v), 3), r) for v, r in zip(vectors, reviews)]  # (점수, 리뷰)로 묶기
    scores.sort(reverse=True)                                   # 점수가 높은 순으로 정렬
    return scores[:topn]                                        # 앞에서 topn개만

print(search("빠른 배송"))                                        # 같은 단어가 있는 검색어
print(search("신속한 배달", topn=1)[0][0])                        # 뜻은 같지만 단어가 다른 검색어의 최고 점수
print(search("포장이 엉성해요", topn=1))                           # 반대 뜻의 검색어
```

```
[(0.577, '배송이 정말 빨라요!'), (0.447, '포장이 꼼꼼하고 배송도 빨라요')]
0.0
[(0.632, '포장이 꼼꼼하고 배송도 빨라요')]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
