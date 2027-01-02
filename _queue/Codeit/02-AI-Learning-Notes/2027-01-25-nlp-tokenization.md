---
title: "NLP - 03. 토큰화와 BPE"
date: 2027-01-25 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, tokenization, morpheme, subword, bpe, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 토큰화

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

## 2. 서브워드와 BPE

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

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
from kiwipiepy import Kiwi                                # 한국어 형태소 분석기

kiwi = Kiwi()                                             # 형태소 분석기 만들기
CONTENT = ("NN", "VV", "VA", "XR", "MAG")                 # 명사, 동사, 형용사, 어근, 부사

def tokenize_ko(text):                                    # 한국어 글을 기본형 리스트로 바꾸는 함수
    return [t.lemma for t in kiwi.tokenize(text) if t.tag.startswith(CONTENT)]  # 뜻이 있는 품사만 기본형으로

print(tokenize_ko("동생이 책을 읽었다"))                     # 한국어 토큰화
print(tokenize_ko("책이 재미있다"))                          # 조사가 달라도 같은 "책"
```

```
['동생', '책', '읽다']
['책', '재미있다']
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
