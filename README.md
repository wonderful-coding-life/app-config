# XHIFT App Config

주식회사 시프트(XHIFT LTD)에서 제공하는 애플리케이션의 버전 및 업데이트 정보를 관리하는 저장소입니다.

별도의 API 서버 없이 정적 JSON 파일을 통해 애플리케이션의 최신 버전 확인 및 업데이트 안내 기능을 제공합니다.

## 디렉터리 구조

```text
app-config/
├── airguard/
│   ├── phone.json
│   └── tv.json
└── README.md
```

## 애플리케이션 목록

| 애플리케이션 | 플랫폼 | 설정 파일 |
|---|---|---|
| 미세가드 | Android | [phone.json](airguard/phone.json) |
| 미세가드 TV | Android TV | [tv.json](airguard/tv.json) |

## 버전 관리

### JSON 형식

```json
{
  "latestVersionCode": 2,
  "latestVersionName": "1.0",
  "minVersionCode": 2,
  "message": "최신 버전으로 업데이트해 주세요.",
  "updateEnabled": true
}
```

### 필드 설명

| 필드 | 타입 | 설명 |
|---|---|---|
| `latestVersionCode` | Integer | 최신 버전 코드 |
| `latestVersionName` | String | 최신 버전 이름 |
| `minVersionCode` | Integer | 서비스 이용이 가능한 최소 버전 코드 |
| `message` | String | 업데이트 안내 메시지 |
| `updateEnabled` | Boolean | 업데이트 안내 활성화 여부 |

### 업데이트 판단 기준

| 조건 | 동작 |
|---|---|
| `updateEnabled == false` | 업데이트 안내 비활성화 |
| `현재 버전 < minVersionCode` | 필수 업데이트 |
| `minVersionCode ≤ 현재 버전 < latestVersionCode` | 선택적 업데이트 |
| `현재 버전 ≥ latestVersionCode` | 정상 실행 |
| 네트워크 오류 또는 JSON 파싱 실패 | 정상 실행 |

버전 비교는 `versionCode`를 기준으로 수행합니다.

## 업데이트 유형

### 선택적 업데이트 (Optional Update)

새로운 기능 추가 및 일반적인 오류 수정 시 사용합니다.

- 최신 버전으로 업데이트할 수 있습니다.
- 사용자는 업데이트를 나중으로 미룰 수 있습니다.
- 기존 버전으로 서비스를 계속 이용할 수 있습니다.

```json
{
  "latestVersionCode": 3,
  "latestVersionName": "1.1",
  "minVersionCode": 2,
  "message": "사용 편의성이 개선되고 일부 오류가 수정되었습니다.",
  "updateEnabled": true
}
```

### 필수 업데이트 (Mandatory Update)

API 변경, 보안 문제 등으로 기존 버전의 서비스 이용이 어려운 경우 사용합니다.

- 최신 버전으로 업데이트해야 서비스를 이용할 수 있습니다.
- 사용자는 업데이트 또는 앱 종료를 선택할 수 있습니다.

```json
{
  "latestVersionCode": 4,
  "latestVersionName": "1.2",
  "minVersionCode": 4,
  "message": "안정적인 서비스 제공을 위해 최신 버전으로 업데이트해 주세요.",
  "updateEnabled": true
}
```

### 업데이트 안내 비활성화

업데이트 안내를 일시적으로 중단해야 하는 경우 사용합니다.

```json
{
  "latestVersionCode": 4,
  "latestVersionName": "1.2",
  "minVersionCode": 4,
  "message": "",
  "updateEnabled": false
}
```

## 배포 절차

1. 애플리케이션의 `versionCode` 및 `versionName`을 변경합니다.
2. 새로운 앱 번들(AAB)을 생성합니다.
3. Google Play Console에 등록하고 심사를 요청합니다.
4. 심사 승인 및 실제 배포 여부를 확인합니다.
5. 해당 애플리케이션의 JSON 파일을 수정합니다.
6. 변경 사항을 커밋하고 반영 여부를 확인합니다.

## 관리 지침

- `versionCode`는 새로운 버전을 배포할 때마다 증가시킵니다.
- `minVersionCode`는 `latestVersionCode`보다 클 수 없습니다.
- Google Play 배포가 완료된 후 버전 정보를 변경합니다.
- 단계적 출시 중에는 모든 대상 사용자에게 업데이트가 제공될 때까지 필수 업데이트를 적용하지 않습니다.
- GitHub의 캐시 정책에 따라 변경 사항이 즉시 반영되지 않을 수 있습니다.
- JSON 파일은 UTF-8 인코딩을 사용합니다.
- 공개 저장소이므로 API Key, 인증 정보, 개인정보 등 민감한 정보를 포함하지 않습니다.

## 애플리케이션 구현 권장사항

- 앱 실행 시 버전 정보를 확인합니다.
- 네트워크 오류 또는 잘못된 설정으로 인해 앱 실행이 차단되지 않도록 합니다.
- 선택적 업데이트 안내는 사용자에게 과도하게 노출되지 않도록 합니다.
- 업데이트는 공식 Google Play 스토어를 통해 진행합니다.
- 스토어 이동 주소는 애플리케이션 내부에서 관리합니다.

## Contact

- Company: XHIFT LTD
- Website: https://www.xhift.co.kr
- Email: spiderman@xhift.co.kr

---

Copyright © 2026 XHIFT LTD. All rights reserved.