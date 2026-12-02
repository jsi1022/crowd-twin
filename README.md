# crowd-twin

공연장·축제장 군중 수만 명을 Unity로 시뮬레이션하고, 실시간 서버가 구역별 밀도·흐름을 받아 위험을 감지하고, 기록을 저장해 리플레이하는 디지털 트윈 프로젝트.

취업용 기술 증명 프로젝트입니다 (서비스 출시 목적 아님). 자세한 배경·계획·성공 기준은 [docs/HANDOFF.md](docs/HANDOFF.md) 참고.

## 상태

현재 초기 세팅 단계. MVP 목표는 2026년 2월 말 (시뮬 1만 명 → 규칙 기반 위험 감지 → 웹 대시보드 히트맵 → 10분 리플레이).

## 기술 스택

- 서버: C++ (Boost.Asio, CMake)
- 메시지: Protobuf (서버·Unity 공용)
- 저장소: Redis (실시간), MySQL (시계열·사건 로그)
- 관측: Prometheus/Grafana
- 클라이언트: Unity 6 LTS (C#)

## 구조

```
server/   C++ 수집 서버 (Boost.Asio)
proto/    Protobuf 메시지 정의 (서버·Unity 공용)
bots/     부하 테스트 봇
docs/     프로토콜 문서, ADR, HANDOFF.md
ai-log/   AI 사용 기록
```

## 빌드 / 테스트

```
cmake -S . -B build && cmake --build build
ctest --test-dir build
```

## 팀

| 이름 | 담당 |
|---|---|
| 정상일 | 수집 서버, 감지 엔진, 시계열 DB, 리플레이, Unity 연결부, 부하 테스트 |
| 이정원 | Unity 군중 시뮬레이션 코어, 시나리오, 구역 통계 생성 |
| 한민기 (백업) | 모캡 → 무대 아바타 (선택 모듈) |
