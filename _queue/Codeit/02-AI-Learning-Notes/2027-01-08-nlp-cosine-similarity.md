---
title: "NLP - 06. 코사인 유사도"
date: 2027-01-08 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, cosine-similarity, dot-product, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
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

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
import math                                                     # 제곱근 계산 도구

def cosine(a, b):                                               # 두 벡터의 코사인 유사도
    dot = sum(x * y for x, y in zip(a, b))                      # 같은 칸끼리 곱해 더하기 (내적)
    size_a = math.sqrt(sum(x * x for x in a))                   # a의 길이
    size_b = math.sqrt(sum(y * y for y in b))                   # b의 길이
    if size_a == 0 or size_b == 0:                              # 아는 단어가 없으면
        return 0.0                                              # 0으로 나눌 수 없어 0을 돌려줌
    return dot / (size_a * size_b)                              # 내적 ÷ 길이의 곱

A, B, C = [2, 1], [6, 3], [0, 3]                                # [커피, 빵] 횟수
print(round(cosine(A, B), 3))                                   # 같은 이야기를 길게 쓴 글
print(round(cosine(A, C), 3))                                   # 빵만 쓴 글
print(cosine(A, [0, 0]))                                        # 아는 단어가 없는 글
```

```
1.0
0.447
0.0
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
