---
title: "Generative Model - 08. 생성 모델 평가: FID, 조건 정확도, 다양성"
date: 2026-12-31 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, evaluation, fid, mode-collapse, ttur, spectral-norm, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 평가 지표
- GAN은 손실값만으로 좋아졌는지 알 수 없고, 모드 붕괴가 일어나도 손실은 정상처럼 보임 → 결과물을 따로 측정

| 지표 | 무엇을 재는가 | 방향 |
|:---:|:---:|:---:|
| FID | 진짜 묶음과 생성 묶음이 통계적으로 얼마나 다른가 | 낮을수록 좋음 |
| 조건 정확도 | 요청한 숫자로 읽히는가 (분류기가 판단) | 높을수록 좋음 |
| 클래스 안 다양성 | 같은 숫자를 여러 번 시켰을 때 서로 다른가 | 진짜와 비슷할수록 좋음 |

- FID는 Inception v3로 이미지마다 2048칸 특징을 뽑아 계산하며, **라벨을 보지 않음** → 조건 준수는 조건 정확도로 따로 측정
- 진짜끼리 비교한 값이 **바닥값**. 생성 FID가 바닥값에 가까울수록 좋음

| 이름 | 말로 푼 식 | 기호 식 |
|:---:|:---:|:---:|
| FID | (두 평균의 차)² + 퍼짐 차이 | $\|\mu_1-\mu_2\|^2+\mathrm{Tr}\left(\Sigma_1+\Sigma_2-2(\Sigma_1\Sigma_2)^{1/2}\right)$ |
| 조건 정확도 | 요청한 숫자로 읽힌 장수 ÷ 전체 장수 | $\dfrac{\text{맞게 읽힌 장수}}{\text{생성한 장수}}$ |
| 다양성 비율 | 생성의 픽셀별 표준편차 평균 ÷ 진짜의 픽셀별 표준편차 평균 | $\dfrac{\overline{s_{생성}}}{\overline{s_{진짜}}}$ |

- 특징을 1칸으로 줄이면 $\Sigma$가 분산이 되어 FID $=(\mu_1-\mu_2)^2+(\sqrt{\Sigma_1}-\sqrt{\Sigma_2})^2$

## 2. 계산 예시
- 📍[예시] FID(특징 1칸): 진짜 $\mu_1=0.2,\ \Sigma_1=0.04$ / 생성 $\mu_2=0.5,\ \Sigma_2=0.09$

| 단계 | 계산 | 결과 |
|:---:|:---:|:---:|
| 평균 차이 | $(0.2-0.5)^2$ | **0.09** |
| 퍼짐 차이 | $0.04+0.09-2\sqrt{0.04\times0.09}=0.13-0.12$ | **0.01** |
| FID | $0.09+0.01$ | **0.10** |

- 두 분포가 같으면 FID는 0. 평균이 같아도 퍼짐이 다르면 값이 생김($\Sigma_1=0.04,\ \Sigma_2=0.16$이면 $(0.4-0.2)^2=0.04$) → **다양성 부족**도 잡아냄
- 📍[예시] 조건 정확도와 다양성

| 지표 | 계산 | 결과 |
|:---:|:---:|:---:|
| 조건 정확도 | 7을 200장 요청, 170장이 7로 읽힘 → $170/200$ | **85%** |
| 다양성 비율 | 생성 평균 0.12 ÷ 진짜 평균 0.30 | **40%** |

- 다양성 비율이 훨씬 작으면 같은 그림만 반복하는 **모드 붕괴 신호**

## 3. 모드 붕괴 처방

| 처방 | 하는 일 | 코드 |
|:---:|:---:|:---:|
| 미니배치 표준편차 | 판별자에게 "배치의 이미지들이 서로 얼마나 다른가"를 알려 줌. 가짜가 다 똑같으면 바로 들킴 | `h.std(dim=0).mean()` |
| TTUR (두 학습률) | 판별자는 빠르게(4e-4), 생성자는 천천히(1e-4) | `lr_D=4e-4, lr_G=1e-4` |
| 스펙트럴 노름 | 판별자가 너무 빨리 강해지지 않게 묶는 장치 | `SN(...)` |

- 📍[예시] 특징값이 배치 3장에서 $[1,3,5]$이면 평균 3, 표준편차 $\sqrt{8/2}=2$. 3장이 모두 $[4,4,4]$이면 표준편차 0 → 판별자가 "전부 똑같다"를 바로 알아챔

## 4. 💻 [코드]
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jjuunnee94/jjuunnee94.github.io/blob/main/notebooks/gan_cgan_practice.ipynb)

```python
def fid_score(f1, f2):
    mu1, mu2 = f1.mean(0), f2.mean(0)                            # 두 묶음의 특징 평균
    c1, c2 = np.cov(f1, rowvar=False), np.cov(f2, rowvar=False)  # 두 묶음의 특징 공분산
    covmean = scipy.linalg.sqrtm(c1 @ c2)                        # (Σ1Σ2)의 제곱근
    if np.iscomplexobj(covmean):
        covmean = covmean.real                                   # 계산 오차로 생긴 허수부 버리기
    return float(((mu1 - mu2) ** 2).sum() + np.trace(c1 + c2 - 2 * covmean))  # FID 식 그대로

labels = torch.arange(3).repeat_interleave(2)                    # 숫자마다 2장씩 요청: 0,0,1,1,2,2
pred = torch.tensor([0, 0, 1, 2, 2, 2])                          # 분류기가 읽은 숫자
hit = (pred == labels).float()                                   # 요청대로 읽히면 1, 아니면 0
print(round(hit.mean().item(), 4))                               # 조건 정확도

imgs = generate(G, [c] * 200)                                    # 숫자 c를 200장 생성
div = imgs.std(dim=0).mean().item()                              # 픽셀별 표준편차의 평균 (클수록 다양)
```

```
0.8333
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
