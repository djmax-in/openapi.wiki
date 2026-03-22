## 개요

최근 3개월 활동 유저 기준으로<br/>
특정 패턴의 티어 구간별 통계(인원 수, 99% 맥스콤보 달성 수)를 조회합니다.<br/>
SC패턴은 1\~15렙<br/>
SC외 패턴은 9\~15렙 일때 조회됩니다.<br/>

## 주의
**API 응답 느립니다.**

## API 상세

### GET /api/v2/recentUsers/tier-pattern

### 인증

없음

### Headers

| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |

### Request Body

없음

---

## Query 파라미터

| 파라미터 | 타입 | 설명 |
| - | - | - |
| button | number | 4, 5, 6, 8 중 하나 |
| title | number | 곡 ID |
| pattern | string | NM, HD, MX, SC 중 하나 |

---

## 예제

```bash
curl 'https://v-archive.net/api/v2/recentUsers/tier-pattern?button=6&title=553&pattern=SC'
```

---

## 응답

### Headers

- Content-Type: application/json; charset=utf-8

### 성공

#### 200 OK

```jsonc
{
  "success": true,
  "title": 553,
  "button": 6,
  "pattern": "SC",
  "name": "DIE IN",
  "floor": 153,
  "floorName": "15.3",
  "totalCount": 2539,
  "stats": [
    {
      "tier": "Master",
      "count": 232,
      "maxCombo99Count": 130
    },
    // 생략
  ]
}
```

#### 성공 응답 필드

| 필드 | 타입 | 설명 |
| - | - | - |
| success | boolean | 성공 여부 |
| title | number | 곡 ID |
| button | number | 버튼 |
| pattern | string | 패턴 |
| name | string | 곡 제목 |
| floor | number | 층 정수값 |
| floorName | string | 층 표시명 |
| totalCount | number | 조회된 유저 수 |
| stats | array | 티어별 통계 배열 |

#### stats 오브젝트

| 필드 | 타입 | 설명 |
| - | - | - |
| tier | string | 티어 이름 |
| count | number | 유저 수 |
| maxCombo99Count | number | 정확도 99% + 맥스콤보 달성한 유저 수 |

---

### 실패

#### 입력값 오류

##### 400 Bad Request

```json
{
  "success": false,
  "message": "잘못된 button 값"
}
```

#### 데이터 없음

##### 404 Not Found

```json
{
  "success": false,
  "message": "데이터 없음"
}
```

#### 서버 오류

##### 500 Internal Server Error

```json
{
  "errorCode": 999,
  "message": "오류 내용"
}
```
