---
title: "Git - 버전 관리와 GitHub, 준비물 한눈에 보기"
date: 2026-12-09 17:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, github, version-control, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. Git과 GitHub

- **Git**은 내 PC에서 파일의 변경 기록(버전)을 남기는 도구이다. 언제, 누가, 무엇을 바꿨는지 되짚고, 필요하면 이전 모습으로 돌아갈 수 있다.
- **GitHub**는 그 기록을 인터넷에 두고 다른 사람과 나누는 서비스이다. Git이 "기록 도구"라면 GitHub는 "기록을 올려 두는 곳"이다.
- **GitHub CLI**(`gh`)는 저장소 만들기, PR 올리기, 이슈 보기 같은 GitHub 작업을 브라우저 대신 터미널 명령으로 하는 공식 도구이다.

## 2. 준비물

| 준비물 | 하는 일 | 확인 방법 |
|:---:|:---:|:---:|
| 터미널 | 명령을 치는 곳 | 터미널 창이 열린다 |
| Git | 내 PC에서 버전 기록 | `git --version` |
| Git 전역 설정 | 커밋에 남을 내 이름과 이메일 | `git config --global --list` |
| GitHub 계정 | 내 저장소를 두는 곳 | 브라우저에서 로그인 |
| GitHub CLI(`gh`) | 터미널에서 GitHub 다루기 | `gh --version` |
| `gh` 로그인 | 내 계정으로 연결 | `gh auth status` |

## 3. 터미널 고르기

| 운영체제 | 권하는 터미널 | 여는 방법 |
|:---:|:---:|:---:|
| Windows | **PowerShell** | 시작 메뉴에서 PowerShell, 또는 VS Code의 Terminal → New Terminal |
| macOS | zsh (기본 **터미널** 앱) | Spotlight에서 "터미널", 또는 VS Code 터미널 |
| Linux | bash | `Ctrl+Alt+T`, 또는 VS Code 터미널 |

- Windows에는 옛 **명령 프롬프트(cmd)**와, Git을 설치하면 생기는 **Git Bash**도 있다.
- Git 명령은 어느 터미널에서나 똑같다. 다만 폴더·파일을 다루는 명령은 터미널마다 조금씩 다르다.
- 해시, 날짜, 경로, 아이디는 사람마다 다르게 나온다. 글에 나오는 `my-id`는 내 GitHub 아이디로 바꿔 읽는다.

## 4. 💻 [터미널]

**① 이미 설치돼 있는지 확인하기**

```bash
git --version   # Git이 설치돼 있으면 버전을 출력
gh --version    # GitHub CLI가 설치돼 있으면 버전을 출력
```

```text
git version 2.47.1
gh version 2.63.2 (2024-12-05)
https://github.com/cli/cli/releases/tag/v2.63.2
```

- `command not found` 또는 "인식되지 않습니다"가 나오면 아직 설치되지 않은 것이다.
- 버전 숫자는 달라도 된다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
