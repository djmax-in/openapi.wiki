# 개요
V-ARCHIVE에 저장된 최근 활동 유저의 기록을 성과표 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## GET /api/recentUsers/{userKey}/board/{button}/{board}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## params
- userKey : [최근 활동 유저 목록 조회 API](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API)로 얻은 유저 식별자
- button : one of [4, 5, 6, 8]. **최근 활동 유저 목록 조회할 때와 동일한 버튼이어야 함**
- board : one of [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, MX, SC, SC5, SC10, SC15]
  - board 목록 API : https://v-archive.net/db/boards.json

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/recentUsers/4i82mv/board/8/SC15' --header 'Content-Type: application/json'
```
## 응답
이하 [유저 성과표 조회 API](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EC%84%B1%EA%B3%BC%ED%91%9C-%EC%A1%B0%ED%9A%8C-API)와 동일