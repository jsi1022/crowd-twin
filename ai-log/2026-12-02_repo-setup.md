# 2026-12-02 저장소 초기 세팅

## 시킨 것
- `~/crowd-twin` (WSL ext4) 에 폴더 구조 생성 (server/proto/bots/docs/ai-log + .gitkeep)
- `/mnt/d/crowd-twin-data/` 생성 (부하 테스트 로그·덤프·녹화 영상용, HDD)
- Downloads의 CLAUDE.md를 "## 나에 대해" 섹션 기준으로 분리
  - 팀 공용 → 저장소 루트 CLAUDE.md
  - 개인용 → 저장소 루트 CLAUDE.local.md (git 제외)
- HANDOFF.md → docs/HANDOFF.md
- .gitignore 작성 (build/, CLAUDE.local.md, C++/CMake, Unity 공통 항목)
- git init, gh CLI 설치, GitHub public 저장소 생성 + push
- main 브랜치 보호 (PR 필수, Approve 1명 이상)

## 결과
- 저장소: https://github.com/jsi1022/crowd-twin (public)
- 첫 커밋: a91235d "chore: 저장소 초기 구조, CLAUDE.md, HANDOFF"
- 브랜치 보호: required_pull_request_reviews(1), enforce_admins, 강제푸시/삭제 금지

## 검증
- 커밋 전 `git status`로 CLAUDE.local.md가 스테이징에서 빠진 것 확인
- `gh auth status`로 로그인 계정(jsi1022) 확인
- branch protection API 응답으로 required_approving_review_count=1 확인

## 수정/특이사항
- sudo 환경에 TTY가 없어 `apt install gh` 불가 → GitHub 릴리스 tarball을 받아
  `~/.local/bin`에 직접 설치 (root 권한 불필요), `.bashrc`에 PATH 추가
- `gh auth login`은 대화형이라 본인이 직접 실행 (디바이스 코드 인증)
- git 커밋 이메일: GitHub 공개 이메일 없음 → noreply 이메일을 제안했으나
  본인이 실제 이메일(lyansangil@gmail.com) 사용을 선택
- 팀원(이정원, 한민기) 초대는 GitHub 아이디를 받는 대로 진행 예정 (보류)
