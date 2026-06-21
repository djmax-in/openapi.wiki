# 유저 기록 조회 API V2

## V1 → V2 변경점

### 왜 V2를 만들었나
V-ARCHIVE 2.0에서는 성과표(`board`)를 사용자가 커스텀할 수 있게 되고, 기존의 `MX` `SC5` 같은 고정된 성과표는 사라집니다.<br>
따라서 성과표 단위로 조회하던 기존 API(`/api/archive/{nickname}/board/{button}/{board}`)도 사용할 수 없게 됩니다.<br>
그래서 성과표 단위 대신 버튼 단위로 기록을 조회하는 단일 V2 API를 만들게 되었습니다.<br>
사실 그동안 OPEN API의 활용 패턴을 살펴보니, 성과표 단위의 조회는 별 효용이 없고 버튼 단위로 통채로 조회하는 API 하나면 충분해 보입니다.

또한 기존 기록 조회 API들의 필드명이나 타입이 통일되어있지 않은 케이스가 있었는데,<br>
단일 API를 만들면서 해결되었습니다.

이 단일 V2 API에는 다양한 필터링/정렬/limit 등의 파라메터가 준비 되어있지만,<br>
원래 버튼별로 모든 기록을 통채로 조회해가는걸 전제로 만든 API라서,<br>
부담없이 파라메터 없이 사용해도 좋습니다.

### 주요 차이

| 항목 | V1 | V2 |
|------|----|----|
| 경로 | `/api/archive/{nick}/board/{btn}/{board}` | `/api/v2/archive/{nick}/button/{btn}` |
| 조회 단위 | 버튼+성과표(board) 단위 | 버튼 전체 |
| 응답 구조 | 층별 그룹핑 (nested) | 플랫 배열 |
| 필터링 | 없음 (board가 필터 역할) | pattern, level, floor, dlc, since |
| 정렬 | 고정 (층 내림차순) | sort/order 파라미터 |
| 타입 | score: string, maxCombo: 0/1 | score: number, maxCombo: boolean |
| 추가 필드 | — | floorName, newTab, maxRating, maxDjpower |

### floor와 floorName

기존 API에서는 "층"을 `floor: 10.2`처럼 소수점 number로 표현했습니다. <br>
그러나 V-ARCHIVE 2.0에서는 "층"에 더 자유로운 명명을 할 수 있도록 string 타입의 `floorName`(층이름)이 추가되었습니다.<br>
그런데 string으로 된 "층이름"은 정렬하면 원래 의도된 서열순서와 다르게 정렬될 수 있으므로,<br>
정렬은 숫자타입인 `floor`로 하고, 사용자에게 표시는 `floorName`을 사용하면 됩니다.<br>

`floor`와 `floorName`은 고정적이지 않으므로,<br>
유효한 floor 목록은 [`/db/floors.json`](https://v-archive.net/db/floors.json)에서 확인할 수 있습니다.

---

# API 상세
유저의 특정 버튼 플레이 기록을 조회합니다. 플레이 기록이 있는 패턴만 반환됩니다.<br>
`닉네임` 또는 `Open API 조회토큰`(V-ARCHIVE 마이페이지에서 발급)으로 조회할 수 있습니다.

## 📌 닉네임으로 조회
### GET /api/v2/archive/{nickname}/button/{button}
### 인증
없음
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |

## 📌 Open API 조회토큰으로 조회
### GET /api/v2/open-token/archive/button/{button}
### 인증
`Authorization` 헤더에 Open API 조회토큰 입력
### Headers
| key | 필수여부 | 값 |
| - | - | - |
| Content-Type | Y | application/json |
| Authorization | Y | Open API 조회토큰 |

### Request Body

없음

---

## Path 파라미터

| 파라미터 | 타입 | 설명 | 비고 |
|-|-|-|-|
| nickname | string | 닉네임 | 닉네임으로 조회 API인 경우에만 |
| button | number | 4, 5, 6, 8 중 하나 | |

## Query 파라미터 — 필터링

모든 필터는 선택 사항입니다. `title`을 지정하면 다른 필터는 무시됩니다.

| 파라미터 | 타입 | 설명 | 기본값 |
|-|-|-|-|
| title | number | 곡 ID. 지정 시 해당 곡만 반환하고 다른 파라메터는 무시 | — |
| pattern | string | 조회할 패턴. 여러개 입력시 콤마로 연결. 예) `"NM,HD,MX"` | — |
| levelMin | number | 최소 레벨 (1~15). 이 파라메터를 사용하려면 `pattern` 파라메터도 필수 | 1 |
| levelMax | number | 최대 레벨 (1~15). 이 파라메터를 사용하려면 `pattern` 파라메터도 필수 | 15 |
| floorMin | number | 최소 층 (floor 정수값) | 유효한 floor 중 최소값 |
| floorMax | number | 최대 층 (floor 정수값) | 유효한 floor 중 최대값 |
| newTab | boolean | 신곡 필터. `true`면 신곡만, `false`면 구곡만 | — |
| dlc | string | 조회할 DLC 코드. 여러개 입력시 콤마로 연결. 예) `"R,RV"` | — |
| since | string | ISO 8601 날짜. 이후 갱신된 기록만 반환. 예) `"2026-02-21T00:00:00Z"` | — |

- `floorMin`/`floorMax`에 사용할 유효한 floor 값: https://v-archive.net/db/floors.json
- `dlc`에 사용할 유효한 DLC 코드: https://v-archive.net/db/dlcs.json

## Query 파라미터 — 정렬

| 파라미터 | 허용 값 | 기본값 |
|-|-|-|
| sort | title, level, floor, score, rating, djpower | title |
| order | asc, desc | asc |

## Query 파라미터 — 제한

| 파라미터 | 타입 | 설명 |
|-|-|-|
| limit | number | 최대 반환 건수. 미지정 시 전체 반환 |

---

## 예제

```bash
# 6버튼 전체 기록
curl 'https://v-archive.net/api/v2/archive/DEV/button/6'

# SC 패턴 레벨 13~15만, 점수 내림차순
curl 'https://v-archive.net/api/v2/archive/DEV/button/6?pattern=SC&levelMin=13&levelMax=15&sort=score&order=desc'

# 특정 DLC만
curl 'https://v-archive.net/api/v2/archive/DEV/button/4?dlc=VE4,VE5'

# 특정 일 이후 갱신 기록만
curl 'https://v-archive.net/api/v2/archive/DEV/button/4?since=2024-02-21T00:00:00Z'

# 곡 하나만 조회
curl 'https://v-archive.net/api/v2/archive/DEV/button/6?title=1'
```

---

## 응답 예제

### Headers

- Content-Type: application/json; charset=utf-8

### 성공

#### 200 OK

```json
{
  "success": true,
  "userNo": 1,
  "nickname": "DEV",
  "button": 6,
  "count": 2,
  "records": [
    {
      "title": 553,
      "name": "DIE IN",
      "dlcCode": "VE4",
      "pattern": "SC",
      "level": 15,
      "floor": 173,
      "floorName": "17.3",
      "newTab": true,
      "maxRating": 2.1234,
      "score": 99.5,
      "maxCombo": true,
      "rating": 1.234,
      "djpower": 65.7688,
      "maxDjpower": 2.12,
      "updatedAt": "2026-02-28T12:34:56.000Z"
    },
    {
      "title": 46,
      "name": "We're All Gonna Die",
      "dlcCode": "R",
      "pattern": "MX",
      "level": 10,
      "floor": 102,
      "floorName": "10.2",
      "newTab": false,
      "maxRating": 1.8,
      "score": 99.51,
      "maxCombo": true,
      "rating": 1.123,
      "djpower": 66.9576,
      "maxDjpower": 1.85,
      "updatedAt": "2026-02-28T12:34:56.000Z"
    }
  ]
}
```

#### 최상위 필드

| 필드 | 타입 | 설명 |
|-|-|-|
| success | boolean | API 성공 여부 |
| userNo | number | 유저번호(불변값) |
| nickname | string | 유저닉네임(가변값) |
| button | number | 조회한 버튼 |
| count | number | 반환된 레코드 수 |
| records | record[] | 레코드 배열 |

#### record 오브젝트

| 필드 | 타입 | 설명 |
|-|-|-|
| title | number | 곡 ID |
| name | string | 곡 제목 |
| dlcCode | string | DLC 코드 |
| pattern | string | NM, HD, MX, SC 중 하나 |
| level | number | 패턴 레벨 (1~15) |
| floor | number \| null | 층 정수값. null이면 층 부여 대상이 아닌 패턴 |
| floorName | string \| null | 층 표시명 (예: "17.3"). floor가 null이면 null |
| newTab | boolean | 신곡 여부 |
| maxRating | number | 해당 패턴의 최대 레이팅 (서열 기준값) |
| score | number | 유저 스코어 |
| maxCombo | boolean | 맥스콤보 여부 |
| rating | number \| null | 유저 레이팅 (티어 점수). 산출 불가 시 null |
| djpower | number | DJ POWER. 기록이 테이블에 없으면 0 |
| maxDjpower | number \| null | 해당 패턴의 최대 DJ POWER. 정보 없으면 null |
| updatedAt | string \| null | 기록 일시 (ISO 8601) |

---

### 실패 — 닉네임 찾지 못함 (errorCode: 101)

#### 404 Not Found

```json
{
  "success": false,
  "errorCode": 101,
  "message": "유저를 찾을 수 없습니다"
}
```

### 실패 — 입력값 오류

#### 400 Bad Request

```json
{
  "success": false,
  "message": "잘못된 button 값"
}
```

### 서버 오류 (errorCode: 999)

#### 500 Internal Server Error

```json
{
  "errorCode": 999,
  "message": "오류 내용"
}
```


