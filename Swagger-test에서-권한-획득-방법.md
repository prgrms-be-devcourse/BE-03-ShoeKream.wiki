Swagger test를 위해서 권한 획득 방법에 대한 설명입니다.

1. 회원가입 요청
2. 로그인 요청
3. 로그인 요청에 대한 응답의 `response`의 `body`에 담긴 토큰을 복사
4. Authorize에 token 입력
-> swagger가 모든 요청의 header에 access_token을 담아 요청합니다.


# 1. 회원가입
<img width="1407" alt="스크린샷 2023-02-05 오전 1 39 21" src="https://user-images.githubusercontent.com/86050295/216779405-23276683-0bc9-49fb-92a5-22febf4773c2.png">
<img width="1410" alt="image" src="https://user-images.githubusercontent.com/86050295/216780036-90dbccd6-0232-4bea-85e6-1b1a65d647f9.png">


# 2. 로그인
<img width="1410" alt="image" src="https://user-images.githubusercontent.com/86050295/216780092-4367647d-5632-4cca-b692-5e71ab91bb6c.png">
<img width="1409" alt="image" src="https://user-images.githubusercontent.com/86050295/216780074-cdb4dc80-d7d3-4510-99f5-fb949493b72d.png">



# 3. `response`의 `body`에 담긴 토큰을 복사
<img width="1269" alt="image" src="https://user-images.githubusercontent.com/86050295/216780221-237ee5e1-cf83-4cb9-b730-75e3e53e2ff0.png">

# 4. Authorize에 token 입력
<img width="1412" alt="image" src="https://user-images.githubusercontent.com/86050295/216780733-356abeae-b439-4f9e-879f-180fa28a1978.png">

<img width="668" alt="image" src="https://user-images.githubusercontent.com/86050295/216780690-877ce562-3a36-4040-8a8a-4151eaf45db6.png">
<img width="660" alt="image" src="https://user-images.githubusercontent.com/86050295/216780699-b3c02f02-891f-4af1-bc03-e93c9070b8d0.png">
