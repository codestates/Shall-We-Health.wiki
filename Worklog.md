# Worklog


<details>
<summary>김소현 [ Back-End ]</summary>
<div markdown="1">
   
- Position : Back-End
- Stack: node.js, express, jwt, pm2, sequelize, mysql2, socket.io, RDS, EC2, ELB, Route53, Cloudfront, cm, S3, Codedeploy, Codepipeline
- Contributions
  - API 작성
  - Pagination 구현 
  - 회원가입  
    - 이메일 및 닉네임 중복확인 
    - crypto를 이용해 비밀번호를 암호화한 후 데이터베이스에 저장해 가입 구현 
  - 로그인 
    - jwt 토큰기반 로그인 구현 
    - 비밀번호 해싱 후 db 비밀번호와 비교해 로그인 구현  
    - 이메일 인증을 거쳐 비밀번호 변경 구현 
  - Auth 
    - 쿠키에 담긴 jwt 액세스토큰을 복호화해 유저정보가 데이터베이스에 존재하는지 확인해, 존재하면 로그인한 유저로 판단
  - 로그아웃 
    - 쿠키에 저장된 jwt 액세스토큰 삭제 
  - 파트너 구하기 
    - 시간, 장소, 등 선택한 내용과 메시지를 db의 post테이블에 레코드 생성 
  - 마이페이지 
    - 데이터베이스에서 유저가 신청, 업로드한 게시물과 관련된 레코드 조회  
    - 닉네임 변경시 중복확인  
    - 비밀번호 변경 구현  
    - 회원탈퇴 구현 
  - 게시판 
    - 필터링 조건(날짜, 지역, 신청가능 여부, 검색어)에 따른 데이터 조회 기능구현
  - 게시글  
    - 신청하기, 채팅 취소 버튼 클릭에 따른 데이터베이스 레코드 업데이트 
    - socket.io를 사용해 실시간 채팅기능 구현 
  - 관리자 
    - 관리자 페이지에서 유저, 게시물, 신고게시물 조회 및 삭제 구현 
  - 배포 
    - CodeBuild/ CodeDeploy/ CodePipeline을 통한 배포자동화
    - 도메인 구매 및 인증서 발급
    - 서버 HTTPS 배포
</div>
</details>


<details>
<summary>문선영[ Front-End ]</summary>
<div markdown="1">       

- Position : Front-End
- Stack: axios, nodemailer, socket.io , react, jwt
- Contributions
  - SignUp
    - nodemailer를 이용 한 이메일 인증 회원가입 기능구현 (server/client)
    - nodemailer를 이용 한 이메일 인증 비밀번호 찾기 기능 구현 (server/client)
  - Login
    - OAtuh 카카오 로그인 기능 구현
    - OAtuh 네이버 로그인 기능 구현
    - 일반유저 로그인 기능 구현
  - Chat
    - Socket.io를 이용한 실시간 채팅 기능 구현
</div>
</details>


<details>
<summary>임유빈 [ Front-End ]</summary>
<div markdown="1">   
    
- Position : Front-End
- Stack: react, redux, axios, kakaoMap
- Contributions
  - Home
    - 서비스 이용방법 및 소개 
    - 기획의도 
  - FindPartner
    - 운동파트너 모집하기
    - 선택 옵션들로 이루어진 페이지
  - View
    - FindPartner 에서  선택한 요소들을 한눈에 볼 수 있는 페이지
    - 신청자가 실질적으로 신청버튼을 누르는 페이지
  
  - 배포
    - CodeBuild/ CodeDeploy/ CodePipeline을 통한 배포자동화

</div>
</details>


<details>
<summary>안광의[ Full Stack ]</summary>
<div markdown="1">       

- Position : Full Stack
- Stack: react, redux, node.js, sequelize, mysql, axios
- Contributions
  - 네비게이션 바 구현
  - 매칭 게시판 구현(클라이언트)
    - 날짜, 지역, 신청가능여부 필터링 기능
    - 헬스장 상호명 검색
    - 매칭 리스트 조회 및 마감/신청가능 여부 표시
  - 관리자 페이지 구현(클라이언트)
    - 유저 관리 페이지 조회/삭제 및 검색 필터링
    - 매칭 관리 페이지 조회/삭제 및 검색 필터링
    - 신고 내역 페이지 조회 및 신고 내용 확인
  - 마이페이지 구현(클라이언트)
    - 활동로그 조회 기능
    - 유저 신고 및 추천 기능
    - 내정보(닉네임, 비밀번호) 수정 기능
    - 회원 탈퇴 기능
  - 네이버 소셜 로그인 구현(서버)
  - 라이트/다크모드 구현
</div>
</details>