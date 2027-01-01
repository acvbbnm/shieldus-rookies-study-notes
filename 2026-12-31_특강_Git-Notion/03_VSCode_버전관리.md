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

## 확장

- Git Graph(mhutchie): 브랜치와 병합을 그래프로 보여 준다. `git log --graph --all`의 화면판이다.
- GitHub Pull Requests(GitHub): PR 생성과 리뷰를 편집기 안에서 한다.

## 터미널이 나은 때

- 화면이 없는 서버나 CI에서 일할 때
- `reflog`, `rebase`처럼 복구와 이력 정리를 할 때
- 무슨 일이 일어났는지 기록으로 남겨야 할 때

## 조심할 것

- `↺`는 커밋하지 않은 수정을 버린다. `+`와 가까이 있어 잘못 누르기 쉽다.
- Sync Changes는 받기와 올리기를 한 번에 한다. 올릴 커밋을 먼저 확인한다.

## 실습: coffee-shop 저장소

### 스테이징하고 커밋하기

![coffee-menu.md를 스테이징하고 커밋 메시지를 입력한 소스 제어 화면](images/03_스테이징_커밋메시지.png)

`coffee-menu.md`가 Staged Changes에 `A`(새로 추가)로 올라가 있다. 메시지를 적고 Commit을 누르면 `git commit -m`과 같다.

![커밋한 뒤 그래프에 새 커밋이 보이는 소스 제어 화면](images/03_커밋후_그래프.png)

커밋하면 변경 목록이 비고, 아래 Graph에 새 커밋이 쌓이며 `main` 표시가 그 커밋으로 옮겨 간다. 아직 원격에 올리지 않은 브랜치라 버튼이 Publish Branch로 바뀌었다.

### 충돌 해결하기

![coffee-menu.md의 충돌 표시를 편집기에서 연 화면](images/03_충돌_편집기.png)

1. 충돌한 파일은 Merge Changes에 `!`로 표시된다.
2. 초록색은 현재 브랜치(`main`)의 카페라떼, 파란색은 들어오는 브랜치(`feature/coffee-menu`)의 아메리카노다.
3. 위쪽 링크로 Current, Incoming, Both 중에서 고르거나 오른쪽 아래 Resolve in Merge Editor를 누른다.

![충돌을 해결하고 병합 커밋까지 만든 화면](images/03_충돌해결_그래프.png)

두 메뉴를 모두 남기고 마커를 지운 뒤 커밋했다. Graph에서 갈라졌던 선이 `Merge branch 'feature/coffee-menu'` 커밋에서 다시 만난다.
