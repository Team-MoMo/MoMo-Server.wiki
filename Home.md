# API 명세서

### 🎈 BASE URL : `http://3.36.79.14`
<br/>

### 📊 API 진척도


| 기능                                                                                                               | URL                  | 메소드            | 구현여부      | 담당자      |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------| ---------------- | ---------------- | ---------------- | 
| [이메일 중복확인](이메일 중복확인)                                                                                               | /users/signin        | GET
| [회원가입](회원가입)                                                                                               | /users/signin        | POST            |O| 채원|
| [로그인](로그인)                                                                                                   | /users/signup        | POST            |O| 채원|
| [애플 로그인](로그인)                                                                                                   | /users/signup/apple  | POST            | | 채원|
| [구글 로그인](로그인)                                                                                                   | /users/signup/social | POST            |O| 채원|
| [카카오 로그인](로그인)                                                                                                   | /users/signup/social | POST            |O| 채원|
| [회원전체조회](회원전체조회)                                                                                       | /users               | GET             |O| 영현|
| [회원조회](회원조회)                                                                                               | /users/:id           | GET             |O| 영현|
| [알람변경](알람변경)                                                                                               | /users/:id/alarm     | PUT             |O| 영현|
| [비밀번호변경](비밀번호변경)                                                                                       | /users/:id/password  | PUT             |O| 영현|
| [회원탈퇴](회원탈퇴)                                                                                               | /users/:id           | DELETE          |O| 영현|
| [비밀번호확인](비밀번호확인)                                                                                       | /users/:id/password  | POST            |O| 영현|
| [비밀번호찾기](비밀번호찾기)                                                                                       | /users/password/temp | POST            |O| 채원|
| [다이어리 깊이 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EA%B9%8A%EC%9D%B4%EC%A1%B0%ED%9A%8C)| /diaries  | GET            |O| 영우|
| [다이어리 필터 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%ED%95%84%ED%84%B0-%EC%A1%B0%ED%9A%8C)| /diaries  | GET            |O| 영우|
| [다이어리 통계 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%ED%86%B5%EA%B3%84-%EC%A1%B0%ED%9A%8C)| /diaries/statistics  | GET            |O| 영우|
| [다이어리 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EC%A1%B0%ED%9A%8C)| /diaries/:id  | GET            | | 영우|
| [최근 다이어리 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EA%B9%8A%EC%9D%B4%EC%A1%B0%ED%9A%8C)| /diaries/recent  
| [다이어리 추가](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EA%B9%8A%EC%9D%B4%EC%A1%B0%ED%9A%8C)| /diaries  | POST            | | 영우|
| [다이어리 수정](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EC%88%98%EC%A0%95)| /diaries/:id  | PUT            | | 영우|
| [다이어리 삭제](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EC%82%AD%EC%A0%9C)| /diaries/:id  | DELETE            | | 영우|
| [문장 조회](문장조회)                                                                                                | /sentences  | GET            |O| 영현|
| [감정 조회](감정조회)                                                                                                | /emotions   | GET            |O| 영현|