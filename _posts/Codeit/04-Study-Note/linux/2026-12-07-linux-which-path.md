---
title: "Linux - 프로그램 찾기와 PATH - which, echo $PATH"
date: 2026-12-07 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, which, path, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 터미널은 프로그램을 어떻게 찾을까
 
- `git`이나 `python`을 입력하면 터미널은 **PATH**라는 환경 변수에 적힌 폴더들을 **차례로 뒤져** 그 이름의 프로그램을 찾는다.
- 찾으면 실행하고, 끝까지 못 찾으면 "명령을 찾을 수 없습니다" 오류를 낸다.
- 이 오류는 대부분 **설치가 안 됐거나**, 설치한 폴더가 **PATH에 없다**는 뜻이다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 프로그램 위치 | `which git` | git 이 실제로 어느 폴더에 있는지 보여 준다 |
| PATH 보기 | `echo $PATH` | 뒤져 보는 폴더 목록을 출력한다 |
| 파이썬 위치 | `which python` | 지금 쓰는 파이썬의 위치를 보여 준다 |

- Windows는 `which` 대신 `where`를 쓴다. 예: `where python`

## 2. PATH 읽는 법

- PATH는 폴더 경로를 **`:`로 이어 붙인 한 줄**이다. 왼쪽 폴더부터 차례로 찾는다.
- 같은 이름의 프로그램이 여러 곳에 있으면 **왼쪽(먼저 나오는) 폴더의 것**이 실행된다.
- conda 환경을 켜면 그 환경의 폴더가 PATH 앞쪽에 들어가서, 환경마다 다른 파이썬이 실행된다.

| PATH의 한 조각 | 뜻 |
|:---:|:---:|
| `/opt/homebrew/bin` | 첫 번째로 뒤지는 폴더 |
| `/usr/local/bin` | 두 번째로 뒤지는 폴더 |
| `/usr/bin` | 세 번째로 뒤지는 폴더 |
| `/bin` | 마지막으로 뒤지는 폴더 |

## 3. 💻 [터미널]

**① 프로그램 위치 확인**

```bash
which git   # git 이 설치된 위치 출력 (없으면 아무것도 안 나오거나 오류)
```

```text
/usr/bin/git
```

**② PATH 보기**

```bash
echo $PATH  # 프로그램을 찾는 폴더 목록 출력 (PC마다 다름)
```

```text
/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin
```

```text
찾는 순서
1 /opt/homebrew/bin
2 /usr/local/bin
3 /usr/bin        ← git 이 여기서 발견됨
4 /bin
```

- 출력 경로는 PC마다 다르다. `:`로 나뉜 폴더를 왼쪽부터 읽는 방법만 알면 된다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
