---
title: "NLP - 07. FastText와 GloVe"
date: 2027-01-09 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, fasttext, glove, word-embedding, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. FastText

- Word2Vec의 한계: 임베딩표에서 단어의 줄을 꺼내 쓰므로, **표에 없는 단어**는 벡터가 없음
- **FastText**: 단어를 글자 조각으로 나누고 **조각마다 벡터**를 두는 방법

📍[예시] 3글자씩 한 칸씩 옮기며 자르기

| 단어 | 조각 |
|:---:|:---:|
| **play** | `<pl` `pla` `lay` `ay>` |
| **plays** | `<pl` `pla` `lay` `ays` `ys>` |
| **player** | `<pl` `pla` `lay` `aye` `yer` `er>` |

- `<`와 `>`는 단어의 시작과 끝 표시: 맨 앞의 `<pl`과 apple 중간의 pl을 구별함

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **단어 벡터** | 글자 조각 벡터의 합 (gensim은 평균) | $v_w=\sum_g z_g$ |

- plays를 본 적이 없어도 play에서 배운 `<pl`, `pla`, `lay`를 써서 벡터를 만듦 → 같은 조각이 많아 play와 비슷함
- 배운 적 없는 조각은 거의 임의의 숫자로 남아 있음

| 순서 | Word2Vec | FastText |
|:---:|:---:|:---:|
| **줄 꺼내기** | 가운데 단어의 줄 1개 | 가운데 단어의 조각 줄 여러 개를 합침 |
| **점수와 비교** | 후보마다 내적 → 정답과 비교 | 같음 |
| **고치기** | 단어의 줄 | 조각들의 줄 |

| 들어온 단어 | Word2Vec | FastText |
|:---:|:---:|:---:|
| **plays** (처음 보는 단어) | 오류 | 벡터가 나옴 |
| **playy** (오타) | 오류 | 벡터가 나옴 |

- ⚠️[주의] 글자 모양으로 짐작하므로 car와 care처럼 모양만 비슷하고 뜻이 다른 단어도 가까워질 수 있음 (`<ca`, `car`가 겹침)

## 2. GloVe

- **GloVe**: 전체 글에서 두 단어가 **함께 나온 정도를 먼저 모두 세고**, 그 값에 맞게 벡터를 고치는 방법

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **함께 나온 정도** | 만날 때마다 1 ÷ 거리를 더함 | $X_{ij}=\sum\frac{1}{d}$ |
| **목표** | 두 단어 벡터의 내적 + 편향 ≈ log(함께 나온 정도) | $w_i\cdot\tilde w_j+b_i+\tilde b_j\approx\log X_{ij}$ |

- 1 ÷ 거리를 더하는 이유: 바로 옆의 단어가 멀리 있는 단어보다 관계가 깊음
- log를 씌우는 이유: 흔한 짝과 드문 짝의 차이를 줄임 (10,000 → 9.2, 10 → 2.3)
- 편향($b$): 자주 나오는 단어의 영향을 맞추는 값

📍[예시] 앞뒤 2단어까지 볼 때 커피와 마시다가 함께 나온 정도

| 문장 | 거리 | 더하는 값 |
|:---:|:---:|:---:|
| 아침 커피 한잔 마시다 | 2칸 | $1\div2=0.5$ |
| 카페 커피 마시다 | 1칸 | $1\div1=1$ |
| **합계** | | **1.5** |

- 횟수만 세면 2, 거리를 반영하면 1.5
- 모두 바로 옆에서 만났다면 두 값이 같고, 모두 2칸 떨어져 만났다면 거리를 반영한 값이 절반이 됨

## 3. GloVe가 벡터를 고치는 방향

- Word2Vec은 정답이 **단어**라서 정답의 점수를 계속 올림
- GloVe는 정답이 **숫자**라서 모자라면 올리고 넘치면 내림

📍[예시] 커피와 카페가 함께 나온 정도 1,000 → 내적의 목표 $\log1000=6.9$ (편향은 생략)

| 커피 | 카페 | 지금 내적 | 고치는 방향 |
|:---:|:---:|:---:|:---:|
| [3, 3] | [1, 0] | 3 (목표보다 작음) | 가깝게: [1.3, 0.3] → **4.8** |
| [3, 3] | [2, 1] | 9 (목표보다 큼) | 멀게: [1.7, 0.7] → **7.2** |

- 커피 줄의 0.1배인 [0.3, 0.3]을 카페 줄에 더하거나 뺀 예시
- 내적이 목표보다 크다는 것은 실제로 함께 나온 정도보다 **너무 가깝다**는 뜻

## 4. 세 방법 비교

| 방법 | 배우는 재료 | 정답 | 처음 보는 단어 |
|:---:|:---:|:---:|:---:|
| **Word2Vec** | 지나가며 보는 이웃 | 이웃 단어 | 불가능 |
| **FastText** | 이웃 + 글자 조각 | 이웃 단어 | **가능** |
| **GloVe** | 전체 글에서 센 값 | log(함께 나온 정도) | 불가능 |

- GloVe는 위키백과처럼 큰 글로 **미리 학습된 벡터**를 내려받아 쓰는 경우가 많음
- 내려받은 벡터의 칸 수는 모델에 넣을 표의 칸 수와 같아야 함 (100칸 표에 50칸 벡터는 넣을 수 없음)

## 5. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
from collections import Counter                                 # 개수를 세는 도구
from gensim.models import Word2Vec, FastText                    # 단어 벡터 학습 도구

sentences = [["kids", "play", "soccer"], ["kids", "enjoy", "soccer"],
             ["people", "drive", "cars"], ["people", "park", "cars"]] * 100  # 글이 적어 100번 반복

w2v = Word2Vec(sentences=sentences, vector_size=10, window=1,   # 숫자 10개, 앞뒤 1단어
               min_count=1, sg=1, epochs=300, seed=42, workers=1)  # Skip-gram으로 300바퀴
ft = FastText(sentences=sentences, vector_size=10, window=1,    # 같은 설정
              min_count=1, sg=1, epochs=300, seed=42, workers=1,
              min_n=3, max_n=6)                                 # 3~6글자 조각으로 나눔

print("plays" in w2v.wv)                                        # Word2Vec 표에 plays가 있는지
print(ft.wv["plays"].shape)                                     # FastText는 조각으로 벡터를 만듦
print(round(float(ft.wv.similarity("plays", "play")), 2))       # 조각이 겹치는 단어와의 유사도
print(round(float(ft.wv.similarity("plays", "drive")), 2))      # 조각이 겹치지 않는 단어와의 유사도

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
False
(10,)
1.0
0.12
1.5
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
