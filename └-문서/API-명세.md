POSTMAN 문서로 옮길 예정입니다.

# API

### 공통 사항

- uri prefix: /api
- response 500 INTERNAL_SERVER_ERROR
- res, req의 괄호 안의 값은 예시 값임

### Login

access, refresh 토큰 사용 💡

- login
    1. URI
        - /login
    2. method
        - POST
    3. description
        - 유저 로그인 → access, refresh 토큰 생성
        - remember me 체크 유무에 따른 변경 사항
            - 체크 시 refresh token을 LocalStorage에 저장, access token을 SessionStorage에 저장
                
                → SessionStorage는 창을 닫을 시 소멸되나 LocalStorage는 사라지지 않음
                
            - 체크하지 않을 시 두 개의 토큰을 모두 SessionStorage에 저장
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        data={
        	"email": ("asdf@gmail.com"),
        	"pw": ("asdf1234")
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"access-token": ("asdfghjklqwertyuiop..."),
            	"refresh-token": ("asdfghjklqwertyuiop...")
            }
            ```
            
        - 401 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
    

### Register

- register
    1. URI
        - /register
    2. method
        - POST
    3. description
        - 유저 회원가입
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        data={
        	"email": ("asdf@gmail.com"),
        	"pw": ("asdf1234"),
        	"nickname": ("똥강아지")
        }
        ```
        
    5. response
        - 201 OK
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
- users
    1. URI
        - /users
    2. method
        - POST
    3. description
        - 유저 아이디 혹은 닉네임 중복 확인
    4. request
        
        ```json
        // 1. email 중복 확인
        headers={
        	"type": "application/json",
        },
        params={
        	"email": ("asdf@gmail.com")
        }
        
        // 2. nickname 중복 확인
        headers={
        	"type": "application/json",
        },
        params={
        	"nickname": ("똥강아지")
        }
        ```
        
    5. response
        - 200 OK
        - 409 DUPLICATE_ID
            
            ```json
            {
            	"msg": "DUPLICATE_ID"
            }
            ```
            

### Paintings

DB에 저장되어있는 유저 그림, 화가 그림 💡

- artist_paintings
    1. URI
        - /artist_paintings
    2. method
        - GET
    3. description
        - 원하는 화가의 그림을 랜덤으로 불러옴
        - "painter": 3 → 화가 id 3의 작품 랜덤 1개
        - "painter": 9999 → 모든 화가의 작품 중 랜덤 1개
    4. request
        
        ```json
        // GET
        headers={
        	"type": "application/json",
        },
        params={
        	"artist": 1
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": "/images/artist/3_1.png"
            }
            ```
            
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
    
- user_paintings
    1. URI
        - /user_paintings
    2. method
        - GET
    3. description
        - 해당 유저의 그림들 모든 url을 불러옴
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"user_id": 31
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": [
            			"/images/users/31_1.png",
            			"/images/users/31_2.png",
            			"/images/users/31_3.png",
            			...
            						]
            }
            ```
            
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
    

### Images

- images
    1. URI
        - /images
    2. method
        - GET
    3. description
        - 이미지 url을 사용하여 서버에 저장된 static 이미지를 불러옴
        - <img src=`/api/image?imgSrc=${imgSrc}` onError="..."/> 와 같은 형식으로 사용
    4. request
        
        ```json
        params={
        	"imgSrc": ("32_1.png")
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            img file data
            ```
            
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
    

### transfer

- transfer
    1. URI
        - /transfer
    2. method
        - POST
    3. description
        - 유저에게 보여지고 있는 [화가의 이미지](https://www.notion.so/V2-API-DB-b9a193761ec447259a068f370adb519f)와 유저가 업로드한 이미지를 섞어 저장하고, 저장된 image경로 return
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"content_image": "<string($binary)>"
        	"style_image": "<string($binary)>"
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": ("/images/user/1_1.png")
            }
            
            ```
            
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            

### style

- style
    1. URI
        - /style
    2. method
        - POST(프라이빗한 사진일 수도 있으니까?)
    3. description
        - 내가 그린 그림을 유저
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"image": "<string($binary)>"
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
                "Albrecht_Du_rer": 0.5412,
                "Alfred_Sisley": 0.1234,
                "Amedeo_Modigliani": 0.04,
                "Andrei_Rublev": 0.0001,
                "Andy_Warhol": 0.0024
            }
            ```
            
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```
            
    

### !Boards(메인페이지)

- boards
    1. URI
        - /boards
    2. method
        - GET
    3. description
        - 화가별 유저 그림 게시판의 랜덤그림 불러옴
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        }
        ```
        
    5. response
        - 200 OK
        - 403 INVALID_DATA
            
            ```json
            {
            	"msg": "INVALID_DATA"
            }
            ```

# DB

[ERD 링크](https://drive.google.com/file/d/1gEhOnPYwUy3AHplGdF6zql8uF2Xiy743/view?usp=sharing)

---

1. user (유저 정보 테이블)
    
    ```
    user table
    - id           (int, pk)
    - email        (varchar(32), not null, unique)
    - pw           (varchar(64), not null)
    - nickname     (varchar(32), not null, unique)
    - painting_num (int, not null, default=0)      // 현재 유저가 가진 그림의 개수(연산량을 줄이기 위해)
    ```
    
2. painting (모든 그림이 갖는 공통적 특성)
    
    ```
    painting table
    - id         (int, pk)
    - user_id    (int, fk, not null)          // user table의 id
    - artist_id (int, fk, not null)           // artist table의 id
    - img_url    (varchar(64), not null)      // 이미지 저장 경로
    - like_cnt       (int, default=0)             // 좋아요 개수
    - created_at (date, not null)             // 생성일
    - group      (int, fk, not null)          // 유저가 어떤 기능(화풍분석? style-transfer?)을 사용한 결과물인지 기록
    ```
    
3. style
    
    ```
    style table
    - id          (int, pk)
    - painting_id (int, fk, not null)          // painting table 참조
    - artists_id    (int, fk, not null)        // 유사도 상위 5명의 id를 "_"로 join하여 저장
    - score_1     (float,  not null)           // 가장 높은 점수
    - score_2     (float, fk, not null)        // 2번째로 높은 점수
    - score_3     (float, fk, not null)        // 3번째..
    - score_4     (float, fk, not null)        // 4번째..
    - score_5     (float, fk, not null)        // 5번째..
    ```
    
4. artist
    
    ```
    artist table
    - id         (int, pk)
    - name       (varchar(32), not null, unique)
    - genre      (varchar(64))
    - years      (varchar(64))
    - nation     (varchar(64))
    - desc       (varchar(256))
    ```
    
5. artwork
    
    ```
    - id  (int, pk)
    - artist_id (int, fk, not null)
    - title (varchar(32))
    - created_at (date)
    - img_url (varchar(64), not null)

    ```
    
6. painting_clf

|id| name|
|--|----|
|1|화풍분석|
|2|화풍전환|

    ```
    - id  (int, pk)
    - name (varchar(32), not null)
    ```