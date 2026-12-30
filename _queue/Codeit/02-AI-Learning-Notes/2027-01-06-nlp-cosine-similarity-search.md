---
title: "NLP - 04. 코사인 유사도와 리뷰 검색"
date: 2027-01-06 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, cosine-similarity, tf-idf, text-search, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 거리 대신 방향을 보는 이유

📍[예시] 칸이 [커피, 빵]인 글 벡터

| 글 | 벡터 | 내용 |
|:---:|:---:|:---:|
| **A** | [2, 1] | 커피 2번, 빵 1번 |
| **B** | [6, 3] | A와 같은 이야기를 3배 길게 씀 |
| **C** | [0, 3] | 빵만 3번 |

| 비교 | 거리 |
|:---:|:---:|
| A와 B | $\sqrt{4^2+2^2}=4.472$ |
| A와 C | $\sqrt{2^2+2^2}=2.828$ |

- 거리로 재면 같은 이야기인 B보다 C가 더 가깝게 나옴: B는 길게 쓴 글이라 숫자가 클 뿐임
- 글에서는 길이보다 **무슨 단어를 어떤 비율로 썼는지**가 중요 → 벡터의 **방향**을 비교

## 2. 코사인 유사도

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **내적** | 같은 칸끼리 곱해서 더함 | $a\cdot b=\sum_j a_jb_j$ |
| **벡터 길이** | 칸마다 제곱해 더한 뒤 제곱근 | $\lVert a\rVert=\sqrt{\sum_j a_j^2}$ |
| **코사인 유사도** | 내적 ÷ (a의 길이 × b의 길이) | $\dfrac{a\cdot b}{\lVert a\rVert\,\lVert b\rVert}$ |

- 곱하는 이유: 한쪽이라도 0이면 0이 되어 **두 글에 모두 있는 단어만** 점수가 쌓임
- 길이로 나누는 이유: 내적만 쓰면 횟수가 큰 긴 글의 점수가 커짐
- 횟수나 TF-IDF처럼 음수가 없는 벡터에서는 0~1 사이 값

| 값 | 뜻 |
|:---:|:---:|
| **1** | 방향이 같음 (단어를 쓴 비율이 같음) |
| **0** | 겹치는 단어가 없음 |

📍[예시] A, B, C의 코사인 유사도

| 단계 | A와 B | A와 C |
|:---:|:---:|:---:|
| 내적 | $2\times6+1\times3=15$ | $2\times0+1\times3=3$ |
| 길이의 곱 | $\sqrt5\times\sqrt{45}=15$ | $\sqrt5\times3=6.708$ |
| 나누기 | $15\div15=$ **1** | $3\div6.708=$ **0.447** |

- 유사도가 1이어도 똑같은 글은 아님: 길이나 단어 순서가 다를 수 있음

## 3. 리뷰 검색기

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

## 4. 통계 기반 방법의 한계

| 검색어 | 1등 리뷰 | 점수 | 문제 |
|:---:|:---:|:---:|:---:|
| 신속한 배달 | 없음 | 0 | 같은 뜻인데 찾지 못함 |
| 포장이 엉성해요 | 포장이 꼼꼼하고 배송도 빨라요 | 0.632 | 반대 뜻인데 1등으로 찾음 |

- 공통 원인: 뜻이 아니라 **같은 단어가 겹치는지**만 봄
- 필요한 것: 뜻이 비슷한 단어끼리 벡터도 가까운 표현 → 임베딩

## 5. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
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

def cosine(a, b):                                               # 두 벡터의 코사인 유사도
    dot = sum(x * y for x, y in zip(a, b))                      # 같은 칸끼리 곱해 더하기 (내적)
    size_a = math.sqrt(sum(x * x for x in a))                   # a의 길이
    size_b = math.sqrt(sum(y * y for y in b))                   # b의 길이
    if size_a == 0 or size_b == 0:                              # 아는 단어가 없으면
        return 0.0                                              # 0으로 나눌 수 없어 0을 돌려줌
    return dot / (size_a * size_b)                              # 내적 ÷ 길이의 곱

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
