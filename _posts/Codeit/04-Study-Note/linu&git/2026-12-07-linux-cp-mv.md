---
title: "Linux - 복사·이동·이름 바꾸기 - cp, mv"
date: 2026-12-07 13:00:00 +0900
categories: [Codeit, 04-Study-Note]
tags: [codeit, linux, terminal, cp, mv, 코드잇스프린트, AI, AI부트캠프, AI엔지니어, AI엔지니어취업]
math: true
---

## 1. 복사와 이동
 
- `cp`는 **copy**의 줄임말로, 원본은 두고 사본을 만든다.
- `mv`는 **move**의 줄임말로, 파일을 다른 곳으로 옮긴다. 원본은 사라지고 새 위치에만 남는다.
- `mv`는 **이동**과 **이름 바꾸기**를 같은 명령으로 한다. 목적지가 이미 있는 폴더이면 그 안으로 옮기고, 그렇지 않으면 그 이름으로 바꾼다.

| 하는 일 | 명령 | 말로 푼 설명 |
|:---:|:---:|:---:|
| 파일 복사 | `cp 원본 사본` | 원본은 그대로 두고 사본을 만든다 |
| 폴더 통째 복사 | `cp -r 폴더 사본` | 폴더와 안의 내용까지 복사한다 |
| 폴더로 옮기기 | `mv 파일 폴더/` | 파일을 그 폴더 안으로 옮긴다 |
| 이름 바꾸기 | `mv 원래 새것` | 같은 자리에서 이름만 바꾼다 |

## 2. 헷갈리기 쉬운 점

- `cp`와 `mv` 모두 **앞이 원본, 뒤가 목적지** 순서이다.
- 목적지에 같은 이름의 파일이 이미 있으면 확인 없이 덮어쓸 수 있다.
- 폴더를 복사할 때는 `-r`(recursive, 안쪽까지 차례로)이 필요하다. 없으면 오류가 난다.
- 옮기거나 복사한 뒤에는 `ls`로 결과를 확인하는 습관을 들인다.

## 3. 💻 [터미널]

**① 시작 상태**

```text
sandbox/
└── note.txt
```

**② 복사하고 폴더로 옮기기**

```bash
cp note.txt note_backup.txt   # note.txt를 note_backup.txt로 복사
mkdir backup                  # backup 폴더 만들기
mv note_backup.txt backup/    # 사본을 backup 폴더 안으로 옮기기
```

```text
sandbox/
├── backup/
│   └── note_backup.txt
└── note.txt
```

**③ 이름 바꾸기**

```bash
mv note.txt memo.txt          # note.txt의 이름을 memo.txt로 바꾸기
ls                            # 목록 확인
ls backup                     # backup 안 목록 확인
```

```text
backup  memo.txt
note_backup.txt
```

```text
sandbox/
├── backup/
│   └── note_backup.txt
└── memo.txt      ← note.txt는 이름이 바뀌어 보이지 않음
```

&nbsp;

&nbsp;

이 글은 Codeit 강의를 수강하며 학습한 내용을 바탕으로 개인적으로 정리한 것입니다. ([Codeit 공식 사이트](https://codeit.kr/))
{: .small .text-muted .text-center }
