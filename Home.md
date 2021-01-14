# ✔ BASE URL 
###  `http://momodiary.ga`
<br>

# 🧾 API 명세서 
### 🔗 [[Swagger] MoMo API docs](https://momodiary.ga/docs/#/)
<br>

# 📊 API 진척도 & 뷰

* **[이전 API 진척도 (21.01.06)](이전-API-진척도)** <br/>
* **👇 현재 API 진척도**

| 기능                                                                                                               | URL                  | 메소드            | 구현여부      | 담당자      |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------| ---------------- | ---------------- | ---------------- | 
| [이메일 중복확인](이메일중복확인)  | /users/signup        | GET |O| 채원|
| [회원가입](회원가입)                                                                                               | /users/signup        | POST            |O| 채원|
| [로그인](로그인)                                                                                                   | /users/signin        | POST            |O| 채원|
| [소셜로그인 - 애플](소셜로그인-애플)                                                                                                   | /users/signin/social | POST            | | 채원|
| [소셜로그인 - 카카오/구글](소셜로그인)                                                                                                   | /users/signin/social | POST            |O| 채원|
| [회원 전체조회](회원전체조회)                                                                                       | /users               | GET             |O| 영현|
| [회원 조회](회원조회)                                                                                               | /users/:id           | GET             |O| 영현|
| [회원 탈퇴](회원탈퇴)                                                                                               | /users/:id           | DELETE          |O| 영현|
| [알람 변경](알람변경)                                                                                               | /users/:id/alarm     | PUT             |O| 영현|
| [비밀번호 변경](비밀번호변경)                                                                                       | /users/:id/password  | PUT             |O| 영현|
| [비밀번호 확인](비밀번호확인)                                                                                       | /users/:id/password  | POST            |O| 영현|
| [비밀번호 찾기](비밀번호찾기)                                                                                       | /users/password/temp | POST            |O| 채원|
| [일기 생성](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EA%B9%8A%EC%9D%B4%EC%A1%B0%ED%9A%8C)| /diaries  | POST            |O| 영우|
| [일기 전체 조회 및 깊이 / 필터별 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%ED%95%84%ED%84%B0-%EC%A1%B0%ED%9A%8C)| /diaries  | GET            |O| 영우|
| [일기통계 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%ED%86%B5%EA%B3%84-%EC%A1%B0%ED%9A%8C)| /diaries/statistics  | GET            |O| 영우|
| [일기 작성이 안된 가장 최근 날짜조회](일기-작성이-안된-가장-최근-날짜-조회)| /diaries/recent  | GET            |O| 영우|
| [일기 조회](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EC%A1%B0%ED%9A%8C)| /diaries/:id  | GET            |O| 영우|
| [일기 수정](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EA%B9%8A%EC%9D%B4%EC%A1%B0%ED%9A%8C)| /diaries/:id  | PUT            |O| 영우|
| [다이어리 삭제](https://github.com/Team-MoMo/MoMo-Server/wiki/%EB%8B%A4%EC%9D%B4%EC%96%B4%EB%A6%AC-%EC%82%AD%EC%A0%9C)| /diaries/:id  | DELETE            |O| 영우|
| [문장 등록](문장등록)                                                                                                | /sentences  | POST            |O| 영현|
| [문장 조회](문장조회)                                                                                                | /sentences  | GET            |O| 영현|
| [온보딩 문장 조회](온보딩문장조회)                                                                                                | /sentences/onboarding  | GET            |O| 영현|
| [감정 조회](감정조회)                                                                                                | /emotions   | GET            |O| 영현|

<br>

