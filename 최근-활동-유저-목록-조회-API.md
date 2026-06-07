# 개요
V-ARCHIVE의 최근 활동 유저 목록을 버튼별로 조회하는 API 입니다.
- 최근 3개월 아내에 로그인 & 티어 업데이트됨
- 그리고 버튼에 등록한 기록 100개 이상

### 인증
없음

# API 상세
## GET /api/recentUsers?button={button}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## params
- button : one of [4, 5, 6, 8]

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/recentUsers?button=8' --header 'Content-Type: application/json'
```
## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```jsonc
{
  "success": true,
  "count": 1282,
  "userList": [
    {
      "userKey": "203txS",
      "rating": 8892.5033,
      "djPowerConversion": 6335.7343,
      "count": 315
    },
    {
      "userKey": "4i82mv",
      "rating": 9110.0351,
      "djPowerConversion": 7340.3375,
      "count": 123
    },
    // 길어서 생략
  ]
}
```
#### 응답 필드
| 필드 | 타입 | 설명 |
|-|-|-|
| success | boolean | 성공여부 |
| count | number | 조회된 유저 수 |
| userList | RecentUser[] | 유저 리스트 |

#### RecentUser 필드
| 필드 | 타입 | 설명 |
|-|-|-|
| userKey| number | 유저 식별자 |
| rating | number | 티어점수 (환산포인트) |
| djPowerConversion| number | 디제이파워 (환산포인트) |
| count| number | 등록 기록 수 |

### 실패 - 입력값 오류 (errorCode: 900)
#### 400 Bad Request
```
{
    "success": false,
    "errorCode": 900,
    "message": "button 값이 올바르지 않습니다"
}
```
### 실패 - 호출 속도 제한 초과 (errorCode: 900)
#### 429 Too Many Requests
```
{
    "success": false,
    "errorCode": 900,
    "message": "요청이 너무 빠릅니다"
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