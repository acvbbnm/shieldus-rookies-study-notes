# 03. VS Code로 버전관리

## 한 줄 요약

VS Code의 소스 제어 화면은 Git 명령을 버튼으로 바꿔 놓은 것이다. 버튼이 어떤 명령인지 알면 문제가 생겨도 터미널에서 이어서 풀 수 있다.

## 버튼과 명령 대응

| VS Code | 명령 |
|---|---|
| 소스 제어 열기 `Ctrl+Shift+G` | `git status` |
| 파일 클릭(좌우 비교) | `git diff` |
| `+` | `git add <파일>` |
| `-` | `git restore --staged <파일>` |
| `↺` Discard Changes | `git restore <파일>` |
| 메시지 입력 후 Commit | `git commit -m` |
| 왼쪽 아래 브랜치 이름 | `git switch`, `git switch -c` |
| `Ctrl+Shift+P` > Git: Merge Branch | `git merge` |
| Sync Changes | `git pull` 후 `git push` |

파일 옆 글자는 U(추적 안 됨), M(수정됨), A(새로 추가해 스테이징됨), C(충돌)를 뜻한다.

## GUI가 특히 편한 두 가지

**부분 스테이징.** 한 파일에 목적이 다른 수정이 섞였을 때, 비교 화면에서 원하는 줄만 선택하고 우클릭해 Stage Selected Ranges를 고른다. 터미널의 `git add -p`와 같은 목적이다.

**Merge Editor.** 충돌 파일을 열고 Resolve in Merge Editor를 누르면 들어오는 내용(Incoming), 현재 내용(Current), 결과(Result)가 나뉘어 보인다. 결과를 확인하고 Complete Merge를 누른 뒤 커밋한다. 버튼이 보이지 않으면 파일 안의 Accept Current / Incoming / Both 링크로 해결해도 된다.

체크박스로 둘 다 받았다고 끝난 것은 아니다. 문법은 맞아도 뜻이 어긋날 수 있으니 결과를 읽고 커밋한다.

## 확장

- Git Graph(mhutchie): 브랜치와 병합을 그래프로 보여 준다. `git log --graph --all`의 화면판이다.
- GitHub Pull Requests(GitHub): PR 생성과 리뷰를 편집기 안에서 한다.

확장은 편집기 권한으로 실행되므로 이름이 비슷한 것을 고르지 않도록 게시자를 확인하고 설치한다.

## 터미널이 나은 때

- 화면이 없는 서버나 CI에서 일할 때
- `reflog`, `rebase`처럼 복구와 이력 정리를 할 때
- 무슨 일이 일어났는지 기록으로 남겨야 할 때

## 조심할 것

- `↺`는 커밋하지 않은 수정을 버린다. `+`와 가까이 있어 잘못 누르기 쉽다.
- Sync Changes는 받기와 올리기를 한 번에 한다. 올릴 커밋을 먼저 확인한다.

## 스스로 답해 보기

1. Sync Changes를 누르면 어떤 명령이 어떤 순서로 실행되나?
2. 한 파일의 두 수정을 커밋 두 개로 나누는 방법은?
