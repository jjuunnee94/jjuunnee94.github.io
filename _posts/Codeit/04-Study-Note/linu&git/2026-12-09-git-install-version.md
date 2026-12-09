---
title: "Git - 설치하고 버전 확인하기"
date: 2026-12-09 18:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, install, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 운영체제별 설치 방법

| 운영체제 | 설치 방법 |
|:---:|:---:|
| Windows | https://git-scm.com 에서 내려받아 설치. 또는 PowerShell에서 `winget install --id Git.Git -e` |
| macOS | 터미널에서 `xcode-select --install` (개발 도구와 함께 설치). Homebrew가 있으면 `brew install git` |
| Linux (Ubuntu) | `sudo apt update` 다음 `sudo apt install git` |

- `winget`은 Windows의 패키지 설치 명령이고, `apt`는 Ubuntu의 패키지 설치 명령이다.
- `sudo`는 관리자 권한으로 실행한다는 뜻이다.

## 2. Windows 설치 프로그램의 질문

- 대부분 기본값(Next)으로 두면 된다. 아래 세 가지만 확인한다.

| 질문 | 고를 것 | 이유 |
|:---:|:---:|:---:|
| Choosing the default editor | `Use Visual Studio Code as Git's default editor` | 커밋 메시지 편집기가 열릴 때 익숙한 VS Code로 열린다 |
| Adjusting the name of the initial branch | `Override ... main` | 새 저장소의 첫 브랜치 이름이 GitHub와 같은 `main`이 된다 |
| Adjusting your PATH | `Git from the command line and also from 3rd-party software` (기본값) | 어느 터미널에서나 `git`을 입력할 수 있다 |

## 3. 설치한 뒤

- 설치가 끝나면 **터미널을 새로 연다.** 설치 전에 열려 있던 터미널은 새로 설치된 프로그램을 찾지 못한다.
- VS Code 터미널이면 VS Code를 완전히 닫았다가 다시 연다.
- 버전 숫자가 **2.28 이상**이면 된다. 새 저장소의 첫 브랜치 이름을 정하는 설정(`init.defaultBranch`)이 이 버전부터 쓰인다.
- 프로그램이 어디에 설치됐는지는 `which git`(PowerShell은 `(Get-Command git).Source`)으로 본다.

## 4. 💻 [터미널]

**① 버전 확인**

```bash
git --version   # 설치된 Git의 버전 출력
```

```text
git version 2.47.1
```

- Windows는 `git version 2.47.1.windows.1`처럼 뒤에 `.windows.1`이 붙는다.

**② 설치 위치 확인**

```bash
which git   # git 프로그램이 있는 위치 출력
```

```text
/usr/bin/git
```

```text
/usr/bin/
└── git        ← 터미널이 PATH를 따라가 찾은 위치 (PC마다 다름)
```

- PowerShell에서는 `(Get-Command git).Source`로 같은 정보를 본다. 예: `C:\Program Files\Git\cmd\git.exe`

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
