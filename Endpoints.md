# API endpoints

## 회원

### 회원가입

```http request
POST /api/members/signup
content-type: 'application/json'
```

request body

```json
{
    "email": <email format>
    "password": 
}
```
### 로그인

```http request
POST /api/members/signin
content-type: 'application/json'
```

request body
```json
{
    "email":
    "password":
}
```

### 로그아웃

```http request
DELETE /api/members/signout
Authorization: <JWT>
```

## 상품

### 상품 상세 조회

```http request
GET /api/menus/<menu-id>
Authorization: <JWT>
```

### 상품 리스트 조회

```http request
GET /api/menus
Authorization: <JWT>
```

### 상품 등록

```http request
POST /api/menus
Authorization: <JWT>
content-type: 'application/json'
```

request body

```json
{
    "category":
    "name":
    "description":
    "is_sold": 품절 or not
    "badge":
    "items": []
    "tags": []
}
```

### 상품 삭제

```http request
DELETE /api/menus/<menu-id>
Authorization: <JWT>
```

### 상품 수정

```http request
PUT /api/menus/<menu-id>
Authorization: <JWT>
content-type: 'application/json'
```

request body

```json
{
    "category":
    "name":
    "description":
    "is_sold": 품절 or not
    "badge":
    "items": []
    "tags": []
}
```