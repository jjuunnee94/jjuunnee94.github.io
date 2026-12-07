---
title: "Linux - 터미널 열기와 프롬프트 읽기"
date: 2026-12-07 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 터미널과 프롬프트
 
- **터미널**은 마우스 대신 글자 명령을 입력해 컴퓨터를 다루는 창이다. 이런 방식을 **CLI**(명령 줄 인터페이스)라고 한다.
- 파이썬 가상 환경, Git, 패키지 설치 같은 개발 도구는 대부분 터미널에서 다룬다.
- 터미널에는 **프롬프트**가 보인다. 프롬프트는 "명령을 입력하세요"라는 표시이고, **지금 있는 폴더**가 함께 표시된다.
- 명령을 치고 Enter를 누르면 실행된다.

## 2. 터미널 여는 방법

| 환경 | 여는 방법 | 셸 이름 |
|:---:|:---:|:---:|
| VS Code | 메뉴 Terminal → New Terminal, 단축키 `` Ctrl+` `` | macOS는 zsh, Linux는 bash |
| macOS | Spotlight(`Cmd+Space`)에서 "터미널" 검색 | zsh |
| Linux | `Ctrl+Alt+T` | bash |
| Windows | Anaconda Prompt (conda 사용 시) | - |

- **셸**은 입력한 명령을 받아 컴퓨터에 전달하는 프로그램이다. 이름은 달라도 기본 명령은 거의 같다.

## 3. 프롬프트 읽는 법

| 환경 | 프롬프트 모양 | 읽는 법 |
|:---:|:---:|:---:|
| macOS | `myname@MacBook ~ %` | 사용자@컴퓨터 지금폴더 입력준비 |
| Linux | `myname@pc:~$` | 사용자@컴퓨터:지금폴더 입력준비 |

- `~`는 **홈 폴더**를 줄여 쓴 기호이다. 프롬프트에 `~`가 보이면 홈 폴더에 있다는 뜻이다.
- 폴더 안으로 들어가면 프롬프트 끝의 폴더 이름이 바뀐다. 이 변화를 보고 위치를 짐작할 수 있다.
- conda를 쓰는 경우 맨 앞에 `(base)`처럼 현재 켜진 환경 이름이 붙는다.

## 4. 💻 [터미널]

**① 연습 폴더 만들고 들어가기**

```bash
cd $HOME        # 홈 폴더로 이동하기
mkdir sandbox   # 연습용 폴더 sandbox 만들기
cd sandbox      # sandbox 안으로 들어가기
```

```text
~/
└── sandbox/      ← 지금 여기 (프롬프트 끝이 sandbox로 바뀜)
```

- 프롬프트 끝의 폴더 이름이 `sandbox`로 바뀌면 성공이다.
- 터미널을 닫았다 다시 열면 홈 폴더에서 시작하므로 `cd $HOME` 다음 `cd sandbox`를 다시 입력한다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
