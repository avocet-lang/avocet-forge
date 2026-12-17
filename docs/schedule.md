# Avocet Forge 단계별 개발 일정

릴리스별 목표는 [마일스톤](milestone.md)에서 확인할 수 있다. 프로젝트 범위와 공통 테스트 기준은 [개발 계획서](development-plan.md)에 있다.

## Phase 0 — 기반 기능 조사 및 설계

**Week 1**

- [ ] Avocet 표준 라이브러리의 시스템 API 조사
- [ ] 외부 프로세스 실행 기능 검증
- [ ] 패키지 구조 및 모듈 설계
- [ ] `Project`, `Task`, `Command`, `Resource` 타입 설계
- [ ] CLI와 라이브러리 역할 분리
- [ ] 오류 및 실행 결과 모델 정의

## Phase 1 — Core Execution Engine

**Week 2–3**

- [ ] 프로세스 실행 및 결과 수집
- [ ] 파일 시스템 관리
- [ ] 플랫폼 감지
- [ ] 환경 변수 관리
- [ ] DAG 기반 작업 실행
- [ ] 작업 의존성 및 순환 검사
- [ ] 타임아웃, 취소, 로깅
- [ ] `plan`, `run`, `tasks` CLI 구현

**완료 기준:** 기본적인 Makefile 형태의 작업 및 의존성을 Avocet 코드로 작성하고 실행할 수 있어야 한다.

## Phase 2 — Environment Provisioning

**Week 4–5**

- [ ] 설치 관리자 공통 인터페이스
- [ ] 도구 이름 및 플랫폼별 패키지 매핑
- [ ] WinGet Adapter
- [ ] APT Adapter
- [ ] Python 설치 및 가상환경
- [ ] Visual Studio Build Tools 설치
- [ ] CMake, Ninja, Git 설치
- [ ] 설치 상태 및 버전 확인
- [ ] 멱등성 검증
- [ ] `doctor`, `setup` CLI 구현

**완료 기준:** 초기 Windows 및 Ubuntu 개발 환경에서 필요한 개발 도구를 `forge.avo` 하나로 설치할 수 있어야 한다.

## Phase 3 — Incremental Build System

**Week 6–7**

- [ ] 파일 해시 및 변경 감지
- [ ] 입력 및 출력 파일 관리
- [ ] 증분 실행
- [ ] 병렬 작업 스케줄러
- [ ] 사용자 정의 빌드 규칙
- [ ] Pattern Rule
- [ ] 빌드 상태 캐시
- [ ] Ninja Backend

**완료 기준:** Makefile의 일반적인 파일 기반 빌드 및 증분 빌드 기능을 대체할 수 있어야 한다.

## Phase 4 — C/C++ Build System

**Week 8–10**

- [ ] C/C++ 타깃 모델 구현
- [ ] GCC, Clang, MSVC Toolchain
- [ ] 실행 파일 및 라이브러리 빌드
- [ ] 헤더 및 링크 의존성 관리
- [ ] 컴파일러 옵션 전파
- [ ] Debug/Release 프로파일
- [ ] 크로스 컴파일
- [ ] CMake 프로젝트 연동
- [ ] `compile_commands.json` 생성

**완료 기준:** 일반적인 다중 라이브러리 C/C++ 프로젝트를 Forge의 타깃 모델만으로 빌드할 수 있어야 한다.

## Phase 5 — Reproducibility and Distribution

**Week 11–12**

- [ ] 도구 및 의존성 Lockfile
- [ ] 다운로드 및 빌드 캐시
- [ ] 오프라인 모드
- [ ] 테스트 실행 및 결과 보고
- [ ] 빌드 산출물 설치
- [ ] ZIP/TAR 패키징
- [ ] CI 환경 통합
- [ ] GitHub Actions 예제

## Phase 6 — Platform Expansion and Stabilization

**Week 13–14**

- [ ] macOS 및 Homebrew 지원
- [ ] 추가 Linux 패키지 관리자 지원
- [ ] Windows, Linux, macOS 통합 테스트
- [ ] 성능 최적화
- [ ] 보안 검토
- [ ] API 안정화
- [ ] 사용자 가이드 작성
- [ ] 예제 프로젝트 완성

위 일정은 Avocet에서 필요한 표준 라이브러리 기능이 확보되어 있다는 전제의 초기 개발 일정이며, 런타임 확장 범위에 따라 조정한다.
