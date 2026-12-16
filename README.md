# git-practice

Git 브랜치 및 Pull Request 협업 실습

# Git 협업 실습

## 실습 내용

- 브랜치 생성
- Commit
- Push
- Pull Request
- Merge
- issue 실습

1. issue 만들기
2. #숫자 확인 후 \n
   git switch 메인 으로 메인 깃으로 돌아오기 \n
   git pull --ff-only origin 으로 최신 코드 가져오기
3. 작업 브랜치 생성 \n
   git switch -c AA/00-BB \n
   AA : 작업 종류 (브랜치 유형) \n
   00 : 연결된 GitHub Issue 번호 \n
   BB : 작업 내용을 간단하게 표현한 이름 (케밥 케이스)
4. git diff : 실제 변경 내용 확인 (q로 확인 종료)
5. git add : Commit 대상으로 등록
6. git diff --cached : 등록된 변경 내용 확인 (q로 확인 종료)
7. git commit -m "type: 작업 내용 #이슈번호"
8. git push -u origin 브랜치 이름
