## git commit convention

- 제목 : [커밋 타입]  제목

  - ex. feat: 로그인 기능 추가

- 내용 : - 내용 설명

  - ex. - 로그인 기능 추가했음

  - PR 후 Squash and merge 시 새로운 커밋 생성

    - PR의 제목 => 여러 개 commit이 병합되어 새로 생성된 commit message의 제목

    - commit message의 제목 =>  PR된 commit의 내용이 되므로 최대한 자세히 작성하기

      - PR 제목 = 지라의 이슈 이름

        - ex. BCW-2 백엔드 환경 설정

 

## git branch convention

- 에픽 이름 : 한글 명사형

  - ex. 개발환경 설정

- 이슈 이름 : 한글 명사형

  - ex. [BE] 백엔드 환경 설정

- 브랜치 이름 : feature/[issueid]-[be or fe]-기능 또는 페이지 (영어로)

  - ex. feature/BCW-1-be-login-api



## 코딩 규칙

- 클래스명

  - 파스칼케이스

    - ex. RequestDto

- 변수명

  - 카멜케이스 (줄임말X)

    - ex. loginButton

- 메소드명

  - 카멜케이스 (줄임말X)

    - ex. loginById