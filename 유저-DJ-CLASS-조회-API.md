# 개요
V-ARCHIVE에 저장된 유저별 DJ CLASS와 DJ POWER TOP 100을 버튼 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## GET /api/archive/{nickname}/djClass/{button}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## params
- nickname : 유저닉네임
- button : one of [4, 5, 6, 8]

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/archive/%EB%82%B4%EA%BA%BC/djClass/6' --header 'Content-Type: application/json'
```
## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```jsonc
{
    "success": true,
    "djPowerSum": 7707.418,
    "djPowerConversion": 8385.9047,
    "maxDjPower": 9190.92,
    "djClass": "HIGH CLASS II",
    "basicTopList": [
        {
            "title": 460,
            "name": "Won't Back Down",
            "dlcCode": "VE2",
            "dlc": "V EXTENSION 2",
            "pattern": "SC",
            "level": 13,
            "score": "99.00",
            "djpower": 85.2705,
            "maxDjPower": 91.11,
            "updatedAt": "2024-04-29T03:55:56.000Z"
        },
        // 길어서 생략
    ],
    "newTopList": [
        {
            "title": 720,
            "name": "Violent (feat. SAINT MILLER)",
            "dlcCode": "VL3",
            "dlc": "V LIBERTY III",
            "pattern": "SC",
            "level": 12,
            "score": "98.76",
            "djpower": 79.2089,
            "maxDjPower": 86.67,
            "updatedAt": "2026-01-09T19:27:48.000Z"
        },
        // 길어서 생략
    ]
}
```

| 필드 | 타입 | 설명 |
|-|-|-|
| success | bool | API 성공 여부 |
| djPowerSum | number | 유저 djpower TOP 100 합계 |
| djPowerConversion | number | djpower 합계 환산점수 |
| maxDjPower | number | djpower 이론치 |
| djClass | string| DJ CLASS |
| basicTopList | array | BASIC djpower Top70 리스트 |
| newTopList | array | NEW djpower Top30 리스트 |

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