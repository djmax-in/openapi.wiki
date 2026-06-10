# 개요

V-ARCHIVE 마이페이지( https://v-archive.net/mypage )에서 발급한 "Open API 조회토큰"으로 `userNo`와 `nickname`과 각 버튼의 티어점수, 디클점수를 조회합니다.<br/>
닉네임 변경에 대응이 필요한 유틸 사이트에서 활용하기 위한 목적으로 만들어진 API입니다.<br/>
참고로, 사용자의 userNo 값은 변하지 않습니다.

#### V-ARCHIVE 마이페이지의 Open API 조회토큰 발급 UI
<img width="609" height="151" alt="image" src="https://github.com/user-attachments/assets/f7fcfbf8-0a9f-4c8d-92be-212963b1340e" />

# API 상세

## GET /api/v2/open-token/user

조회토큰에 연결된 유저 정보를 조회합니다.

### 인증

마이페이지에서 발급한 "Open API 조회토큰" 필요

### Headers

| key | 필수여부 | 값 |
| - | - | - |
| Authorization | Y | `Bearer {Open API 조회토큰}` |
| Content-Type | N | application/json |

### Request Body

없음

---

## 예제

```bash
curl 'https://v-archive.net/api/v2/open-token/user' \
  -H 'Authorization: Bearer varc_12345_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
```

---

## 응답

### Headers

- Content-Type: application/json; charset=utf-8

### 성공 응답 예시

#### 200 OK

```json
{
  "success": true,
  "userNo": 0,
  "nickname": "XXXX",
  "rating4": 8562.8522,
  "djPowerConversion4": 7709.216,
  "count4": 423,
  "rating5": null,
  "djPowerConversion5": null,
  "count5": null,
  "rating6": 1220.3343,
  "djPowerConversion6": 121.6146,
  "count6": 17,
  "rating8": null,
  "djPowerConversion8": null,
  "count8": null
}
```

#### 성공 응답 필드

| 필드 | 타입 | 설명 |
| - | - | - |
| success | boolean | API 성공 여부 |
| userNo | number | 유저 번호 |
| nickname | string | 현재 닉네임 |
| rating4 | number \| null | 4버튼 TOP50 레이팅 환산값 |
| djPowerConversion4 | number \| null | 4버튼 DJ Power 환산값 |
| count4 | number \| null | 4버튼 기록 수 |
| rating5 | number \| null | 5버튼 TOP50 레이팅 환산값 |
| djPowerConversion5 | number \| null | 5버튼 DJ Power 환산값 |
| count5 | number \| null | 5버튼 기록 수 |
| rating6 | number \| null | 6버튼 TOP50 레이팅 환산값 |
| djPowerConversion6 | number \| null | 6버튼 DJ Power 환산값 |
| count6 | number \| null | 6버튼 기록 수 |
| rating8 | number \| null | 8버튼 TOP50 레이팅 환산값 |
| djPowerConversion8 | number \| null | 8버튼 DJ Power 환산값 |
| count8 | number \| null | 8버튼 기록 수 |
---

📌 (중요) 각 버튼의 티어점수, 디클점수 등은 **cache된 값**이며, <br>
사용자가 직접 V-ARCHIVE 클라이언트를 실행하거나, Overall 성과표 등에 접속할 때 갱신됩니다.

### 실패

#### 조회토큰 오류

##### 401 Unauthorized

```json
{
  "success": false,
  "message": "Invalid token"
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

---

## 참고

- 닉네임이 변경되어도 같은 조회토큰으로 현재 닉네임을 조회할 수 있습니다.
- 조회토큰은 URL query가 아닌 `Authorization` 헤더로 전달해야 합니다.
- 조회토큰은 V-ARCHIVE 마이페이지에서 발급하고 복사할 수 있습니다.
- 📌 (중요) 각 버튼의 티어점수, 디클점수는 cache된 값이며, <br>
  사용자가 직접 V-ARCHIVE 클라이언트를 실행하거나, Overall 성과표 등에 접속할 때 갱신됩니다.
