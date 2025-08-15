# 개요
V-ARCHIVE에 저장된 유저별 기록을 성과표 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## GET /api/archive/{nickname}/board/{button}/{board}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## params
- nickname : 유저닉네임
- button : one of [4, 5, 6, 8]
- board : one of [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, MX, SC, SC5, SC10, SC15]
  - board 목록 API : https://v-archive.net/db/boards.json

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/archive/%EB%82%B4%EA%BA%BC/board/6/MX' --header 'Content-Type: application/json'
```
## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```json
{
    "success": true,
    "board": "MX",
    "button": "6",
    "totalCount": 396,
    "floors": [
        {
            "floorNumber": 10.2,
            "patterns": [
                {
                    "title": 553,
                    "name": "DIE IN",
                    "composer": "TAK, Sobrem",
                    "pattern": "MX",
                    "score": "99.28",
                    "maxCombo": 1,
                    "djpower": 65.7688,
                    "rating": 162.099,
                    "updatedAt": "2024-05-10T19:31:50.000Z",
                    "dlc": "V EXTENSION 4",
                    "dlcCode": "VE4"
                },
                {
                    "title": 46,
                    "name": "We're All Gonna Die",
                    "composer": "Paul Bazooka",
                    "pattern": "MX",
                    "score": "99.51",
                    "maxCombo": 1,
                    "djpower": 66.9576,
                    "rating": 165.988,
                    "updatedAt": "2024-05-10T19:31:50.000Z",
                    "dlc": "RESPECT",
                    "dlcCode": "R"
                }
            ]
        },
        {
            "floorNumber": 10.1,
            "patterns": [
                {
                    "title": 147,
                    "name": "Road Of Death",
                    "composer": "NieN",
                    "pattern": "MX",
                    "score": "99.64",
                    "maxCombo": 1,
                    "djpower": 67.4629,
                    "rating": 166.622,
                    "updatedAt": "2024-05-10T19:31:50.000Z",
                    "dlc": "PORTABLE 1",
                    "dlcCode": "P1"
                }
            ]
        },
    //...길어서 생략
    ]
}
```
#### floor 오브젝트
| 필드 | 타입 | 설명 |
|-|-|-|
| floorNumber | number | 층 수. '미분류' 층은 0. "SC"성과표는 레벨=층 |
| patterns | pattern[] | 해당 층의 패턴 리스트 |

#### pattern 오브젝트
| 필드 | 타입 | 설명 |
|-|-|-|
| title | number | 곡ID |
| name | string| 곡 제목 |
| composer | string | 작곡가 |
| pattern | string| 'NM', 'HD', 'MX', 'SC' 중 하나 |
| score| string | 유저 스코어. 기록 없으면 null |
| maxCombo| number | 유저 maxCombo여부 1 or 0. 1이면 맥콤. 기록 없으면 null |
| djpower | number | DJPOWER. 기록 없으면 0. 인겜과 0.0001 정도 오차있음 |
| rating | number | 유저 레이팅(티어점수). 기록 없으면 0 |
| updatedAt | date| 기록일시. 기록 없으면 null |
| dlc | string| dlc명. 콜라보DLC는 'COLLABORATION' |
| dlcCode| string| dlc코드 |

### 실패 - 닉네임 찾지 못함 (errorCode: 101)
#### 404 Not Found
```
{
    "success": false,
    "errorCode": 101,
    "message": "{nickname} 찾을 수 없음"
}
```
### 실패 - 입력값 오류 (errorCode: 900)
#### 400 Bad Request
```
{
    "success": false,
    "errorCode": 900,
    "message": "성과표 찾을 수 없음"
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