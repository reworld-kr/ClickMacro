# ClickMacro

> Windows용 — 반복되는 마우스 클릭 작업을 녹화해서 자동으로 재생.

[ReWorld](https://reworld.kr) 데스크톱 앱의 **release 배포 채널**입니다. 소스 코드는 별도 모노레포(`reworld-kr/ReWorld`)에서 관리되고, 이 repo는 빌드 산출물(`ClickMacro.exe`, NSIS installer, checksums)만 호스팅합니다.

## 다운로드

[**최신 버전 다운로드 ↓**](https://github.com/reworld-kr/ClickMacro/releases/latest)

- `ClickMacro.exe` — bare 실행 파일 (압축/설치 없이 즉시 실행)
- `ClickMacro_Setup.exe` — NSIS 설치 마법사 (사용자 디렉터리에 설치, UAC 불필요)
- `checksums.txt` — SHA-256 무결성 검증

설치 후 자동 업데이트가 켜져 있어 새 버전 출시 시 다음 실행에 백그라운드 적용됩니다.

## 주요 기능

- 마우스 클릭을 그대로 녹화 → 버튼 한 번으로 무한 반복 재생
- 클릭 위치마다 스크린샷 자동 캡처 — 어디를 클릭하는지 눈으로 확인하며 편집
- 지정 시각·간격 예약 실행(스케줄러)
- 재생 속도 조절 + 클릭 사이 딜레이 정밀 제어
- 브라우저 요소 인식(크롬 확장) — 좌표가 아니라 버튼/링크를 찾아 클릭, 페이지가 바뀌어도 안정적
- 페이지 로딩 자동 대기
- 매크로 파일 저장·불러오기 + 전역 단축키(F2 녹화 / F3 재생 / F4 반복)

## 사용법

1. 설치 후 ReWorld 계정으로 로그인합니다.
2. F2(또는 녹화 버튼)로 녹화를 시작하고, 자동화할 클릭을 실제로 수행한 뒤 다시 F2로 정지합니다.
3. F3(재생)으로 녹화한 클릭을 그대로 재생합니다. 반복 여부·속도·딜레이는 설정에서 조정합니다.
4. (선택) 브라우저 작업이면 크롬 확장을 설치해 연결하면 좌표 대신 버튼/링크를 인식해 안정적으로 클릭합니다.
5. (선택) 스케줄 탭에서 실행 시각을 예약하면 자리를 비워도 자동 실행됩니다.

## 시스템 요구사항

- Windows 10 / 11 (x64)
- 사용자 디렉터리 설치 → 관리자 권한 / UAC 불필요
- 자동 업데이트 — GitHub Release 채널 모니터링

## 라이선스

- **첫 실행 시 무료 체험** 자동 발급
- 정식 라이선스는 [reworld.kr/pricing](https://reworld.kr/pricing) 에서 구매
- 라이선스 관리: [reworld.kr/account](https://reworld.kr/account)

## 문의 / 버그 리포트

- 일반 문의: [reworld.kr/contact](https://reworld.kr/contact)
- 버그 / 기능 요청: [Issues](https://github.com/reworld-kr/ClickMacro/issues)

## 관련 링크

- [ClickMacro 제품 페이지](https://reworld.kr/apps/clickmacro)
- [ReWorld 앱 그리드](https://reworld.kr/apps)
- [이용약관](https://reworld.kr/legal/terms) / [개인정보처리방침](https://reworld.kr/legal/privacy)
