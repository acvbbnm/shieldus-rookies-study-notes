# 01. Git 로컬 버전관리

## 한 줄 요약

Git은 "언제, 누가, 왜 바꿨는지"를 커밋 단위로 남기는 도구다. 파일을 고치고, 담을 것만 고르고(`add`), 기록한다(`commit`).

## 파일이 거치는 세 곳

| 위치 | 뜻 | 다음으로 넘기는 명령 |
|---|---|---|
| 작업 폴더 | 지금 편집 중인 실제 파일 | `git add` |
| 스테이징 영역 | 다음 커밋에 넣기로 고른 내용 | `git commit` |
| 로컬 저장소(`.git`) | 확정된 커밋 기록 | `git push` (원격으로) |

스테이징이 따로 있는 이유는 커밋을 목적별로 나누기 위해서다. 기능 추가와 오타 수정을 한꺼번에 했더라도 커밋은 두 개로 쪼갤 수 있다.

`git status`에서 보이는 상태는 네 가지다.

- Untracked: Git이 아직 모르는 새 파일
- Unmodified: 마지막 커밋과 같은 파일(목록에 나오지 않음)
- Modified: 고쳤지만 아직 `add`하지 않은 파일
- Staged: 다음 커밋에 들어갈 파일

## 커밋과 브랜치의 정체

- 커밋은 그 시점의 전체 파일 상태를 가리키고, 바로 앞 커밋(부모)의 해시도 함께 저장한다. 그래서 과거 커밋 하나를 바꾸면 그 뒤 커밋의 해시도 모두 달라진다.
- 브랜치는 폴더 복사본이 아니라 커밋 해시 하나를 적어 둔 포인터다. 직접 확인할 수 있다.

```bash
cat .git/HEAD                  # ref: refs/heads/main
wc -c .git/refs/heads/main     # 41 (해시 40자 + 줄바꿈)
```

- `HEAD`는 "지금 내가 서 있는 곳"을 가리킨다.

## 자주 쓰는 명령

```bash
git init                              # 전용 폴더 안에서만 실행
git status
git add <파일>
git commit -m "docs: README 추가"
git log --oneline --graph --all
git switch -c feature/<이름>          # 브랜치를 만들고 이동
git switch main
git merge feature/<이름>              # 합쳐질 쪽(main)에 서서 실행
```

커밋 메시지 앞에는 성격을 붙인다. `feat`(기능), `fix`(버그), `docs`(문서), `chore`(설정)가 기본이다.

## 실습: coffee-shop 저장소

### 브랜치 이름을 main으로 바꾸고 파일 스테이징하기

![브랜치 이름을 main으로 바꾸고 readme.md를 스테이징한 터미널 화면](images/01_브랜치이름_스테이징.png)

1. `git branch -M main`: 현재 브랜치 이름을 `master`에서 `main`으로 바꿨다. 프롬프트 끝의 표시도 `(main)`으로 바뀐다.
2. `git config --global init.defaultBranch main`: 앞으로 만드는 저장소는 `main`으로 시작하게 했다.
3. `code .`: 현재 폴더를 VS Code로 여는 명령을 실행했다.
4. `git status`: `readme.md`가 빨간색 Untracked로 나온다. 아직 Git이 추적하지 않는 상태다.
5. `git add readme.md` 후 다시 `git status`: 초록색 `new file`로 바뀌었다. 다음 커밋에 들어갈 준비가 된 상태이고, 커밋은 아직 하지 않았다.

## 병합과 충돌

- Fast-forward: 분기한 뒤 `main`에 새 커밋이 없으면 포인터만 앞으로 옮긴다.
- 3-way merge: 양쪽에 모두 새 커밋이 있으면 공통 조상과 양쪽 끝을 비교해 병합 커밋을 만든다.
- 충돌은 두 브랜치가 같은 부분을 다르게 고쳐서 Git이 고를 수 없다는 뜻이다. 고장이 아니다.

```text
<<<<<<< HEAD
지금 브랜치(main)의 내용
=======
들어오는 브랜치의 내용
>>>>>>> feature/...
```

해결 순서는 `git status`로 파일 확인, 마커 세 줄을 지우며 내용 정리, `git add`, `git commit`이다. 중간에 포기하려면 `git merge --abort`를 쓴다.

## 되돌리기: 어디까지 갔는지로 고른다

| 상황 | 명령 | 조심할 점 |
|---|---|---|
| 아직 커밋 전 | `git restore <파일>` | 고친 내용이 사라진다 |
| `add`만 취소 | `git restore --staged <파일>` | 파일 내용은 그대로 |
| 커밋했지만 push 전 | `git reset --soft HEAD~1` | 변경은 스테이징에 남는다 |
| 이미 push함 | `git revert <해시>` | 취소 커밋을 새로 쌓아 남의 이력을 깨지 않는다 |
| 커밋을 잃어버림 | `git reflog`로 해시 찾기 | 커밋한 적 없는 변경은 여기에도 없다 |

`git reset --hard`는 커밋하지 않은 변경까지 지우므로 마지막 수단으로 둔다.

## 올리면 안 되는 파일: .gitignore

비밀키(`.env`, `*.pem`)와 용량이 큰 폴더(`node_modules/`, `.venv/`)는 프로젝트 맨 위의 `.gitignore`에 적어 Git이 추적하지 않게 한다.

이미 커밋한 파일은 `git rm --cached .env`로 추적을 끊고, 키는 바로 폐기한 뒤 다시 발급받는다.
