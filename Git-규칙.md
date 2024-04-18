# 규칙
- commit은 되도록이면, 기능 단위로 세분화하여서 짧게 사용하고 pull request 머지 시킨다.
- pull request 는 가능한 '2명' 이상의 review 후 merge 가 가능하다. 이때는 review 후 브랜치를 삭제한다.
- 그러나 부득이 바쁜 경우, 혹은 해당 구현 사항이 당장 필요하여 부득이 origin 브랜치에 merge가 되어야
하는 경우 강제 merge 후 브랜치를 **삭제하지 않는다**. review 시간에 이 내용에 대해 반드시 review 후 해당 pull request 를 삭제한다.
# commit의 타입
- FEAT: 기능을 추가 또는 수정
- ENV: 개발 환경을 추가 또는 수정 및 빌드시 필요한 환경 변수를 담고 있는 .config 파일 포함
- FIX: 버그를 해결
- DOCS: 문서를 수정 ([[[README.md](http://readme.md/)](http://readme.md/)](http://readme.md/) 변경r)
- REFACT: 코드를 리팩토링, 기능은 같고 코드가 변경
- TEST: 테스트 코드를 추가 또는 수정
- MERGE: 풀 리퀘스트 머지할 경우
- CHORE: 단순오타
- ADD: makefile 및 cmakefile.txt와 같은 빌드에 필요한 파일