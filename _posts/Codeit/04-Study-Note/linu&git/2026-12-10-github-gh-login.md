---
title: "GitHub - 계정 만들기와 gh 설치·로그인"
date: 2026-12-10 10:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, github, gh, cli, authentication, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. GitHub 계정

1. https://github.com 에서 **Sign up**을 누른다. 아이디는 저장소 주소(`github.com/아이디/저장소`)가 되므로 짧고 알아보기 쉽게 정한다.
2. 가입 이메일의 인증 메일을 확인한다.
3. **Settings → Password and authentication**에서 2단계 인증(2FA)을 켠다. GitHub는 코드를 올리는 계정에 2FA를 요구한다. 휴대폰 인증 앱(Google Authenticator 등)을 쓰면 된다.
4. (선택) **Settings → Emails**에서 `Keep my email addresses private`를 켜고, noreply 주소를 Git의 `user.email`로 쓴다.

- 브라우저에서 로그인한 뒤 오른쪽 위 프로필 사진을 누르면 내 아이디가 보이면 성공이다.

## 2. GitHub CLI(`gh`) 설치

| 운영체제 | 설치 방법 |
|:---:|:---:|
| Windows | `winget install --id GitHub.cli -e`, 또는 https://cli.github.com 에서 설치 파일 |
| macOS | `brew install gh` |
| Linux (Ubuntu) | https://github.com/cli/cli/blob/trunk/docs/install_linux.md 의 apt 안내 |

- 설치 뒤 **터미널을 새로 열고** 확인한다.

## 3. `gh auth login`의 질문

- 질문이 몇 개 나온다. 화살표 키로 고르고 Enter를 누른다.

| 질문 | 고를 것 |
|:---:|:---:|
| Where do you use GitHub? | `GitHub.com` |
| What is your preferred protocol for Git operations? | `HTTPS` |
| Authenticate Git with your GitHub credentials? | `Yes` |
| How would you like to authenticate GitHub CLI? | `Login with a web browser` |

- 화면에 나온 8자리 코드(`ABCD-1234` 모양)를 복사하고 Enter를 누르면 브라우저가 열린다. 코드를 붙여 넣고 **Authorize**를 누르면 끝이다.

## 4. 💻 [터미널]

**① 설치 확인**

```bash
gh --version   # gh 버전 출력
```

```text
gh version 2.63.2 (2024-12-05)
https://github.com/cli/cli/releases/tag/v2.63.2
```

**② 로그인**

```bash
gh auth login   # 질문에 답하고 브라우저에서 코드를 붙여 넣기
```

```text
! First copy your one-time code: ABCD-1234
Press Enter to open https://github.com/login/device in your browser...
✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
✓ Logged in as my-id
```

**③ `git push`가 `gh` 로그인을 쓰게 연결하고 상태 확인**

```bash
gh auth setup-git   # git이 gh의 로그인 정보를 쓰도록 연결 (성공하면 출력 없음)
gh auth status      # 로그인 상태 확인
```

```text
github.com
  ✓ Logged in to github.com account my-id (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

- `✓ Logged in to github.com account 내아이디`와 `Token scopes`에 `'repo'`가 보이면 성공이다.

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
