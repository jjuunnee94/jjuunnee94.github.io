---
title: "Semantic Segmentation - 03. U-Net 구현"
date: 2026-12-01 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, mission8, semantic-segmentation, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
---

## 1. U-Net 모델 정의

* **수축 경로(Encoder):** `DoubleConv`(Conv-BatchNorm-ReLU 2회)와 `MaxPool2d(2)`로 해상도를 줄이면서 채널 수를 32 → 64 → 128 → 256으로 늘림
* **확장 경로(Decoder):** `ConvTranspose2d`로 해상도를 2배로 키우고, 같은 해상도의 인코더 특징 맵을 `torch.cat`으로 채널 방향에 결합함(스킵 연결)
* **출력층:** 1×1 합성곱으로 픽셀마다 12개 클래스 점수(로짓)를 만듦

```python
class DoubleConv(nn.Module):  # 합성곱 블록: (Conv → BatchNorm → ReLU) × 2
    def __init__(self, in_channels, out_channels):  # 입력·출력 채널 수를 받음
        super().__init__()  # nn.Module 초기화
        self.block = nn.Sequential(  # 아래 레이어를 순서대로 실행하는 묶음
            nn.Conv2d(in_channels, out_channels, kernel_size=3, padding=1),  # 3×3 합성곱 (padding=1로 크기 유지)
            nn.BatchNorm2d(out_channels),  # 배치 정규화
            nn.ReLU(inplace=True),  # 활성화 함수 ReLU
            nn.Conv2d(out_channels, out_channels, kernel_size=3, padding=1),  # 두 번째 3×3 합성곱
            nn.BatchNorm2d(out_channels),  # 배치 정규화
            nn.ReLU(inplace=True),  # 활성화 함수 ReLU
        )

    def forward(self, x):  # 순전파
        return self.block(x)  # 블록을 통과한 결과 반환


class UNet(nn.Module):  # U-Net 모델
    def __init__(self, n_classes=12, base=32):  # 클래스 수와 기본 채널 수(32)
        super().__init__()  # nn.Module 초기화
        self.enc1 = DoubleConv(3, base)  # 인코더 1: 3 → 32채널
        self.enc2 = DoubleConv(base, base * 2)  # 인코더 2: 32 → 64채널
        self.enc3 = DoubleConv(base * 2, base * 4)  # 인코더 3: 64 → 128채널
        self.pool = nn.MaxPool2d(2)  # 2×2 최대 풀링 (해상도 절반)
        self.bottleneck = DoubleConv(base * 4, base * 8)  # 가장 깊은 층: 128 → 256채널

        self.up3 = nn.ConvTranspose2d(base * 8, base * 4, kernel_size=2, stride=2)  # 업샘플링 3: 해상도 2배, 256 → 128채널
        self.dec3 = DoubleConv(base * 8, base * 4)  # 디코더 3: (업샘플 128 + 인코더 128) = 256 → 128채널
        self.up2 = nn.ConvTranspose2d(base * 4, base * 2, kernel_size=2, stride=2)  # 업샘플링 2: 128 → 64채널
        self.dec2 = DoubleConv(base * 4, base * 2)  # 디코더 2: 128 → 64채널
        self.up1 = nn.ConvTranspose2d(base * 2, base, kernel_size=2, stride=2)  # 업샘플링 1: 64 → 32채널
        self.dec1 = DoubleConv(base * 2, base)  # 디코더 1: 64 → 32채널

        self.out = nn.Conv2d(base, n_classes, kernel_size=1)  # 1×1 합성곱으로 픽셀마다 12개 클래스 점수(로짓) 출력

    def forward(self, x):  # 순전파
        enc1 = self.enc1(x)  # 512×512, 32채널
        enc2 = self.enc2(self.pool(enc1))  # 256×256, 64채널
        enc3 = self.enc3(self.pool(enc2))  # 128×128, 128채널
        bottleneck = self.bottleneck(self.pool(enc3))  # 64×64, 256채널

        dec3 = self.dec3(torch.cat([self.up3(bottleneck), enc3], dim=1))  # 업샘플링 후 enc3와 채널 방향으로 결합(스킵 연결)
        dec2 = self.dec2(torch.cat([self.up2(dec3), enc2], dim=1))  # 업샘플링 후 enc2와 결합
        dec1 = self.dec1(torch.cat([self.up1(dec2), enc1], dim=1))  # 업샘플링 후 enc1과 결합
        return self.out(dec1)  # (배치, 12, 512, 512) 로짓 반환


model = UNet(n_classes=num_classes).to(device)  # 모델 생성 후 장치로 이동
n_params = sum(p.numel() for p in model.parameters())  # 전체 파라미터 수 계산
print(f"U-Net 파라미터 수: {n_params:,}개 | 할당 장치: {device}")  # 파라미터 수와 장치 출력
```

```
U-Net 파라미터 수: 1,928,780개 | 할당 장치: mps
```

* 해상도는 512 → 256 → 128 → 64(가장 깊은 층)로 줄었다가 128 → 256 → 512로 복원되고, 채널은 32 → 64 → 128 → 256 → 128 → 64 → 32를 거쳐 마지막에 12개가 됨
* 스킵 연결로 인코더 특징 맵이 합쳐지면 채널이 두 배가 되므로(예: 128 + 128 = 256) 디코더 블록의 입력 채널이 `base * 8`, `base * 4`, `base * 2`로 설정됨
* 풀링을 3번만 하는 얕은 구조이고 `base=32`로 가볍게 시작해 파라미터는 1,928,780개(약 193만 개)임
* `ConvTranspose2d(kernel_size=2, stride=2)`는 해상도를 정확히 2배로 만들어서 인코더 특징 맵과 크기가 맞음

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 수행한 미션을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
