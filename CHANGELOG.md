# Changelog

이 저장소의 변경 기록입니다. 형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 를 따릅니다.

## [Unreleased]

### Added

- FastAPI SSE 설계 문서 추가: 게이트웨이와 에이전트의 역할, SSE 일반 특성, 이벤트 초안, 유의사항 네 묶음, 구현 세션의 완료 확인 방법
- SSE 설계 문서의 HTML 판 추가 (`htmls/03-sse-fastapi.html`)
- 로그 시스템 설계 조사 기록 추가: 주제 8개, 자료 228건(논문 47·글 135·코드 저장소 46)의 기록과 색인
- 로그 테이블 설계 업무 프롬프트 추가 (`research/log-system/work-prompt.md`): 조사 결론을 설계 원칙 10묶음으로 담음
- 게이트웨이·에이전트 점검 업무 프롬프트 추가 (`prompts/gateway-role-audit.md`): API 소통, 로그, 예외 처리, 에러 코드 분배
- 채팅 맥락과 경로 판단 설계 문서 추가 (`04-chat-context-routing.md`): 설계 의도 다섯 가지, 원본 저장과 토큰 예산 압축, 의도 판단 출력의 신호 여섯 칸, 반복·맴돌기·불만을 세는 규칙, 프롬프트 예시 두 개
- 채팅 맥락과 경로 판단 설계 문서의 HTML 판 추가 (`htmls/04-chat-context-routing.html`)
- 채팅창 시안 추가 (`htmls/05-chat-window-mock.html`): 생각하는 중, 답변 받는 중(SSE), 다시 검토 선택지 상태를 직접 눌러 볼 수 있는 페이지 한 장
- 채팅창 시안 제작 기록 추가 (`05-chat-window-mock.md`): 만든 순서, 색 변수, 화면 구조, 상태 함수, 전체 코드

### Changed

- README 를 저장소 전체 소개로 다시 씀: 문서 01~05 와 HTML 판, 조사 기록과 업무 프롬프트, 채팅 서버 요약·용어·범위 추가

## [0.2.0] - 2026-11-18

### Added

- RAG 파이프라인에 sparse 가 없는 환경 절 추가: 키워드 조합 검색이 어휘 일치가 아닌 이유, 한국어 띄어쓰기에 따른 BGE-M3 토큰 겹침 실측, ParadeDB 0.24.0 공백 제거 2-gram BM25 색인과 질의, 색인 권한이 없을 때의 대안
- 용어에 2-gram 추가

### Changed

- Sparse(q1) 를 말하는 자리마다 sparse 가 없으면 BM25 가 맡는다고 적음
- 1차 검색 절에 BGE-M3 sparse 가 한국어 띄어쓰기에 약하다는 주의 추가
- 확인하지 못한 것과 근거에 ParadeDB SQL 미실행, dense 유사도 미측정, 참고 논문 2편 추가

## [0.1.0] - 2026-11-18

### Added

- 청킹 전 문서 형태(정본) 정리: 정본의 네 요소, 메타데이터와 블록 형태, 후처리, 청킹 전 검사
- RAG 파이프라인 정리: 질의 재작성, 하이브리드 검색, RRF, 리랭킹, 컨텍스트 조립, 생성 검사, 평가, 파라미터 초기값
