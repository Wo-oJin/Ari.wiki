# 필요한 API 목록 정리

## 인증 관련 : /auth/**</br>
### 회원가입
* User 회원 가입 요청: POST /signup-user
* Owner 회원 가입 요청: POST /signup-owner
* Owner 가입코드 인증: POST /signup-code
* 이메일 인증코드 전송: POST /email
* 이메일 인증코드 검증: POST /email-auth

### 로그인/로그아웃
* 로그인 요청: POST /login
* jwt 토큰 reisuue 요청: POST /reissue
* 로그아웃 요청: POST /logout
* 비밀번호 변경: POST /change-password

## 마이 페이지:
* 



## 메인 화면 : /map/**
* 가게 기본 정보 조회 : GET /map/store
* 가게 상세 정보 조회 : GET /map/store/{store_id}


## 게시판 : /board/**
* 게시판 목록 조회 : GET /board/list
* 게시판 키워드 조회: GET /board/list?keyword="abc"
* 글 상세 조회: GET /board/list/{article_id}
* 글 작성/수정 : POST /board/write
* 글 삭제 : DELETE /board/delete/{article_id}


