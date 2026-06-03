Welcome to the openapi wiki!
## OPEN API 정책

V-ARCHIVE OPEN API는 다음 정책에 따라 제공됩니다.

```
V-ARCHIVE OPEN API는 개인 프로젝트로 제공됩니다.

API 구조 및 데이터는 언제든지 변경되거나 중단될 수 있으며,
데이터 정확성 및 서비스 가용성은 보장되지 않습니다.

과도한 트래픽이나 API 오남용 등이 발생할 경우, 
서비스 안정성을 위해 접근이 제한될 수 있습니다.
```

## DB
- 곡 목록 (deprecated) ~https://v-archive.net/db/songs.json~
- 곡 목록 V2 https://v-archive.net/db/v2/songs.json
  - (삭제) `dlc: string`
  - (변경) `floor: number`: 층 수가 아니라 층을 정렬할 수 있는 정수값으로 변경 -> [참고](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API-V2#floor%EC%99%80-floorname)
  - (추가) `floorName: string`: 층 이름 -> [참고](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API-V2#floor%EC%99%80-floorname)
- 성과표 목록 (deprecated) ~https://v-archive.net/db/boards.json~
- 티어 목록 https://v-archive.net/db/tiers.json
- DLC(팩) 목록 https://v-archive.net/db/dlcs.json
  - `R`(RESPECT)등은 DLC가 아니지만, 개발 편의를 위해 포함되어있음.
- 층(서열) 목록 https://v-archive.net/db/floors.json
## API
### [기록등록 API](https://github.com/djmax-in/openapi/wiki/%EA%B8%B0%EB%A1%9D-%EB%93%B1%EB%A1%9D-API)
### [유저 기록 조회 API V2](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API-V2)
### [유저 티어 조회 API V2](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%ED%8B%B0%EC%96%B4-%EC%A1%B0%ED%9A%8C-API-V2)
### [유저 DJCLASS 조회 API V2](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-DJ-CLASS-%EC%A1%B0%ED%9A%8C-API-V2)
### [최근 활동 유저 패턴 통계 API](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%ED%8C%A8%ED%84%B4-%ED%86%B5%EA%B3%84-API)
### [조회토큰으로 사용자 조회 API](https://github.com/djmax-in/openapi/wiki/%EC%A1%B0%ED%9A%8C%ED%86%A0%ED%81%B0%EC%9C%BC%EB%A1%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A1%B0%ED%9A%8C-API)

#### Deprectaed
- [유저 성과표 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EC%84%B1%EA%B3%BC%ED%91%9C-%EC%A1%B0%ED%9A%8C-API)
- [유저 티어 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%ED%8B%B0%EC%96%B4-%EC%A1%B0%ED%9A%8C-API)
- [유저 곡별 기록 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-%EA%B3%A1%EB%B3%84-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API)
- [유저 DJ CLASS 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%9C%A0%EC%A0%80-DJ-CLASS-%EC%A1%B0%ED%9A%8C-API)

## 통계용 API
> ※ 호출량/속도 제한 있습니다.<br>동시에 2개 이상 호출하면 `429 Too Many Requests` 발생할 수 있습니다. <br>한번에 1개씩 호출하면 호출 사이에 쉬는 시간 없이 호출 가능합니다.
### [최근 활동 유저 목록 조회 API](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API)
### [최근 활동 유저 기록 조회 API V2](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API-V2)
#### Deprectaed
- [최근 활동 유저 성과표 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%EC%84%B1%EA%B3%BC%ED%91%9C-%EC%A1%B0%ED%9A%8C-API)
- [최근 활동 유저 티어 조회 API (deprecated)](https://github.com/djmax-in/openapi/wiki/%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EC%9C%A0%EC%A0%80-%ED%8B%B0%EC%96%B4-%EC%A1%B0%ED%9A%8C-API)

