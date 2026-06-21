# 개요
V-ARCHIVE에 저장된 유저별 티어 정보를 버튼 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## 📌 닉네임으로 조회
### GET /api/v2/archive/{nickname}/tier/{button}
### 인증
없음
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## 📌 Open API 조회토큰으로 조회
### GET /api/v2/open-token/archive/tier/{button}
### 인증
`Authorization` 헤더에 Open API 조회토큰 입력
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
| Authorization | Y | Open API 조회토큰 |

## params
- nickname : 유저닉네임
- button : one of [4, 5, 6, 8]

## cURL 예제 (닉네임으로 조회)
```
curl --location --request GET 'https://v-archive.net/api/v2/archive/DEV/tier/6' --header 'Content-Type: application/json'
```

## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```json
{
  "success": true,
  "userNo": 1,
  "top50sum": 8242.1726,
  "tierPoint": 8672.3196,
  "tier": {
    "rating": 8600,
    "name": "Platinum II",
    "code": "PT"
  },
  "next": {
    "rating": 8800,
    "name": "Platinum I",
    "code": "PT"
  }
}
```

| 필드 | 타입 | 설명 |
|-|-|-|
| success | bool | API 성공 여부 |
| userNo | number | 유저번호(불변값) |
| nickname | string | 유저닉네임(가변값) |
| top50sum | number | 티어 TOP50 포인트 합계 |
| tierPoint| number | 티어 환산 포인트 |
| tier| object| 현재 티어 정보 |
| next| object | 다음 티어 정보 |

- 티어 목록 조회 https://v-archive.net/db/tiers.json

### 실패 - 닉네임 찾지 못함 (errorCode: 101)
#### 404 Not Found
```
{
    "success": false,
    "errorCode": 101,
    "message": "{nickname} 찾을 수 없음"
}
```
### 실패 - 유저의 티어 정보 없음 (errorCode: 111)
#### 404 Not Found
```
{
    "success": false,
    "errorCode": 111,
    "message": "{button}버튼 티어 정보 없음"
}
```
### 실패 - 입력값 오류 (errorCode: 900)
#### 400 Bad Request
```
{
    "success": false,
    "errorCode": 900,
    "message": "버튼 찾을 수 없음"
}
```
### 서버 오류 (errorCode: 999)
#### 500 Inernal Server Error
```
{
    "errorCode": 999,
    "message": "오류 내용"
}
```