## 🫂 Git Convention

커밋 유형 | 의미
-- | --
feat✨ | 새로운 기능 추가
fix🐛 | 버그 수정
docs📝 | 문서 수정
style🎨 | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
refactor♻️ | 코드 리팩토링
test✅ | 테스트 코드, 리팩토링 테스트 코드 추가
chore➕ | 의존성 추가
chore➖ | 의존성 삭제
chore⚙️ | 데브옵스 관련 설정, 스프링 설정
comment💡 | 필요한 주석 추가 및 변경
rename🚚 | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove🔥 | 파일을 삭제하는 작업만 수행한 경우
hotfix🚑 | 급하게 치명적인 버그를 고쳐야 하는 경우
improve⚡️ | 성능 개선
ci👷 | CI 빌드 시스템 추가
ci💚 | CI 빌드 시스템 수정
config🙈 | .gitignore 추가 / 수정
schema🗃️ | DB 형상관리

> 커밋 메시지 작성 예시 : `[feat✨] 로그인 기능 추가(#{지라티켓번호})`

## 📌Git branch strategy

- `master` : 프로덕션 브랜치
- `dev` : 로컬 개발 브랜치
- `feat/#{지라 스토리 티켓번호}/user` : 기능 추가 브랜치
- `refactor/#{지라 스토리 티켓번호}/user` : 리팩토링 브랜치
- `hotfix/#{지라 스토리 티켓번호}/user` : 버그 수정 브랜치

## 📌ISSUE_TEMPLATES와 PULL_REQUEST_TEMPLATES 도입

- 작업 진행 전 ISSUE를 먼저 등록해 팀원 진행 정도를 파악합니다.
- 정해진 양식에 맞춰 ISSUE와 PR을 작성하고 팀원 간의 코드 리뷰를 진행합니다.

## 📌Convention Reference

- [Google Convention](https://google.github.io/styleguide/javaguide.html)