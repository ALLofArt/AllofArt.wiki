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

중복 아이디, 닉네임 별도의 api로 체크 💡
→ URI 이름 변경 필요, POST 방식 사용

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
        - GET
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

paintings api를 화가용, 유저용 두 개로 나누기 💡

- artist_paintings
    1. URI
        - /artist_paintings
    2. method
        - GET
    3. description
        - 원하는 화가의 그림을 랜덤으로 불러옴
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"painter": ("monet")
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": ("/images/painter/monet_1.png")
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
        - 해당 유저의 그림들 불러옴 (만약 유저 페이지가 추가된다면 필요할 것으로 생각됨)
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"painter": ("31") // user_id
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": ("/images/users/31_1.png")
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
        	"imgSrc": ("monet_1.png")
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
            
    

### Boards

- boards
    1. URI
        - /boards
    2. method
        - GET
    3. description
        - 화가별 유저 그림 게시판의 그림 불러옴
        - 랜덤으로 8개 limit
    4. request
        
        ```json
        headers={
        	"type": "application/json",
        },
        params={
        	"painter": ("monet")
        }
        ```
        
    5. response
        - 200 OK
            
            ```json
            {
            	"imgSrc": [
            		("/iamges/users/31_1.png"),
            		("/iamges/users/31_2.png"),
            		...
            	],
            	"userNickname": [
            		("똥강아지"),
            		("댕댕이"),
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
            
    

### 논의 완료된 부분

- 결과 창에서 보여주는 화가 그림은 랜덤
- board에서 (user painting) 페이지에서 유사도 혹은 좋아요 순으로 그림 보여줌

### 논의 필요한 부분

- 화가들 그림 경로가 DB에 들어갈 필요가 있을까?
    - 현재 생각 → /statics/images/painter 폴더 안에 "화가이름_작품번호.png"와 같은 형태로 저장하고 나중에 화가 작품 랜덤으로 불러올 시 python 랜덤 모듈 사용해서 작품 번호만 랜덤으로 추출하여 img url을 보내주려고 함

# DB

[ERD 링크](https://drive.google.com/file/d/1gEhOnPYwUy3AHplGdF6zql8uF2Xiy743/view?usp=sharing)

---

1. user
    
    ```
    user table
    - id         (int, pk)
    - email      (varchar(32), not null, unique)
    - pw         (varchar(64), not null)
    - nickname   (varchar(32), not null, unique)
    ```
    
2. painting 모든 그림이 갖는 공통적 특성
    
    ```
    painting table
    - id         (int, pk)
    - user_id    (int, fk, not null)          // user table의 id
    - artist_id (int, fk, not null)           // artist table의 id
    - img_url    (varchar(64), not null)      // 이미지 저장 경로
    - like       (int, default=0)             // 좋아요
    - created_at (date, not null)             // 
    - group      (int, fk, not null)          // 
    ```
    
3. style
    
    ```
    painting table
    - id          (int, pk)
    - painting_id (int, fk, not null)          // painting table 참조
    - artist_1    (int, fk, not null)
    - artist_2    (int, fk, not null)
    - artist_3    (int, fk, not null)
    - artist_4    (int, fk, not null)
    - artist_5    (int, fk, not null)
    - score_1     (float,  not null)
    - score_2     (float, fk, not null)
    - score_3     (float, fk, not null)
    - score_4     (float, fk, not null)
    - score_5     (float, fk, not null)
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
    
6. group
    
    ```
    - id  (int, pk)
    - name (varchar(32), not null)
    ```