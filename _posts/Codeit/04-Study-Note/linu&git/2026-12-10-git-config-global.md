---
title: "Git - 전역 설정 - git config로 이름과 이메일 정하기"
date: 2026-12-10 09:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, git, config, terminal, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 왜 정해 두는가

- 커밋마다 **"누가 만들었는지"**가 기록된다. 그 이름과 이메일을 한 번 정해 둔다.
- `--global`은 이 PC의 **모든 저장소**에 적용한다는 뜻이다. 한 저장소에만 적용하려면 `--global` 없이 그 저장소 안에서 쓴다.
- 설정은 홈 폴더의 `.gitconfig` 파일에 저장된다.

| 설정 | 뜻 |
|:---:|:---:|
| `user.name`, `user.email` | 커밋에 남는 작성자 |
| `init.defaultBranch main` | 새 저장소의 첫 브랜치 이름을 `main`으로 (GitHub와 같게) |
| `pull.rebase false` | `git pull`이 "합치기(merge)" 방식으로 동작. 이 설정이 없으면 최근 Git은 pull할 때 방식을 고르라는 오류를 낼 수 있다 |
| `core.quotepath false` | 한글 파일 이름을 `\355\225\234` 같은 숫자 대신 그대로 보여 줌 |

## 2. 명령 형태

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 값 넣기 | `git config --global 키 "값"` | 키에 값을 넣는다. 같은 키에 다시 넣으면 덮어쓴다 |
| 전체 보기 | `git config --global --list` | 넣은 설정을 모두 보여 준다 |
| 하나만 보기 | `git config --global 키` | 그 키의 값 하나만 보여 준다 |
| 지우기 | `git config --global --unset 키` | 그 설정을 지운다 |

- 설정 명령은 **성공하면 아무것도 출력하지 않는다.** 확인은 `--list`로 한다.
- 키 이름은 `--list`에서 소문자로 바뀌어 보일 수 있다.
- Windows는 설치 프로그램이 넣은 줄(`core.autocrlf=true` 등)이 더 보일 수 있다.

## 3. 💻 [터미널]

**① 설정 넣고 확인하기** (홍길동과 이메일 자리에 내 것을 넣는다)

```bash
git config --global user.name "홍길동"              # 작성자 이름
git config --global user.email "hong@example.com"   # 작성자 이메일
git config --global init.defaultBranch main         # 첫 브랜치 이름
git config --global pull.rebase false               # pull을 합치기 방식으로
git config --global core.quotepath false            # 한글 파일 이름을 그대로 표시
git config --global --list                          # 넣은 설정 보기
```

```text
user.name=홍길동
user.email=hong@example.com
init.defaultbranch=main
pull.rebase=false
core.quotepath=false
```

```text
~/
└── .gitconfig    ← 위 다섯 줄이 저장되는 파일
```

**② 하나만 보기, 지우기**

```bash
git config --global user.name                  # 이름 하나만 보기
git config --global --unset core.quotepath     # core.quotepath 설정 지우기
git config --global --list                     # 다시 전체 보기
```

```text
홍길동
user.name=홍길동
user.email=hong@example.com
init.defaultbranch=main
pull.rebase=false
```

- `core.quotepath` 줄이 사라졌다. 한글 파일 이름을 쓸 거라면 `git config --global core.quotepath false`로 다시 넣어 둔다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
