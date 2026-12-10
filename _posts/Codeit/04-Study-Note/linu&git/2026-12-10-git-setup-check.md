---
title: "Git - 준비 상태 점검과 오류별 대처"
date: 2026-12-10 11:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, gh, troubleshooting, redirection, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 점검 네 줄

- Git 작업을 시작하기 전에 터미널을 **새로 열고** 아래 네 명령이 모두 정상으로 나오는지 본다.

| 명령 | 확인할 것 |
|:---:|:---:|
| `git --version` | Git 버전이 나온다 (2.28 이상) |
| `git config --global --list` | `user.name`, `user.email`이 내 것이다 |
| `gh --version` | `gh version 2.`로 시작한다 |
| `gh auth status` | `Logged in to github.com account 내아이디`가 보인다 |

## 2. 오류별 대처

| 이렇게 나오면 | 할 일 |
|:---:|:---:|
| `git`이나 `gh`를 찾을 수 없다는 오류 | 설치하고 **터미널을 새로 열기**. VS Code 터미널이면 VS Code를 완전히 닫았다가 다시 열기 |
| `--list`에 `user.name`, `user.email`이 없음 | `git config --global user.name "이름"`, `git config --global user.email "이메일"` 다시 입력 |
| `You are not logged into any GitHub hosts` | `gh auth login`을 다시 하고 `gh auth setup-git`까지 한 뒤 확인 |

## 3. 결과를 파일로 남기기

- 점검 결과를 강사나 동료에게 보여 줘야 할 때는 출력을 파일로 저장한다.

| 기호 | 하는 일 |
|:---:|:---:|
| `> 파일` | 정상 출력을 파일에 쓴다 (덮어쓰기). 오류 메시지는 화면에 그대로 나온다 |
| `>> 파일` | 정상 출력을 파일 끝에 덧붙인다 |
| `2>&1` | 오류 메시지도 정상 출력과 같은 곳으로 보낸다 |

- `명령 > 파일 2>&1`이면 정상 출력과 오류 메시지가 모두 파일에 들어간다. 오류까지 남겨야 원인을 볼 수 있어서 점검 결과를 저장할 때 쓴다.

## 4. 💻 [터미널]

**① 점검 결과를 파일 하나에 모으기**

```bash
git --version > check.txt 2>&1                  # 오류까지 포함해 check.txt에 쓰기
gh --version >> check.txt 2>&1                  # check.txt 끝에 덧붙이기
git config --global --list >> check.txt 2>&1   # 전역 설정도 덧붙이기
cat check.txt                                   # 모인 내용 보기
```

```text
git version 2.47.1
gh version 2.63.2 (2024-12-05)
https://github.com/cli/cli/releases/tag/v2.63.2
user.name=홍길동
user.email=hong@example.com
init.defaultbranch=main
pull.rebase=false
core.quotepath=false
```

```text
현재 폴더/
└── check.txt    ← 네 번 나눠 나올 출력이 한 파일에 모임
```

- 이름, 이메일, 아이디가 내 것이면 준비가 끝난 것이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
