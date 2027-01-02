---
title: "NLP - 02. 정제와 불용어"
date: 2027-01-24 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-cleaning, regex, stopwords, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 정제

- 컴퓨터는 글자가 하나라도 다르면 다른 단어로 봄: Game, game, game!은 서로 다른 세 단어
- **정제**: 토큰으로 자르기 전에 글의 모양을 맞추는 일
- **불용어**: the, is, of처럼 어느 글에나 나와 주제를 구별해 주지 못하는 단어

| 패턴 | 뜻 |
|:---:|:---:|
| `[a-z\s]` | 소문자 또는 공백 한 글자 |
| `[^a-z\s]` | 소문자도 공백도 **아닌** 글자 |
| `re.sub(찾을 것, 바꿀 것, 글)` | 글에서 찾아 바꾸기 |

📍[예시] `BTS Wins 3 Awards!! It's GREAT.`

| 단계 | 결과 |
|:---:|:---:|
| 소문자로 | bts wins 3 awards!! it's great. |
| 기호·숫자를 공백으로 | bts wins awards it s great |
| 자르기 | bts, wins, awards, it, s, great |
| 불용어 빼기 | **bts, wins, awards, great** |

- 소문자 변환이 먼저여야 함: 대문자는 `[^a-z\s]`에 걸려 기호처럼 지워짐 (The Game → he ame)
- 기호는 빈 글자가 아니라 **공백**으로 바꿔야 함: 그래야 `good,bad`가 한 단어로 붙지 않음
- 불용어는 맞히려는 것에 따라 골라야 함: not을 빼면 "not good"이 "good"만 남아 감성 분석에서는 뜻이 뒤집힘

## 2. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import re                                                 # 정규표현식 도구
import nltk                                               # 영어 불용어 목록을 주는 라이브러리
from nltk.corpus import stopwords                         # 불용어 목록 꺼내기

nltk.download("stopwords", quiet=True)                    # 불용어 목록 내려받기
stop_words = set(stopwords.words("english"))              # 영어 불용어를 집합으로 준비

def tokenize(text):                                       # 영어 글을 단어 리스트로 바꾸는 함수
    text = re.sub(r"[^a-z\s]", " ", text.lower())         # 소문자로 바꾸고 기호·숫자는 공백으로
    words = text.split()                                  # 공백을 기준으로 자르기
    return [w for w in words if w not in stop_words]      # 불용어가 아닌 단어만 남기기

print(tokenize("BTS Wins 3 Awards!! It's GREAT."))        # 영어 토큰화
print(tokenize("The Game was good,bad"))                  # 대문자와 쉼표가 있는 글
```

```
['bts', 'wins', 'awards', 'great']
['game', 'good', 'bad']
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
