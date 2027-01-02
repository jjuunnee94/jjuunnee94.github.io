---
title: "NLP - 15. 단어 번호와 짧은 코드"
date: 2027-02-06 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, vocabulary, word-index, list-comprehension, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 단어 번호

- 단어 벡터로 뉴스 주제를 맞히는 모델 만들기: 사람이 붙인 주제가 정답인 **지도 학습**
- 모델은 글자를 읽지 못하므로 `단어 → 단어 번호 → 벡터` 순서로 바꿔서 넣음
- 번호는 표에서 **몇 번째 줄인지** 알려 주는 위치일 뿐이고, 뜻은 벡터에 있음

📍[예시] 글 두 편 `팀 경기`, `커피 경기`

| 단계 | 하는 일 | 결과 |
|:---:|:---:|:---:|
| **모으기** | 모든 글의 단어를 중복 없이 모음 | 팀, 경기, 커피 |
| **정렬** | 순서를 고정해 번호가 늘 같게 함 | 경기, 커피, 팀 |
| **번호** | 0부터 센 순서에 1을 더함 | 경기 1, 커피 2, 팀 3 |

- 1부터 시작하는 이유: **0번은 모르는 단어와 빈칸**의 자리
- 1을 더하지 않으면 경기가 0번이 되어 모르는 단어와 구별되지 않음
- `커피 팀 기차`(기차는 처음 보는 단어) → `2, 3, 0`

## 2. 짧은 코드에 숨은 뜻

📍[예시] 모든 글에서 단어 모으기: 글을 꺼내고, 그 글에서 단어를 꺼내므로 `for`가 두 개

```python
{w for tokens in train_tokens for w in tokens}

words = set()
for tokens in train_tokens:
    for w in tokens:
        words.add(w)
```

📍[예시] 글 하나를 단어 번호로 바꾸기

```python
[word2idx.get(w, 0) for w in tokens]

ids = []
for w in tokens:
    if w in word2idx:
        ids.append(word2idx[w])
    else:
        ids.append(0)
```

| 짧은 표현 | 숨은 뜻 |
|:---:|:---:|
| `{w for ...}` | 빈 주머니 만들기 + `add`, 같은 것은 한 번만 |
| `{w: i for ...}` | 빈 사전 만들기 + 짝 적기 (`:`가 있으면 사전) |
| `[w for ...]` | 빈 목록 만들기 + `append` |
| `.get(w, 0)` | 있으면 번호, 없으면 0 (`if`와 `else`) |
| `enumerate(vocab)` | 단어를 꺼낼 때 0부터 센 순서도 함께 꺼냄 |

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
train_tokens = [["팀", "경기"], ["커피", "경기"],                     # 단어로 잘라 둔 글 네 편
                ["팀", "경기", "승리"], ["커피", "가격", "상승", "커피", "판매"]]
train_labels = [1, 2, 1, 2]                                     # 주제 (스포츠 1, 경제 2)

vocab = sorted({w for tokens in train_tokens for w in tokens})  # 단어를 중복 없이 모아 정렬
word2idx = {w: i + 1 for i, w in enumerate(vocab)}              # 1번부터 번호 붙이기
print(word2idx)

tokens = ["커피", "기차", "경기"]                                 # 기차는 처음 보는 단어
print([word2idx.get(w, 0) for w in tokens])                     # 글 하나를 단어 번호로 (없으면 0)
```

```
{'가격': 1, '경기': 2, '상승': 3, '승리': 4, '커피': 5, '팀': 6, '판매': 7}
[5, 0, 2]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
