# AutoCut — 설치 파일 배포

AutoCut 설치 파일과 자동 업데이트 정보(`latest.json`)만 두는 **공개** 저장소입니다.
소스 코드는 비공개 저장소에 있습니다.

## 내려받기

최신 설치 파일은 [Releases](../../releases/tag/latest) 에 있습니다.

| 플랫폼 | 파일 |
|---|---|
| Windows (x64) | `AutoCut_Setup_v<버전>.exe` |
| macOS (Apple Silicon) | `AutoCut_mac_AppleSilicon_v<버전>.pkg` |

- **Windows**: 코드 서명이 없어 SmartScreen 경고가 뜹니다 → [추가 정보] → [실행]. 설치 위치는 `%LOCALAPPDATA%\Programs\AutoCut` 이라 관리자 권한이 필요 없습니다.
- **macOS**: ad-hoc 서명이라 zip 은 격리 속성 때문에 열리지 않습니다 → **pkg** 를 받아 (차단되면) 우클릭 → 열기 로 설치하세요.

## 자동 업데이트

앱이 `latest.json` 을 읽어 현재 버전과 비교하고, 새 버전이면 상단에 알림 바를 띄웁니다.
내려받은 파일은 **SHA256** 으로 검증한 뒤 설치합니다.

```json
{"version":"10.9","notes":"…","win_url":"…","win_sha256":"…","mac_url":"…","mac_sha256":"…"}
```
