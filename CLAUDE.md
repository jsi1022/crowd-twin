# crowd-twin 서버

공연장 군중 안전 디지털 트윈의 서버 쪽 저장소. 전체 배경과 계획은 docs/HANDOFF.md 참고.

## 구조
- server/   C++ 수집 서버 (Boost.Asio)
- proto/    Protobuf 메시지 정의 (서버·Unity 공용)
- bots/     부하 테스트 봇
- docs/     프로토콜 문서, ADR, HANDOFF.md
- ai-log/   AI 사용 기록

## 명령
- 빌드: cmake -S . -B build && cmake --build build
- 테스트: ctest --test-dir build

## 규칙
- 소켓 처리, 패킷 파싱, DB 스키마, 감지 규칙은 직접 수정하지 말고 제안과 설명만 할 것
- 코드를 바꾸면 빌드와 테스트를 돌리고 결과를 보고할 것
- 큰 작업은 먼저 계획을 보여주고 확인받을 것
- 한국어로 답할 것
