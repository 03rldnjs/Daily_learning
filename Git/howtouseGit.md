Windows 11을 기준으로 설명합니다.

# 내 컴퓨터의 폴더와 GitHub 저장소를 연결하여 변경 내용 자동 적용하는 법

1. Git 설치
- [https://git-scm.com]에서 다운로드하여 Git 설치
- 설치 중 나오는 옵션은 모두 기본값으로 Next를 눌러 진행해도 됨
- 설치가 끝나면 Git Bash 실행
- 검은 터미널 창이 열림
- 해당 창에 `git --version` 입력 -> 버전 번호가 나오면 성공

2. 내 이름과 이메일 등록(최초 1회)
- commit에 "누가 했는지"가 기록되믜로 먼저 등록
- `git config --global user.name "your-githubname"`
- `git config --global user.email "your-email@example.com"`
- 이메일은 GitHub 계정에 등록한 주소로 등록
- 개인 이메일을 공개 기록에 남기고 싶지 않은 경우 GitHub의 Setting -> Emails에서 "Keep my email addresses private"를 켜고, 거기에 표시되는 주소를 대신 넣으면 됨

3. 저장소 복제(clone)
-  GitHub 저장소를 컴퓨터에 새로 받아 둘 곳을 선정(OneDrive 밖에 두는 것 권장, 동기화 충돌이 일어날 수 있음)
-  해당 위치(폴더) 안으로 들어가서 빈 공간에 마우스 오른쪽 버튼 클릭 -> Git Bash Here 선택(Windows 11의 경우 '더 많은 옵션 표시'를 눌러야 보일 수 있음)
-  열린 검은 터미널 창에서 pwd를 입력해 위치 확인(지정한 위치와 일치하면 성공)
-  `git clone https://github.com/your-github-name/folder-name.git` 입력

4. 파일을 폴더에 넣기
- 만들어진 폴더를 파일 탐색기로 오픈
- 그 안에 새로 폴더 만들기(ex. site, file, docs, folder 등)
- 해당 폴더에 파일 그대로 복사

5. 변경 내용 확인
- `git status` 입력 -> 빨간 글씨로 폴더이름이 나타나고 `Untracked files`라고 나오면 정상
- 아직 Git이 이 파일들을 모른다는 의미

6. 올릴 파일 담기
- `git add folder-name` 입력
- 이후 다시 `git status`를 입력하면 초록 글씨가 보임. commit 대기 상태라는 의미

7. 기록 확정
- `git commit -m "이번 변경에 대한 설명"`

8. GitHub로 올리기(push)
- `git push` 입력
- 처음인 경우 로그인 창이 뜰 수 있음. 사용하고 있는 GitHub 계정으로 로그인하면 됨
- 완료되면 터미널에 올라간 파일의 개수와 main -> main이 표시됨

9. 확인
- 브라우저에서 저장소를 새로고침하여 파일이 올라갔는지, 커밋 수가 늘었는지 확인

앞으로 수정할 때의 기본 루틴
`git status`
`git add site`
`git commit -m "무엇을 바꿨는지 짧게"`
`git push`
