---
title: "Generative Model - 15. 모드 붕괴 처방과 평가 코드"
date: 2027-01-19 09:00:00 +0900
categories: [Codeit, 02-AI-Learning-Notes]
tags: [codeit, generative-model, mode-collapse, ttur, spectral-norm, fid, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 모드 붕괴 처방

| 처방 | 하는 일 | 코드 |
|:---:|:---:|:---:|
| 미니배치 표준편차 | 판별자에게 "배치의 이미지들이 서로 얼마나 다른가"를 알려 줌. 가짜가 다 똑같으면 바로 들킴 | `h.std(dim=0).mean()` |
| TTUR (두 학습률) | 판별자는 빠르게(4e-4), 생성자는 천천히(1e-4) | `lr_D=4e-4, lr_G=1e-4` |
| 스펙트럴 노름 | 판별자가 너무 빨리 강해지지 않게 묶는 장치 | `SN(...)` |

- 📍[예시] 특징값이 배치 3장에서 $[1,3,5]$이면 평균 3, 표준편차 $\sqrt{8/2}=2$. 3장이 모두 $[4,4,4]$이면 표준편차 0 → 판별자가 "전부 똑같다"를 바로 알아챔

## 2. 💻 [코드]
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
