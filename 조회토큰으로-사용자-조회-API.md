# 개요

V-ARCHIVE 마이페이지( https://v-archive.net/mypage )에서 발급한 "Open API 조회토큰"으로 `userNo`와 `nickname`을 조회합니다.<br/>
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

### 성공

#### 200 OK

```json
{
  "success": true,
  "userNo": 12345,
  "nickname": "닉네임"
}
```

#### 성공 응답 필드

| 필드 | 타입 | 설명 |
| - | - | - |
| success | boolean | API 성공 여부 |
| userNo | number | 유저 번호 |
| nickname | string | 현재 닉네임 |

---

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
