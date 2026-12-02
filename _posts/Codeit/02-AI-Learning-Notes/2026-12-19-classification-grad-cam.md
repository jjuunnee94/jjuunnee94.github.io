---
title: "Image Classification - 06. Grad-CAM"
date: 2026-12-19 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, grad-cam, xai, gradient, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Grad-CAM (Gradient-weighted CAM)

- CAM은 GAP가 있는 모델에만 쓸 수 있었다. Grad-CAM은 **기울기(gradient)**로 이 제한을 없애, 마지막 합성곱 층만 있으면 ResNet, VGG 같은 사전 학습된 다양한 CNN에 적용할 수 있다
- 기울기 $\dfrac{\partial y^c}{\partial A^k_{ij}}$는 "특징 맵 $k$의 $(i,j)$ 칸 값이 조금 커질 때 클래스 점수가 얼마나 변하는가"다. 클수록 그 칸이 점수에 큰 영향을 준다

📐[공식] Grad-CAM

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| 채널 중요도 | (그 채널 각 칸의 기울기 합) ÷ 칸 수(Z) | $\alpha^c_k=\dfrac{1}{Z}\sum_{i,j}\dfrac{\partial y^c}{\partial A^k_{ij}}$ |
| Grad-CAM 맵 | ReLU((채널 중요도 × 특징 맵)을 채널 방향으로 더한 값) | $L^c=\mathrm{ReLU}\Big(\sum_k\alpha^c_kA^k\Big)$ |

- $y^c$는 클래스 $c$의 소프트맥스 이전 점수, $Z=H\times W$는 특징 맵 칸 수다
- ReLU는 그 클래스를 **억제하는** 음의 기여를 지우고 양의 기여만 남긴다
- GAP + `Linear` 구조에서는 $\alpha^c_k=\dfrac{w^c_k}{Z}$가 되어 CAM과 같은 결과(크기만 $1/Z$)가 된다. 즉 CAM은 Grad-CAM의 특수한 경우다

📍[예시] 2채널, 각 2×2 ($Z=4$)

```
A¹ = [[1, 3],    A² = [[2, 0],
      [2, 0]]          [1, 1]]
∂y/∂A¹ = [[0.2, 0.4],    ∂y/∂A² = [[-0.1, -0.3],
          [0.2, 0.2]]              [ 0.0, -0.2]]
```

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| $\alpha_1$ | $(0.2+0.4+0.2+0.2)/4=1.0/4$ | 0.25 |
| $\alpha_2$ | $(-0.1-0.3+0-0.2)/4=-0.6/4$ | −0.15 |
| 합 (0,0) | $0.25\times1+(-0.15)\times2$ | −0.05 |
| 합 (0,1) | $0.25\times3+(-0.15)\times0$ | 0.75 |
| 합 (1,0) | $0.25\times2+(-0.15)\times1$ | 0.35 |
| 합 (1,1) | $0.25\times0+(-0.15)\times1$ | −0.15 |
| ReLU 후 $L^c$ | 음수는 0 | $\begin{bmatrix}0&0.75\\0.35&0\end{bmatrix}$ |

- 가장 주목한 칸은 (행 0, 열 1)이다

## 2. CAM과 Grad-CAM 비교

| 항목 | CAM | Grad-CAM |
|:---:|:---:|:---:|
| 구조 의존성 | GAP를 쓴 모델에 한정 | 구조에 구애받지 않음 |
| 가중치 | 학습된 가중치와 특징 맵의 선형 조합 | 역전파로 얻은 기울기의 공간 평균 |
| 적용 범위 | 제한적 | 범용적(다양한 CNN과 태스크) |
| 계산 | 비교적 단순 | 역전파를 추가로 계산 |

- 장점: 모델 구조 무관, 직관적 시각화, 오류·편향 영역을 찾는 디버깅 도구
- 제한: 출력 스케일과 비선형성의 영향을 받고, 기울기 노이즈에 민감하며, ReLU 때문에 음의 기여 정보는 제공되지 않는다

## 3. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
model = models.resnet18(weights=None).eval()            # ResNet18 구조, 평가 모드
body = nn.Sequential(*list(model.children())[:-2])      # avgpool, fc를 뺀 합성곱 부분
x = torch.randn(1, 3, 224, 224)                         # 가짜 입력 이미지 1장

A = body(x)                                             # 마지막 합성곱 출력 (1, 512, 7, 7)
A.retain_grad()                                         # 중간 텐서 A의 기울기도 남기기
out = model.fc(model.avgpool(A).flatten(1))             # GAP → 한 줄로 펴기 → fc, 클래스 점수 (1, 1000)
c = out.argmax(1).item()                                # 점수가 가장 큰 클래스 번호
out[0, c].backward()                                    # 클래스 c의 점수를 A로 미분(역전파)

alpha = A.grad[0].mean(dim=(1, 2))                      # 채널 중요도: 기울기의 공간 평균 (512,)
cam = F.relu((alpha[:, None, None] * A[0].detach()).sum(0))   # 가중합 후 ReLU, Grad-CAM (7, 7)
print("기울기 shape:", tuple(A.grad.shape), "/ Grad-CAM:", tuple(cam.shape))
print("중요도 = 가중치 / 49:", torch.allclose(alpha, model.fc.weight[c].detach() / 49, atol=1e-5))   # CAM과의 관계 확인
```

```
기울기 shape: (1, 512, 7, 7) / Grad-CAM: (7, 7)
중요도 = 가중치 / 49: True
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
