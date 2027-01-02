---
title: "NLP - 12. FastText"
date: 2027-02-03 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, fasttext, subword, gensim, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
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

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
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
```

```
False
(10,)
1.0
0.12
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
