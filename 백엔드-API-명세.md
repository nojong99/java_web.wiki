# 백엔드 API 명세

본 문서는 Spring Boot 백엔드에서 제공하는 RESTful API 엔드포인트들을 설명합니다. 프론트엔드 개발자 및 다른 서비스 연동에 필요한 정보를 제공합니다.

## 1. 인증 및 사용자 관리

### 1.1. 사용자 회원가입
* **Endpoint**: `POST /api/auth/signup`
* **설명**: 새로운 사용자를 등록합니다.
* **Request Body (JSON)**:
    ```json
    {
      "username": "string",  // 사용자 ID (고유해야 함)
      "email": "string",     // 이메일 주소 (유효한 형식)
      "password": "string"   // 최소 8자, 영문, 숫자, 특수문자 포함
    }
    ```
* **Response Body (JSON) - Success (201 Created)**:
    ```json
    {
      "message": "User registered successfully!",
      "userId": 123
    }
    ```
* **Response Body (JSON) - Error (400 Bad Request)**:
    ```json
    {
      "message": "Username already exists or Invalid password format."
    }
    ```

### 1.2. 사용자 로그인
* **Endpoint**: `POST /api/auth/signin`
* **설명**: 등록된 사용자가 로그인하여 JWT 토큰을 발급받습니다.
* **Request Body (JSON)**:
    ```json
    {
      "username": "string",
      "password": "string"
    }
    ```
* **Response Body (JSON) - Success (200 OK)**:
    ```json
    {
      "accessToken": "eyJhbGciOiJIUzUxMi...", // JWT 토큰
      "tokenType": "Bearer"
    }
    ```
* **Response Body (JSON) - Error (401 Unauthorized)**:
    ```json
    {
      "message": "Invalid username or password."
    }
    ```

---

## 2. 상품 추천 서비스

### 2.1. 맞춤형 상품 추천 조회 (인증 필요)
* **Endpoint**: `GET /api/products/recommendations`
* **설명**: 현재 로그인한 사용자의 과거 행동 데이터를 기반으로 맞춤형 상품을 추천합니다.
* **Header**: `Authorization: Bearer [JWT_TOKEN]` (로그인 후 발급받은 토큰)
* **Query Parameters**:
    * `limit` (optional): 반환할 추천 상품의 최대 개수 (기본값: 10)
    * `category` (optional): 특정 카테고리의 상품만 추천 (예: `electronics`)
* **Response Body (JSON) - Success (200 OK)**:
    ```json
    [
      {
        "productId": 1,
        "name": "스마트폰 XYZ",
        "price": 999.99,
        "imageUrl": "[http://example.com/images/xyz.jpg](http://example.com/images/xyz.jpg)",
        "score": 0.95 // 추천 점수
      },
      {
        "productId": 2,
        "name": "무선 이어폰 ABC",
        "price": 199.99,
        "imageUrl": "[http://example.com/images/abc.jpg](http://example.com/images/abc.jpg)",
        "score": 0.88
      }
    ]
    ```
* **Response Body (JSON) - Error (403 Forbidden)**:
    ```json
    {
      "message": "Access Denied."
    }
    ```