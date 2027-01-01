# 02. GitHub 협업

## 한 줄 요약

Git은 내 PC에서 도는 버전관리 도구이고, GitHub는 그 저장소를 올려 두고 함께 검토하는 서비스다. `commit`은 내 PC에만 남고, `push`해야 GitHub에 올라간다.

## 원격 저장소 연결

```bash
git remote add origin https://github.com/<계정>/<저장소>.git
git remote -v
git push -u origin main     # -u: 다음부터 git push만 쳐도 됨
```

- `origin`은 예약어가 아니라 관례로 붙이는 별명이다.
- 로컬에 이미 커밋이 있으면 GitHub 저장소는 README 없이 빈 상태로 만든다. 양쪽에 서로 다른 첫 커밋이 있으면 push가 거절된다.

## 받아오는 명령 구분

| 명령 | 하는 일 | 내 작업 파일이 바뀌나 |
|---|---|---|
| `git clone` | 저장소를 이력까지 처음 복제 | 새 폴더가 생김 |
| `git fetch` | 원격에 새 커밋이 있는지 가져와 확인 | 안 바뀜 |
| `git pull` | `fetch`한 뒤 현재 브랜치에 병합 | 바뀜 |

## 브랜치로 일하는 순서

1. `git switch main` 후 `git pull`로 최신 상태를 맞춘다.
2. `git switch -c feature/<기능>`으로 브랜치를 딴다.
3. 커밋하고 `git push -u origin feature/<기능>`으로 올린다.
4. Pull Request를 연다. 방향은 `base: main`, `compare: feature/<기능>`이다.
5. 리뷰를 반영해 다시 push하면 열린 PR에 자동으로 추가된다.
6. 병합한 뒤 브랜치를 지우고, 로컬 `main`에서 다시 `git pull`한다.

`main`에 직접 커밋하지 않고 한 브랜치를 한 사람이 맡으면 충돌이 크게 줄어든다.

## PR 본문에 쓸 것

- 왜 바꿨나: 배경과 목적
- 무엇을 바꿨나: 파일이나 기능 단위의 변경 목록
- 어떻게 확인했나: 돌려 본 방법과 결과

리뷰는 사람이 아니라 코드에 대해 쓴다. "왜 이렇게 했나요?"보다 "이 이름을 이렇게 바꾸면 의도가 더 잘 보일 것 같다"가 낫다.

## 협업 방식 두 가지

| | Collaborator | Fork |
|---|---|---|
| 저장소 | 하나를 같이 씀 | 원본을 내 계정으로 복제 |
| 쓰기 권한 | 초대받아야 함 | 원본 권한이 없어도 됨 |
| 어울리는 곳 | 팀 프로젝트 | 오픈소스 기여 |
| PR 방향 | 같은 저장소 안 | 내 저장소에서 원본으로 |

## 막혔을 때

- `rejected (fetch first)`: 원격에 내가 받지 않은 커밋이 있다. `git pull`로 합친 뒤 다시 push한다.
- `403 Permission denied`: 초대를 수락했는지 먼저 보고, 그다음 다른 계정으로 로그인되어 있지 않은지 본다. Windows는 자격 증명 관리자의 `git:https://github.com` 항목이나 `gh auth status`로 확인한다.

## 실습: coffee-shop 저장소

### 원격 저장소를 연결하고 첫 push 하기

![원격 저장소를 연결하고 main을 push한 터미널 화면](images/02_첫push.png)

1. `git remote add origin <주소>`: GitHub 저장소를 `origin`이라는 이름으로 연결했다.
2. `git branch -M main`: 브랜치 이름을 `main`으로 맞췄다.
3. `git push -u origin main`: 로컬 커밋을 올렸다. `[new branch] main -> main`은 원격에 `main`이 새로 생겼다는 뜻이다.
4. 마지막 줄의 `set up to track 'origin/main'`은 `-u`의 결과다. 다음부터는 `git push`만 쳐도 된다.

### 팀 저장소 clone 하기

![팀 저장소를 clone하고 파일을 확인한 터미널 화면](images/02_clone.png)

1. `team_proj` 폴더로 들어가 `git clone <주소>`를 실행했다. 저장소 이름과 같은 `coffee-shop` 폴더가 생긴다.
2. `cd coffee-shop/`: 저장소 안으로 들어가면 프롬프트에 `(main)`이 붙는다.
3. `ls -al`: 숨김 폴더 `.git`이 보인다. 파일뿐 아니라 이력도 함께 받았다.
