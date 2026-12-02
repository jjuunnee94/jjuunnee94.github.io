---
title: "Image Classification - 05. CAM"
date: 2026-12-18 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, cam, xai, gap, explainable-ai, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 설명 가능한 AI (XAI)

- 모델이 **왜 그런 예측을 했는지** 사람이 이해할 수 있게 설명하는 기술이다. 내부를 알기 어려운 "블랙박스"를 풀어 신뢰성과 투명성을 높인다

| 분류 | 뜻 |
|:---:|:---:|
| 사후 해석(post-hoc) | 학습이 끝난 모델의 예측을 해석 (CAM, Grad-CAM, LIME, SHAP 등) |
| 모델 자체 해석(ante-hoc) | 처음부터 해석 가능하게 설계 |

- 이미지 분류에서는 "사진의 어느 부분을 보고 이 클래스라고 했는가"를 색으로 겹쳐 보여 준다

## 2. CAM (Class Activation Mapping)

- CNN의 **마지막 합성곱 층의 특징 맵**으로 특정 클래스의 근거 영역을 시각화한다
- 구조 조건: 마지막에 `Flatten` + 완전 연결층이 아니라 **전역 평균 풀링(GAP)** 뒤에 `Linear` 하나가 와야 한다. ResNet이 이 구조다

📐[공식] CAM

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| GAP | 채널 평균(f) = 특징 맵 칸 값의 합 ÷ 픽셀 수(Z) | $f_k=\dfrac{1}{Z}\sum_{i,j}A^k_{ij}$ |
| 클래스 점수 | (클래스 가중치(w) × 채널 평균)의 합 | $y^c=\sum_k w^c_k f_k$ |
| CAM 맵 | 칸마다 (클래스 가중치 × 특징 맵 값)을 채널 방향으로 더함 | $M_c(i,j)=\sum_k w^c_k\,A^k_{ij}$ |

- $A^k$는 $k$번째 특징 맵, $Z=H\times W$는 칸 수다. 세 식을 합치면 $y^c=\dfrac{1}{Z}\sum_{i,j}M_c(i,j)$라서 **CAM 맵의 평균이 클래스 점수**이고, 값이 큰 칸이 그 클래스에 많이 기여한 영역이다. `Linear`에 편향이 있으면 평균은 점수에서 편향을 뺀 값이다
- 그림으로 볼 때는 맵(ResNet은 7×7)을 원본 크기로 키워 히트맵으로 사진 위에 겹친다

📍[예시] 마지막 합성곱 출력 3채널(각 2×2), 클래스 가중치 $w=[0.5,\ -1,\ 2]$

```
A¹ = [[4, 0],    A² = [[0, 6],    A³ = [[1, 1],
      [2, 2]]          [0, 2]]          [3, 1]]
```

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| GAP $f_1$ | $(4+0+2+2)/4$ | 2 |
| GAP $f_2$ | $(0+6+0+2)/4$ | 2 |
| GAP $f_3$ | $(1+1+3+1)/4$ | 1.5 |
| 클래스 점수 $y^c$ | $0.5\times2+(-1)\times2+2\times1.5$ | **2** |
| CAM (0,0) | $0.5\times4-1\times0+2\times1$ | 4 |
| CAM (0,1) | $0.5\times0-1\times6+2\times1$ | −4 |
| CAM (1,0) | $0.5\times2-1\times0+2\times3$ | **7** |
| CAM (1,1) | $0.5\times2-1\times2+2\times1$ | 1 |

- $M_c=\begin{bmatrix}4&-4\\7&1\end{bmatrix}$이고 평균은 $(4-4+7+1)/4=2$로 클래스 점수와 같다. 가장 큰 값은 (행 1, 열 0)이다

| 장점 | 제한 |
|:---:|:---:|
| 구조 변경(GAP 도입)만으로 해석 가능, 기여한 영역이 직관적 | **GAP가 반드시 필요**, FC를 쓰는 모델에는 바로 적용 불가, 기존 모델의 구조 변경이 불가피 |

## 3. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
model = models.resnet18(weights=None).eval()            # ResNet18 구조(GAP + fc), 평가 모드
body = nn.Sequential(*list(model.children())[:-2])      # avgpool, fc를 뺀 합성곱 부분
x = torch.randn(1, 3, 224, 224)                         # 가짜 입력 이미지 1장

with torch.no_grad():                                   # 기울기 기록 끄기
    A = body(x)                                         # 마지막 합성곱 출력 (1, 512, 7, 7)
    out = model(x)                                      # 클래스 점수 (1, 1000)
    c = out.argmax(1).item()                            # 점수가 가장 큰 클래스 번호
    w = model.fc.weight                                 # fc 가중치 (1000, 512)
    cam = (w[c][:, None, None] * A[0]).sum(0)           # 클래스 c의 CAM: 채널별 가중치 곱 후 채널 합 (7, 7)

print("특징 맵:", tuple(A.shape), "/ CAM:", tuple(cam.shape))
print("평균 = 점수 - 편향:", torch.allclose(cam.mean(), out[0, c] - model.fc.bias[c], atol=1e-4))   # 위 성질 확인
```

```
특징 맵: (1, 512, 7, 7) / CAM: (7, 7)
평균 = 점수 - 편향: True
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
