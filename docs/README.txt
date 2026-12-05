# PRJ-0066 배당 캘린더·알림 서비스 산출물

## 구성
- PRJ-0066_UI-설계서_v1.0.docx
- PRJ-0066_기능정의서_v1.0.docx
- PRJ-0066_API-설계서_v1.0.docx
- PRJ-0066_디자인-시스템_v1.0.docx
- 모바일 인터랙티브 프로토타입 디자인 시안용.html
- 모바일_화면_미리보기.png

## 실행
HTML 파일을 Chrome, Edge, Safari 등에서 열면 별도 설치 없이 실행됩니다. 하단 탭 이동, 종목/일정 등록, 월간 리포트, CSV 및 ICS 다운로드를 포함한 프론트엔드 컨셉입니다.

## 실제 저장소와의 경계
기준 저장소의 현재 구현은 Python CLI로 CSV 입력을 받아 예상액, 임박 알림 문구, 월별 합계, ICS를 생성합니다. 일정 자동 수집, 서버, 웹 API, 실제 푸시 전송은 구현되어 있지 않습니다. 본 산출물의 API와 모바일 앱 기능은 후속 제품화를 위한 설계 제안이며 실제 서버와 연결되지 않았습니다. 배당 데이터는 사용자가 직접 확인·입력해야 합니다.

## 참고
- 기준 프로젝트: https://github.com/jeong-jihyun/dividend-calendar-alerts
- UI/산출물 구조 참고: goodnotes-digital-planner/docs, kakao-emoticon-studio/docs
- 모바일 UI 패턴 참고: Figma Community Mobile Apps
