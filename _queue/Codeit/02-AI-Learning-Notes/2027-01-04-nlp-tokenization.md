---
title: "NLP - 02. 정제와 토큰화"
date: 2027-01-04 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, text-cleaning, tokenization, bpe, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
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

## 2. 토큰화

- **토큰화**: 글을 모델이 다룰 단위로 자르는 일, 자른 조각이 **토큰**

| 단위 | 방법 | 한계 |
|:---:|:---:|:---:|
| **단어** | 띄어쓰기로 자름 | 한국어는 조사가 붙어 같은 단어가 여러 개로 나뉨 |
| **형태소** | 뜻을 가진 가장 작은 단위로 자름 | 처음 보는 단어를 처리하지 못함 |
| **서브워드** | 단어를 더 작은 조각으로 자름 | 조각 자체에는 뜻이 없을 수 있음 |

- `책을`, `책이`, `책도`를 띄어쓰기로만 자르면 서로 관계없는 세 단어가 됨

📍[예시] `동생이 책을 읽었다`를 형태소로 자르기

| 조각 | 종류 | 기본형 | 남기기 |
|:---:|:---:|:---:|:---:|
| 동생 | 명사 | 동생 | **O** |
| 이 | 조사 | 이 | X |
| 책 | 명사 | 책 | **O** |
| 을 | 조사 | 을 | X |
| 읽 | 동사 | 읽다 | **O** |
| 었, 다 | 어미 | 었, 다 | X |

## 3. 서브워드와 BPE

- **OOV 문제**: 어휘에 없는 단어가 들어오면 처리할 방법이 없는 문제
- **BPE**: 글자 하나하나로 쪼갠 뒤, 가장 자주 붙어 나오는 두 조각을 합치기를 반복해 서브워드를 정하는 방법

📍[예시] play 5번, played 2번, stay 3번

| 순서 | 가장 많이 붙은 쌍 | 횟수 | 합친 뒤 |
|:---:|:---:|:---:|:---:|
| 1 | a + y | $5+2+3=10$ | p l **ay** / p l **ay** e d / s t **ay** |
| 2 | p + l | $5+2=7$ | **pl** ay / **pl** ay e d / s t ay |
| 3 | pl + ay | $5+2=7$ | **play** / **play** e d / s t ay |

- 단어가 나온 횟수를 함께 세야 자주 쓰는 단어의 조각이 먼저 만들어짐
- 처음 보는 `plays`가 들어왔을 때

| 방법 | 처리 결과 |
|:---:|:---:|
| **단어 단위** | 목록에 없어 "모르는 단어"가 됨 |
| **서브워드 단위** | 아는 조각 **play + s**로 나타냄 |

## 4. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import re                                                 # 정규표현식 도구
import nltk                                               # 영어 불용어 목록을 주는 라이브러리
from nltk.corpus import stopwords                         # 불용어 목록 꺼내기
from kiwipiepy import Kiwi                                # 한국어 형태소 분석기

nltk.download("stopwords", quiet=True)                    # 불용어 목록 내려받기
stop_words = set(stopwords.words("english"))              # 영어 불용어를 집합으로 준비

def tokenize(text):                                       # 영어 글을 단어 리스트로 바꾸는 함수
    text = re.sub(r"[^a-z\s]", " ", text.lower())         # 소문자로 바꾸고 기호·숫자는 공백으로
    words = text.split()                                  # 공백을 기준으로 자르기
    return [w for w in words if w not in stop_words]      # 불용어가 아닌 단어만 남기기

kiwi = Kiwi()                                             # 형태소 분석기 만들기
CONTENT = ("NN", "VV", "VA", "XR", "MAG")                 # 명사, 동사, 형용사, 어근, 부사

def tokenize_ko(text):                                    # 한국어 글을 기본형 리스트로 바꾸는 함수
    return [t.lemma for t in kiwi.tokenize(text) if t.tag.startswith(CONTENT)]  # 뜻이 있는 품사만 기본형으로

print(tokenize("BTS Wins 3 Awards!! It's GREAT."))        # 영어 토큰화
print(tokenize_ko("동생이 책을 읽었다"))                     # 한국어 토큰화
```

```
['bts', 'wins', 'awards', 'great']
['동생', '책', '읽다']
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
