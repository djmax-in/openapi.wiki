# 개요
V-ARCHIVE에 저장된 유저별 DJ CLASS를 버튼 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## 📌 닉네임으로 조회
### GET /api/v2/archive/{nickname}/djClass/{button}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## 📌 Open API 조회토큰으로 조회
### GET /api/v2/open-token/archive/djClass/{button}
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

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/archive/DEV/djClass/6' --header 'Content-Type: application/json'
```
## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```jsonc
{
    "success": true,
    "userNo": 1,
    "nickname": "DEV",
    "djPowerSum": 7707.418,
    "djPowerConversion": 8385.9047,
    "maxDjPower": 9190.92,
    "djClass": "HIGH CLASS II"
}
```

| 필드 | 타입 | 설명 |
|-|-|-|
| success | bool | API 성공 여부 |
| userNo | number | 유저번호(불변값) |
| nickname | string | 유저닉네임(가변값) |
| djPowerSum | number | 유저 djpower TOP 100 합계 |
| djPowerConversion | number | djpower 합계 환산점수 |
| maxDjPower | number | djpower 이론치 |
| djClass | string| DJ CLASS |

### 실패 - 닉네임 찾지 못함 (errorCode: 101)
#### 404 Not Found
```
{
    "success": false,
    "errorCode": 101,
    "message": "{nickname} 찾을 수 없음"
}
```
### 실패 - 유저의 DJ CLASS 정보 없음 (errorCode: 111)
#### 404 Not Found
```
{
    "success": false,
    "errorCode": 111,
    "message": "{button}버튼 DJ CLASS 정보 없음"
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