---
title: "Image Classification - 01. 사전 학습된 모델과 전이학습"
date: 2026-12-14 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, image-classification, transfer-learning, pretrained, resnet, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 사전 학습된 모델의 활용

- CNN은 작은 필터(커널)로 이미지 전체를 훑어 특징을 뽑고, 풀링으로 크기를 줄인다. LeNet(1998)은 손글씨 숫자에서 약 98% 정확도를 낸 초기 CNN이다
- 학습 방법은 두 가지다

| 방법 | 시작할 때 가중치 | 특징 |
|:---:|:---:|:---:|
| 처음부터 학습 | 랜덤 값 | 많은 데이터와 긴 학습 시간 필요 |
| 사전 학습된 모델 활용 | 큰 데이터로 이미 학습된 값 | 적은 데이터·짧은 시간으로 시작 |

- **사전 학습(Pretraining)**: 대규모 데이터(예: ImageNet)로 미리 학습해 경계·모양·패턴 같은 일반적인 특징을 익혀 둔 것이다
- 슬라이드의 질문: 1000종류 탈 것 분류 모델을 10종류 스포츠카 분류에 활용할 수 있을까? 탈 것을 구분하며 배운 바퀴, 차체 윤곽 같은 특징이 그대로 쓰인다

## 2. 전이학습 (Transfer Learning)

- 이미 학습된 모델의 지식(가중치, 특징)을 새 문제에 가져다 쓰는 기술이다
- 필요한 이유: 데이터 부족 해결, 학습 시간 단축, 성능 개선, 자원 절약
- 잘 작동하는 이유(Low Level Features): CNN 앞쪽 층의 경계·색·질감 같은 저수준 특징은 거의 모든 이미지에 공통이라 그대로 빌려 쓸 수 있다
- 잘 작동하는 조건(Andrew Ng): ① 입력이 같다 ② 사전 학습(A) 데이터가 새 태스크(B)보다 훨씬 많다 ③ A의 저수준 특징이 B에 도움이 된다
- 한계: 사전 학습 데이터와 새 데이터의 **도메인 차이**가 크면 성능이 떨어지고, 고정된 가중치로는 새 데이터에 완전히 적응하지 못할 수 있다

🔍[비교] 전이학습의 두 방식

| | 특징 추출(Feature Extraction) | 미세조정(Fine-tuning) |
|:---:|:---:|:---:|
| 하는 일 | 가중치를 **고정(freeze)**하고 마지막 분류기만 재학습 | 일부 또는 전체 가중치를 새 데이터에 맞게 조정(보통 상위 층만 해제) |
| 장점 | 빠르고 과적합 위험이 낮음 | 문제에 맞게 최적화 |
| 단점 | 사전 학습된 특징에 의존 | 학습 시간이 길고 과적합 위험 |
| 쓰는 때 | **데이터가 적을 때** | 데이터가 충분하고 세밀한 조정이 필요할 때 |

📍[예시] 스포츠카 사진 200장으로 10종 분류

| 판단 | 내용 |
|:---:|:---:|
| 데이터 양 | 200장으로 적음 |
| 입력·특징 | 탈 것 → 스포츠카, 입력이 같고 저수준 특징도 공통 |
| 선택 | **특징 추출**(분류기만 학습) |

## 3. 적용 5단계와 파라미터

| 단계 | 하는 일 | 코드 |
|:---:|:---:|:---:|
| 1 | 사전 학습 모델 선택 | `models.resnet18(...)` |
| 2 | 모델 로드 및 분석(합성곱 부분과 분류기 부분 구분) | `print(pretrained.fc)` |
| 3 | 분류기 수정(1000개 출력 → 새 클래스 수) | `pretrained.fc = nn.Linear(...)` |
| 4 | 가중치 동결/해제 결정 | `p.requires_grad = False` |
| 5 | 학습 및 평가 | 08편 |

- 동결(`requires_grad = False`)을 **먼저**, `fc` 교체를 **나중에** 한다. 새로 만든 층은 기본이 학습 가능이라 새 `fc`만 학습 대상이 된다. 순서가 바뀌면 새 층도 함께 얼어 학습 파라미터가 0개가 된다

📍[예시] 마지막 층이 `Linear(256 → 1000)`이고 새 클래스가 5개

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 기존 `fc` 파라미터 | $256\times1000+1000$ | 257,000 |
| 새 `fc` 파라미터 | $256\times5+5$ | **1,285** |
| 학습 대상 | 새 `fc`만 | 1,285개 |

- ResNet18은 `fc`가 $512\times1000+1000=513{,}000$개이고, 10종류로 교체하면 $512\times10+10=5{,}130$개만 학습한다. 전체 파라미터의 약 0.05%다

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/classification_practice.ipynb)

```python
pretrained = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)   # 1~2단계: ImageNet 사전 학습 ResNet18 불러오기
print(pretrained.fc)                                                    # 마지막 층 확인 (ImageNet 1000종류용)

for p in pretrained.parameters():                                       # 4단계: 모든 파라미터를 하나씩 꺼내
    p.requires_grad = False                                             # 기울기 계산을 꺼서 고정(freeze)

pretrained.fc = nn.Linear(pretrained.fc.in_features, 10)                # 3단계: fc를 입력 512, 출력 10인 새 층으로 교체

n_train = sum(p.numel() for p in pretrained.parameters() if p.requires_grad)   # 학습 대상 파라미터의 원소 수 합
print(f"학습할 파라미터: {n_train:,} 개")
```

```
Linear(in_features=512, out_features=1000, bias=True)
학습할 파라미터: 5,130 개
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
