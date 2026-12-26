# 슬기의 xBLOOM

토스프론트(PLF01WH · LineageOS 18.1)용 **xBloom Studio 독립 데스크 앱** 배포 페이지입니다.
100% 오리지널 제작(`blueUI` 0줄)이며, 기본 모드는 **모던 바**입니다.

## 다운로드 (최신: v1.2.5)
**[최신 릴리즈(v1.2.5) 다운로드](https://github.com/mzungucoffee/seulgi-xbloom/releases/latest)**

- `Seulgi-xBLOOM-v1.2.5.apk` (7.57 MB, `versionCode 11`)
- `Seulgi-xBLOOM-Manual.pdf` (3.55 MB, A4 11쪽 설명서)

## v1.2.5 수정 (3건)
- **0x41/0x44 적재 안정화**: `ARMED` 미수신 시 350ms 후 최대 2회 재전송, 3회 실패 시 `0x42 commit` 보류 + BLE 쓰기 간격 18→30ms
- **탕수 흔들기 제거**: `center` + 진동 OFF 시 `agit = 0x01` → `0x00`
- **그라인더 RPM 보정**: 분쇄 켬 시 `center`여도 `grind_rpm` 그대로 전송

## 무선 전송 — LocalSend
브라우저 없는 토스프론트에 한 번만 설치하면 와이파이로 **APK · JSON · 사진**을 주고받습니다.
- **토스**: [LocalSend v1.19.1](https://github.com/localsend/localsend/releases/tag/v1.19.1) (`arm64v8`)
- **핸드폰**: Play / App Store에서 `LocalSend` 설치

## 주요 기능
- **오프라인 JSON 붙여 넣기** (외부 요청 0회)
- **세계관 3종**: 모던 바(기본) · 사옹원 · 없음
- **원터치 6슬롯**: 기기 `A/B/C` + 토스 `A/B/C` 독립
- **기기 버튼 액션 페이지** · **큰 숫자패드** 14종(18칸)

## 설치 주의
- 기존 사용자는 **삭제하지 말고 덮어 설치**하세요.
- Play 프로텍트 경고 시 **세부정보 더 보기 → 무시하고 설치**.
- 실기 검증: xBloom Studio `V300`.
