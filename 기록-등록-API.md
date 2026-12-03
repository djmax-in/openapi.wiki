# 개요
V-ARCHIVE에 DJMAX RESPECT V의 패턴별 기록(정확도+MaxCombo여부)을 1개씩 등록하는 API입니다.

### 인증
API를 사용하려면 V-ARCHIVE 클라이언트 실행 파일이 위치한 폴더에 자동으로 생성되는 account.txt 파일에 들어있는 `userNo`와 `token`값이 필요합니다.

#### account.txt 파일 내용 예시 (테스트용 계정)
```
1 95d6c422-52b4-4016-8587-38c46a2e7917
```
| 속성 | 값 예시 | 인증 |
|-|-| -|
| userNo | 1 | URL Path Variable에 입력 |
| token| 95d6c422-52b4-4016-8587-38c46a2e7917 | HTTP Request Header `Authorization`에 입력 |

#### 테스트용 계정 성과표 링크
https://v-archive.net/archive/DEV/board
- 테스트용 계정의 기록은 테스트에 방해가 될 정도로 많이 쌓여있으면 가끔씩 정리하겠습니다.

### 제목이 같은 곡에 대한 처리
99% 이상의 곡이 유니크한 제목을 가지고 있지만, 일부 제목이 같은 곡들은 PACK 명이나 작곡가명을 추가로 지정해야 구분할 수 있습니다. 아래의 제목이 같은 곡들 외에는 곡 제목만 입력하게 구현하는게 더 간단합니다. 작곡가명이나 PACK 명까지 정확히 매칭시키기 어려울 수 있기 때문입니다.

#### 제목이 같은 곡들 (2023.02 현재)
| 자켓이미지 | 제목 | 팩 | 작곡가 |
|-|-|-|-|
| ![](https://v-archive.net/static/images/jackets/2.jpg) | Alone | RESPECT/V | Marshmello |
| ![](https://v-archive.net/static/images/jackets/441.jpg) | Alone | RESPECT/V | Nauts|
| ![](https://v-archive.net/static/images/jackets/267.jpg) | Urban Night | CLAZZIQUAI | hYO |
| ![](https://v-archive.net/static/images/jackets/170.jpg) | Urban Night | EMOTIONAL S. | Electronic Boutique |
| ![](https://v-archive.net/static/images/jackets/369.jpg) | Voyage | TECHNIKA 1 | makou |
| ![](https://v-archive.net/static/images/jackets/459.jpg) | Voyage | V EXTENSION 2 | SOPHI |
| ![](https://v-archive.net/static/images/jackets/320.jpg) | Showdown | TECHNIKA 3 | LeeZu |
| ![](https://v-archive.net/static/images/jackets/538.jpg) | Showdown | COLLABORATION | Andy Lee |

#### 팩 목록 (2025.04 현재)
팩은 게임내에 표시되는대로 입력해야합니다. 디모팩이라고 해서 DEEMO로 입력하는게 아니라 COLLABORATION 이라고 입력해야 매칭됩니다.
- RESPECT
- RESPECT/V
- V EXTENSION
- V EXTENSION 2
- V EXTENSION 3
- V EXTENSION 4
- V EXTENSION 5
- V LIBERTY
- V LIBERTY II
- PORTABLE 1
- PORTABLE 2
- PORTABLE 3
- EMOTIONAL S.
- COLLABORATION
- TRILOGY
- BLACK SQUARE
- CLAZZIQUAI
- TECHNIKA 1
- TECHNIKA 2
- TECHNIKA 3
- TECHNIKA T&Q
- CLEAR PASS (시즌 패스 전용 곡)

# API 상세
## POST /client/open/{userNo}/score
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
| Authorization | Y | {token} |
### Request Body (JSON)
| 속성 | 타입 | 필수여부 | 설명 | 값예시 |
|-|-|-|-|-|
| name | string | Y | 곡 제목 | "Urban Night" |
| dlc | string | N | DLC 명 | "EMOTIONAL S." |
| composer | string | N | 작곡가 명 | "hYO" |
| button | number | Y | 버튼개수 | 6 |
| pattern | string | Y | 패턴. "NORMAL", "HARD", "MAXIMUM", "SC" | "SC" |
| judge | string 또는 null | N | 판정 모드. "NM", "HD", "MX" 중 하나. 생략하거나 null이면 "NM" | "HD" |
| score | number | Y | 정확도 | 96.92 | 
| maxCombo | number | Y | MaxCombo 여부. 1 또는 0 | 0 |
```json
{
    "name": "Urban Night",
    "dlc":"EMOTIONAL S.",
    "composer":"Electronic Boutique",
    "button": 6,
    "pattern": "SC",
    "score": 90.9,
    "maxCombo": 0
}
```
## cURL 예제
```
curl --location --request POST 'https://v-archive.net/client/open/1/score' \
--header 'Authorization: 95d6c422-52b4-4016-8587-38c46a2e7917' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Urban Night",
    "dlc":"EMOTIONAL S.",
    "composer":"Electronic Boutique",
    "button": 6,
    "pattern": "SC",
    "score": 90.9,
    "maxCombo": 0
}'
```
## 응답
### Headers
- Content-Type: application/json; charset=utf-8
### 성공
#### 200 OK
```
{
    "success": true,
    "update": true
}
```
### 성공 - 더 좋은 기록이 있어서 갱신 안된 경우
#### 200 OK
```
{
    "success": true,
    "update": false
}
```
### 실패 - 곡 찾지 못함 (errorCode : 201)
#### 404 Not Found
```
{
    "errorCode": 201,
    "message": "No Song Found. (input)(name:Urban Nigh)(composer:hYO)(dlc:EMOTIONAL S.)"
}
```
### 실패 - 제목이 같은 곡이 여러개 찾아짐 (errorCode : 202)
#### 404 Not Found
```
{
    "errorCode": 202,
    "message": "2 Songs Found. (input)(name:Urban Night)(composer:)(dlc:)"
}
```
### 실패 - DB에 없는 패턴일 때 (errorCode : 211)
#### 404 Not Found
```
{
    "errorCode": 211,
    "message": "Not Registered Pattern.(input)(name:{name})(composer:{compose})(dlc:{dlc})(button:{button})(pattern:{pattern})"
}
```

### 실패 - 입력값 오류 (errorCode : 900)
#### 400 Bad Request 
```
{
    "errorCode": 900,
    "message": "name should not be empty"
}
```

```
{
    "errorCode": 900,
    "message": "name must be a string"
}
```

```
{
    "errorCode": 900,
    "message": "pattern must be one of the following values: NORMAL, HARD, MAXIMUM, SC"
}
```

```
{
    "errorCode": 900,
    "message": "button must be one of the following values: 4, 5, 6, 8"
}
```
### 서버 오류 (errorCode : 999)
#### 500 Inernal Server Error
```
{
    "errorCode": 999,
    "message": "오류 내용"
}
```