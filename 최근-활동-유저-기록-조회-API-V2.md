# 개요
V-ARCHIVE에 저장된 최근 활동 유저의 기록을 버튼 단위로 조회하는 API 입니다.

### 인증
없음

# API 상세
## GET /api/v2/recentUsers/{userKey}/button/{button}
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
### Request Body
없음

## params
- userKey : [최근 활동 유저 목록 조회 API](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API)로 얻은 유저 식별자
- button : one of [4, 5, 6, 8]. **최근 활동 유저 목록 조회할 때와 동일한 버튼이어야 함**

## cURL 예제
```
curl --location --request GET 'https://v-archive.net/api/v2/recentUsers/4i82mv/button/4' --header 'Content-Type: application/json'
```
## 응답
이하 [유저 기록 조회 API V2](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API-V2)와 동일
- 필터링/정렬 불가
- 응답에 nickname 없음