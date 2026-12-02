# CNC-MES 개발 히스토리

메인 서버 재작성 전 보존본 · 2026-12-02

| 시기 | 버전 | 변경 내용 |
| --- | --- | --- |
| 2026-10-26 | 초기 설계 | 사내 LAN에서 중앙 ASP.NET Core 서버, SQLite, SignalR, Windows 작업자 클라이언트를 연결하는 구조를 설계했다. |
| 2026-10-30 | v1.3.7~1.4.0 | 시각적 공정 편집, 장비별 작업 흐름, 보조 작업자 지시, 대시보드 연동을 확장했다. |
| 2026-11-02~04 | v1.4.1~1.6.4 | 자동 저장·복원, 공정 템플릿, 타임라인, 불변 작업 단위와 계획·실행 이력 분리, 과거 작업 조회, 실행·배포 수정이 들어갔다. |
| 2026-12-01 | v1.7.0~1.7.2 | WorkHub를 중앙 서버의 /workhub/에 통합했다. SignalR 주소, 성공 후 입력 초기화, 대용량 도면 업로드 제한을 수정했다. |
| 2026-12-02 | v1.7.3 | 작업지시 중복 처리, 클라이언트 후공정 API의 서버 주소, 채팅 실패 처리, 웹 파일 갱신 및 API fallback을 수정했다. MAIN의 현재 채팅 경로와 이전 채팅 POST 경로를 동일한 저장 코드에 연결했다. |

## 보존 범위와 복원 방법

- 기준 Git 커밋은 c96766c이며, ZIP은 해당 커밋 이후의 로컬 변경과 신규 WorkHub 소스를 포함한 작업 트리 스냅샷이다.
- ZIP을 별도 폴더에 풀고 src의 서버 및 Windows 클라이언트 프로젝트를 .NET 8 SDK로 빌드할 수 있다. 최신 실행 패키지의 서버 버전은 1.7.3이고 작업자 클라이언트의 개별 버전은 1.7.0이다.
- ZIP에는 소스, 프로젝트 문서, 검증 스크립트가 들어 있다. 운영 DB, 현장 도면·첨부, 로그, 기존 실행 패키지, 로컬 Git 설정과 자격 증명은 제외했다.

## 검증 범위

임시 DB에서 작업지시 등록·조회, DXF 업로드·다운로드, 채팅 송신·조회와 작업자 클라이언트 통신을 검증했다. 서버 재시작 후 작업과 후공정 완료 기록이 유지됐다. 현장 운영 서버 교체, 실제 브라우저·작업자 화면의 전체 연동, 자유형 워크플로우의 중앙 서버 저장은 완료 확인이 없다.

## Git 커밋 기록

- c96766c · 2026-11-04 · fix(packaging): 각 전용 폴더별 bat 파일 배치(1_중앙_서버_실행/2_현장_작업자_클라이언트) 및 CP949 인코딩 오류 수정 (v1.6.4)
- 4324896 · 2026-11-04 · fix(workflow): 클라이언트 실행 시 화면 멈춤(프리징) 및 빈 화면 가이드 노출 수정, 1_서버실행.bat 포트 충돌 방지 (v1.6.3)
- 0542026 · 2026-11-03 · feat(workflow): 부품별 진행 작업 분리, 계획확정/작업완료 분리, 과거작업 다차원 검색 구현 (v1.6.2)
- 4afa474 · 2026-11-03 · bump: 버전 v1.6.1 업데이트 및 단독 클린 배포 패키지 구성
- 78968e1 · 2026-11-03 · feat(workflow): 노드점 상하좌우 자유 연결, 상세창 타임라인 시작위치 정렬 및 접기/펼치기 토글, 해상도별 버튼 잘림 방지 최적화 (v1.6.0)
- 5b5ded6 · 2026-11-03 · chore(version): bump title & logo version label to v1.6.0
- f1e9f25 · 2026-11-03 · feat(workflow): v1.6.0 overhaul workflow storage architecture to immutable job-unit, debounce auto-save, decoupled edges, plan versions & execution histories
- 5e175cb · 2026-11-03 · feat(v1.5.4): 4-way node connection ports (top/bottom/left/right), fixed screen-space timeline ruler drag, anti-flicker smart diffing, and dedicated fast realtime chat sync
- 72af606 · 2026-11-03 · feat(v1.5.3): toast notification popup for workorders/notices/chats, manual F5 refresh button, auto-polling toggle, and timeline ruler interval adjustment
- 0ca0fb0 · 2026-11-03 · feat(v1.5.2): fix template dialog responsive bottom buttons and enable multi-template loading on canvas
- b1e239a · 2026-11-02 · feat(v1.5.1): timeline interval zoom controls, dismissable empty workflow prompt, and material size/spec inheritance from first node
- dd561b4 · 2026-11-02 · feat(v1.5.0): preserve node layout on timeline arrange, dynamic timeline ruler base, and auto-fit 16:00 base time
- dcb9ca1 · 2026-11-02 · feat(v1.4.9): title group boxes, node duplicate selection, subworker live dashboard, timeline ruler guides
- 5086b8e · 2026-11-02 · feat(v1.4.8): auto start/end time on status change and node double-click edit dialog
- 39f199a · 2026-11-02 · feat(v1.4.7): add template save/load, fixed 5 fields with auto-time, and resolution-adaptive layouts
- 85a916c · 2026-11-02 · feat(v1.4.6): add probecard workflow template, custom detail fields, and timeline layout alignment
- e80e70f · 2026-11-02 · feat(v1.4.5): decouple classic view with backup, add realtime autosave & recovery, restore always-visible chat window, and fix menu margin
- e4bc33c · 2026-11-02 · feat(v1.4.4): add issue documentation dialog, node issue history tracking, and fix control menu clipping
- 88fde20 · 2026-11-02 · fix(v1.4.3): fix login form clipping, detail panel alignment & auto-scroll, card docking Z-order, and seed admin account with login guide
- 36b2ac4 · 2026-11-02 · feat(v1.4.2): add multi-node drag selection, batch edit machines/status, and bump version to v1.4.2
- 3032c81 · 2026-11-02 · feat(v1.4.1): improve context menu visibility, add workflow confirmation badge & button, add bottom history toggle, bump version to v1.4.1
- cb86724 · 2026-10-30 · feat(v1.4.0): editable dropdown for node title with classic process presets, version bump to v1.4.0
- c063dfe · 2026-10-30 · chore(release): bump version to v1.3.9 across all server, client, and package scripts
- 4865962 · 2026-10-30 · feat(v1.3.8): edge disconnect capability, workflow status step progression with live dashboard sync, clean menu layout
- 99768dd · 2026-10-30 · fix(v1.3.8): pixel-perfect top bar alignment, 5 distinct status buttons per design spec, multi-lane multi-machine workflow support, and enhanced empty state button readability
- 2a8ff32 · 2026-10-30 · feat(v1.3.8): classic live machine view, multi-machine workflow with subworker direction, 4 status buttons, active chat & notices
- 2442acc · 2026-10-30 · feat: complete workflow enhancements, server integration, subworker task dispatch, and UI readability polish per spec
- 5cf2539 · 2026-10-30 · feat: complete visual workflow client overhaul v1.3.7 per integrated design spec
- a621ab0 · 2026-10-30 · feat: CNC-MES v1.3.7 release, stitch UI overhaul and modal fix
