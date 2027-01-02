---
title: "NLP - 24. 정확도, 재현율, 정밀도"
date: 2027-02-15 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, nlp, evaluation, accuracy, precision, recall, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 정확도

- 손실은 모델이 **배우는 데** 쓰고, 정확도는 **사람이 읽는 데** 씀: "100편 중 90편을 맞힘"은 바로 이해할 수 있음

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| **정확도** | 맞힌 글 수 ÷ 전체 글 수 | $\text{accuracy}=\dfrac{\text{맞힌 수}}{\text{전체 수}}$ |

📍[예시] 시험용 뉴스 100편 (실제 세계 90편, 실제 과학기술 10편)

| 모델 | 답하는 방식 | 세계 | 과학기술 | 정확도 |
|:---:|:---:|:---:|:---:|:---:|
| **A** | 두 주제를 나눠 답함 | 81편 맞힘 | 9편 맞힘 | **0.9** |
| **B** | 모두 세계라고 답함 | 90편 맞힘 | 0편 맞힘 | **0.9** |

- B는 과학기술을 하나도 못 맞혔지만 정확도는 A와 같음 → 글이 많은 주제에 묻혀 드러나지 않음

## 2. 재현율과 정밀도

- 두 값 모두 주제마다 따로 계산하고, 위의 숫자(맞힌 글)는 같지만 **나누는 수**가 다름

| 이름 | 말로 푼 식 | 기호 식 | 묻는 것 |
|:---:|:---:|:---:|:---:|
| **재현율** | 맞힌 글 ÷ **실제로** 그 주제인 글 | $\dfrac{TP}{TP+FN}$ | 놓치지 않았나 |
| **정밀도** | 맞힌 글 ÷ 그 주제라고 **답한** 글 | $\dfrac{TP}{TP+FP}$ | 답을 믿을 수 있나 |

- 맞힌 글($TP$): 과학기술을 과학기술이라고 답한 글
- 놓친 글($FN$): 과학기술인데 다른 주제라고 답한 글
- 잘못 답한 글($FP$): 다른 주제인데 과학기술이라고 답한 글

📍[예시] 과학기술의 재현율과 정밀도

| 모델 | 답하는 방식 | 재현율 | 정밀도 |
|:---:|:---:|:---:|:---:|
| **A** | 18편을 과학기술이라고 답하고 9편 맞힘 | $9\div10=$ **0.9** | $9\div18=$ **0.5** |
| **C** | 100편 모두 과학기술이라고 답함 | $10\div10=$ **1** | $10\div100=$ **0.1** |
| **D** | 확실한 4편만 답하고 모두 맞힘 | $4\div10=$ **0.4** | $4\div4=$ **1** |

- C는 놓친 글이 없지만 답을 믿을 수 없고, D는 답을 믿을 수 있지만 6편을 놓침
- 한쪽 값만 보면 C나 D를 좋은 모델로 착각할 수 있어 **둘을 함께** 봐야 함

## 3. 💻 [코드]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/nlp_practice.ipynb)

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score  # 채점 함수

test_labels = [0] * 90 + [1] * 10                               # 정답: 세계(0) 90편, 과학기술(1) 10편
preds_a = [0] * 81 + [1] * 9 + [1] * 9 + [0]                    # A: 세계 81편, 과학기술 9편을 맞힘
preds_b = [0] * 100                                             # B: 모두 세계라고 답함

print(accuracy_score(test_labels, preds_a))                     # A의 정확도
print(accuracy_score(test_labels, preds_b))                     # B의 정확도
print(recall_score(test_labels, preds_a, average=None))         # A의 재현율, None은 주제마다 하나씩
print(recall_score(test_labels, preds_b, average=None))         # B의 재현율
print(precision_score(test_labels, preds_a, average=None).round(3))  # A의 정밀도, 소수 셋째 자리까지
```

```
0.9
0.9
[0.9 0.9]
[1. 0.]
[0.988 0.5  ]
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
