# Avocet Forge 개발 계획서

릴리스별 목표는 [마일스톤](milestone.md)에, 주차별 작업과 단계별 완료 기준은 [개발 일정](schedule.md)에 있다.

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | Avocet Forge |
| 패키지명 | `avocet-forge` |
| 모듈명 | `forge` |
| CLI 명령어 | `avoforge` |
| 설정 파일 | `forge.avo` |
| 구현 언어 | Avocet |
| 지원 환경 | Windows, Linux, macOS |
| 프로젝트 유형 | 개발 환경 프로비저닝 및 빌드 자동화 패키지 |

## 2. 패키지 이름 후보

| 이름 | 의미 | 추천도 |
|---|---|---|
| **Avocet Forge** | 개발 환경 및 소프트웨어 제작 | ★★★★★ |
| Avocet Workbench | 통합 개발 작업 환경 | ★★★★☆ |
| Avocet Fabric | 여러 개발 도구와 작업의 통합 | ★★★★☆ |
| Avocet Foundry | 소프트웨어 생산 시스템 | ★★★★☆ |
| Avocet Bootstrap | 초기 개발 환경 구성 | ★★★☆☆ |
| Avocet Build | 소프트웨어 빌드 자동화 | ★★★☆☆ |
| Avocet Provision | 개발 환경 프로비저닝 | ★★★☆☆ |

`Bootstrap`이나 `Provision`은 개발 환경 설정에 한정된 인상을 주며, `Build`는 패키지 설치 및 시스템 설정 기능을 충분히 포괄하지 못한다.

따라서 **Avocet Forge**를 최종 명칭으로 권장한다. 단, 공개 패키지 등록 전 이름 중복 여부를 확인한다.

## 3. 개발 목적

소프트웨어 개발 과정에서 필요한 개발 환경 구성, 외부 프로그램 설치, 컴파일, 테스트 및 배포 작업을 하나의 Avocet 프로그램으로 정의하고 자동화할 수 있도록 한다.

기존의 다음 도구들이 담당하는 주요 기능을 통합적으로 제공하는 것을 목표로 한다.

- CMake
- GNU Make
- Ninja
- Shell Script
- PowerShell Script
- Ansible의 로컬 프로비저닝 기능
- Taskfile
- Just
- mise

별도의 복잡한 설정 언어 또는 DSL을 도입하지 않고, 일반적인 Avocet 언어 문법과 패키지 API를 사용한다.

## 4. 핵심 설계 원칙

- **간결성**: 반복적인 개발 작업을 최소한의 코드로 정의한다.
- **이식성**: 동일한 Avocet 코드로 여러 운영체제를 지원한다.
- **멱등성(Idempotency)**: 이미 설정된 개발 환경을 불필요하게 변경하지 않는다.
- **재현성(Reproducibility)**: 도구 및 의존성의 버전을 고정할 수 있다.
- **타입 안전성**: 문자열 기반 설정 대신 Avocet의 타입 시스템을 활용한다.
- **확장성**: 사용자 정의 설치 관리자, 빌드 도구 및 작업을 추가할 수 있다.
- **증분 실행**: 변경된 파일 및 작업만 다시 실행한다.
- **독립성**: Avocet 컴파일러의 핵심 언어 문법 변경을 최소화하고 독립적인 패키지로 개발한다.

## 5. 전체 시스템 아키텍처

```text
                    forge.avo
                        │
                        ▼
                Forge Project API
                        │
                        ▼
                 Execution Plan
                        │
              Dependency Graph (DAG)
                        │
                 Execution Engine
       ┌────────┬────────┼────────┬────────┐
       ▼        ▼        ▼        ▼        ▼
  Provision   Build    Process   File    Test
   Manager   Manager   Manager  Manager  Manager
       │        │        │
       ▼        ▼        ▼
     winget   Ninja    Native OS
     apt      CMake    Processes
     brew     MSVC
     uv       GCC
              Clang
```

Forge는 크게 두 가지 핵심 시스템으로 구성한다.

1. **Provisioning Engine**: 개발 환경을 원하는 상태로 구성한다.
2. **Build Engine**: 소프트웨어 빌드 및 작업 의존성을 관리한다.

두 시스템은 공통 실행 엔진, 작업 그래프, 플랫폼 추상화 계층을 사용한다.

## 6. 개발 환경 자동 설정 기능

### 6.1 프로그램 및 개발 도구 설치

다음과 같은 개발 도구를 통합 API로 설치하고 관리할 수 있도록 한다.

| 분류 | 지원 대상 |
|---|---|
| 언어 런타임 | Python, Node.js, Java, .NET |
| 컴파일러 | GCC, Clang, MSVC, Rust |
| 빌드 도구 | CMake, Make, Ninja, MSBuild |
| 개발 도구 | Git, LLVM, Wasmtime |
| Python 환경 | uv, pip, venv |
| 시스템 라이브러리 | OpenSSL, Boost, OpenCV, zlib |
| GPU 개발 환경 | CUDA Toolkit 등 |

목표 API 예시:

```avo
import forge

fn main() {
    forge.install("python")
    forge.install("cmake")
    forge.install("ninja")
    forge.install("git")
    forge.install("rust")
}
```

현재 호스트에 프로그램이 이미 설치되어 있고 요구 버전을 만족하는 경우 설치를 생략한다.

### 6.2 운영체제별 패키지 관리자

| 운영체제 | 지원 패키지 관리자 |
|---|---|
| Windows | WinGet, Scoop, Chocolatey |
| Ubuntu/Debian | APT |
| Fedora/RHEL | DNF |
| Arch Linux | Pacman |
| macOS | Homebrew |
| 플랫폼 공통 | 직접 다운로드 및 설치 |
| 언어별 | Cargo, uv, pip, npm |

WinGet은 명령행 기반 패키지 설치 기능을 제공하며, Visual Studio 설치 프로그램 역시 명령행 기반 설치 및 구성 요소 선택을 지원한다. Forge는 이러한 기존 기능을 내부 설치 백엔드로 활용한다. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/package-manager/winget/install?utm_source=chatgpt.com)

플랫폼별 직접 설치도 지원한다.

```avo
forge.apt.install(["build-essential", "libssl-dev"])
forge.winget.install("Kitware.CMake")
forge.brew.install("llvm")
```

### 6.3 플랫폼 자동 인식

```avo
if forge.os.is_windows() {
    forge.install("vs-build-tools")
}

if forge.os.is_linux() {
    forge.install("gcc")
}

if forge.os.is_macos() {
    forge.install("llvm")
}
```

다음과 같은 정보를 조회할 수 있도록 한다.

- 운영체제 및 버전
- CPU 아키텍처
- Linux 배포판
- WSL 환경 여부
- CPU 코어 수
- 가용 메모리
- 설치된 컴파일러
- 관리자 권한 여부
- CI 실행 환경 여부

WSL의 Linux 환경과 Windows 호스트 환경은 서로 구분하여 관리한다.

### 6.4 Visual Studio Build Tools 설치

Windows 기반 C/C++ 개발 환경에 필요한 구성 요소를 설치할 수 있도록 전용 API를 제공한다.

```avo
forge.msvc.install([
    "cpp-toolchain",
    "windows-sdk",
    "cmake",
    "msbuild"
])
```

내부적으로 다음 기능을 지원한다.

- 기존 Visual Studio 및 Build Tools 검색
- C/C++ 워크로드 설치
- Windows SDK 설치
- MSVC 버전 확인
- `cl.exe`, `link.exe`, `msbuild.exe` 검색
- `vswhere` 연동
- 개발자 명령 프롬프트 환경 초기화
- `INCLUDE`, `LIB`, `PATH` 환경 구성
- 관리자 권한 및 재부팅 필요 상태 처리

### 6.5 버전 관리

```avo
forge.install_version("python", "3.12.8")
forge.install_version("cmake", ">=3.28")
forge.install_version("ninja", ">=1.11")
```

지원 기능:

- 정확한 버전 지정
- 최소 및 최대 버전 지정
- 버전 범위 검사
- 설치된 버전 조회
- 복수 버전 설치 및 선택
- 프로젝트별 도구 버전 관리
- Lockfile 생성

운영체제 패키지 관리자가 특정 버전을 제공하지 않는 경우에는 임의로 다른 버전을 설치하지 않고 명확한 오류를 반환한다.

## 7. 빌드 시스템 기능

### 7.1 Makefile 기능 지원

| Makefile 기능 | Forge API |
|---|---|
| Target | `forge.task()` |
| Prerequisite | `forge.depends_on()` |
| Recipe | `forge.command()` |
| 변수 | Avocet 변수 |
| 조건문 | Avocet `if` |
| 반복문 | Avocet `for` |
| 함수 | Avocet `fn` |
| Wildcard | `forge.glob()` |
| `.PHONY` | `forge.phony()` |
| Pattern Rule | `forge.rule()` |
| 병렬 빌드 | `forge.parallel()` |
| 증분 빌드 | `forge.incremental()` |
| Include | Avocet 모듈 import |

예를 들어 다음과 같은 Makefile을 작성해야 하는 경우:

```makefile
build:
	cargo build --release

test: build
	cargo test

clean:
	cargo clean
```

Forge에서는 다음과 같이 표현한다.

```avo
import forge

fn project() -> forge.Project {
    return forge.project("example", [
        forge.task("build", [], [
            forge.command("cargo", ["build", "--release"])
        ]),

        forge.task("test", ["build"], [
            forge.command("cargo", ["test"])
        ]),

        forge.task("clean", [], [
            forge.command("cargo", ["clean"])
        ])
    ])
}
```

실행:

```bash
avoforge run build
avoforge run test
avoforge run clean
```

`test`를 실행하면 의존 작업인 `build`가 먼저 실행된다.

### 7.2 CMake 기능 지원

CMake가 제공하는 실행 파일, 정적·공유 라이브러리, 타깃별 빌드 설정 및 의존성 모델 등을 Forge의 빌드 모델로 제공한다. [CMake 4.5.1 Documentation](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html?utm_source=chatgpt.com)

| CMake 기능 | Forge API |
|---|---|
| `project()` | `forge.project()` |
| `add_executable()` | `forge.cpp.executable()` |
| `add_library()` | `forge.cpp.library()` |
| `target_include_directories()` | `forge.cpp.includes()` |
| `target_link_libraries()` | `forge.cpp.link()` |
| `target_compile_options()` | `forge.cpp.compile_options()` |
| `target_compile_definitions()` | `forge.cpp.defines()` |
| `find_package()` | `forge.find_package()` |
| `FetchContent` | `forge.fetch()` |
| `add_custom_command()` | `forge.command()` |
| `add_custom_target()` | `forge.task()` |
| `add_subdirectory()` | `forge.subproject()` |
| `configure_file()` | `forge.configure_file()` |
| `add_test()` | `forge.test()` |
| `install()` | `forge.deploy()` |
| CPack | `forge.package()` |
| Toolchain File | `forge.toolchain()` |
| Build Configuration | `forge.profile()` |

### 7.3 C/C++ 빌드

목표 API:

```avo
import forge

fn main() {
    var app = forge.cpp.executable("myapp")

    app.sources(forge.glob("src/**/*.cpp"))
    app.includes(["include"])
    app.standard("c++20")
    app.defines(["ENABLE_LOGGING"])
    app.link(["openssl", "zlib"])

    forge.build(app)
}
```

Forge는 운영체제 및 프로젝트 설정에 따라 적절한 컴파일러와 빌드 백엔드를 선택한다.

### 7.4 라이브러리 빌드

```avo
var core = forge.cpp.static_library("core")
core.sources(forge.glob("core/**/*.cpp"))

var engine = forge.cpp.shared_library("engine")
engine.sources(forge.glob("engine/**/*.cpp"))
engine.link_target(core)

var app = forge.cpp.executable("app")
app.sources(["main.cpp"])
app.link_target(engine)

forge.build(app)
```

지원 대상:

- 실행 파일
- 정적 라이브러리
- 동적 라이브러리
- Object Library
- Header-only Library
- 사용자 정의 빌드 타깃

또한 `public`, `private`, `interface` 의존성 가시성을 제공하여 라이브러리의 헤더, 컴파일 옵션 및 링크 요구 사항이 정확하게 전파되도록 한다.

### 7.5 기존 빌드 시스템 연동

기존 프로젝트를 Forge로 전환할 때 기존 CMakeLists.txt 또는 Makefile을 반드시 제거할 필요는 없다.

```avo
forge.cmake.build(".", "build")
forge.make.run(".", "all")
forge.cargo.build(".", "release")
forge.msbuild.build("app.sln")
forge.avocet.build(".")
```

초기에는 기존 빌드 시스템을 실행하는 어댑터를 지원하고, 이후 독립적인 빌드 그래프 및 타깃 모델을 구현한다.

### 7.6 빌드 프로파일

```avo
forge.profile("debug")
forge.profile("release")
forge.profile("release-with-debug-info")
```

사용자 정의 프로파일 기능도 제공한다.

- 최적화 수준
- 디버그 심볼
- 컴파일러 옵션
- 링커 옵션
- Sanitizer
- LTO
- 컴파일 정의
- 타깃 아키텍처

### 7.7 크로스 컴파일

```avo
forge.target("x86_64-pc-windows-msvc")
forge.target("aarch64-unknown-linux-gnu")
forge.target("wasm32-wasip2")
```

호스트 플랫폼과 빌드 타깃 플랫폼을 분리하여 처리한다. 아울러 컴파일러, SDK, Sysroot 및 링커 등을 명시적으로 지정할 수 있는 Toolchain 모델을 제공한다.

## 8. 작업 실행 엔진

### 8.1 의존성 그래프

모든 작업을 방향성 비순환 그래프(DAG)로 관리한다.

```mermaid
flowchart TD
    A[Setup] --> B[Configure]
    B --> C[Generate]
    C --> D[Compile]
    D --> E[Link]
    E --> F[Test]
    F --> G[Package]
```

핵심 기능:

- 위상 정렬
- 순환 의존성 검사
- 중복 실행 방지
- 작업 병렬 실행
- 작업 실패 전파
- 작업 취소
- 타임아웃
- 리소스 잠금
- 실패 후 재실행

### 8.2 증분 빌드

작업 실행 여부를 판단하기 위해 다음 정보를 사용한다.

- 입력 파일 해시
- 출력 파일 존재 여부
- 빌드 명령 및 옵션
- 컴파일러 버전
- 의존 작업의 결과
- 빌드에 영향을 주는 환경 변수
- 헤더 파일 의존성

```avo
forge.rule(
    "generate",
    ["schema.json"],
    ["generated/model.cpp"],
    [
        forge.command("python", ["generate.py"])
    ]
)
```

입력이나 실행 조건이 변경되지 않고 출력 파일이 유효할 경우 해당 작업을 생략한다.

컴파일러가 생성하는 dependency file 및 헤더 의존성 정보도 수집하여 정확한 증분 빌드를 지원한다.

### 8.3 병렬 실행

독립적인 작업을 동시에 실행하여 빌드 시간을 줄인다.

```bash
avoforge build --jobs 8
```

APT, WinGet 등 시스템 상태를 변경하는 패키지 설치 작업은 필요한 경우 직렬화하여 충돌을 방지한다.

### 8.4 빌드 백엔드

다음 두 가지 백엔드를 중점적으로 개발한다.

| 백엔드 | 역할 |
|---|---|
| Native | Avocet으로 구현한 자체 작업 실행 엔진 |
| Ninja | 대규모 C/C++ 빌드용 고성능 백엔드 |

Ninja는 상위 빌드 시스템이 생성한 상세 빌드 규칙을 효율적으로 실행하는 용도로 활용할 수 있다. [ninja-build.org](https://ninja-build.org/manual.html?utm_source=chatgpt.com)

Forge의 핵심 빌드 모델을 백엔드와 분리하여 동일한 `forge.avo` 프로젝트를 여러 백엔드로 실행할 수 있도록 한다.

## 9. 범용 개발 자동화 기능

### 9.1 프로세스 실행

```avo
forge.run("python", ["main.py"])
forge.run("cargo", ["test", "--release"])
forge.run("avocet", ["check"])
```

- 표준 입력 및 출력 처리
- 종료 코드 확인
- 환경 변수 전달
- 작업 디렉터리 지정
- 비동기 실행
- 프로세스 트리 취소
- 타임아웃
- 실행 결과 캡처

명령과 인자 배열을 분리하여 운영체제별 인자 이스케이프 문제와 셸 명령 주입 위험을 최소화한다.

### 9.2 파일 시스템 관리

```avo
forge.fs.mkdir("build")
forge.fs.copy("assets", "build/assets")
forge.fs.move("app.exe", "dist/app.exe")
forge.fs.remove("build")
forge.fs.write("config.txt", "MODE=release")
```

추가 지원 기능:

- 파일 검색 및 Glob 패턴
- 디렉터리 동기화
- 파일 해시 계산
- 템플릿 기반 파일 생성
- ZIP 및 TAR 압축·해제
- 심볼릭 링크 관리

파일 삭제 작업은 기본적으로 프로젝트에서 관리하는 경로에 한정한다.

### 9.3 환경 변수 관리

```avo
forge.env.set("BUILD_MODE", "release")
forge.env.prepend_path("tools/bin")
forge.env.load(".env")
```

프로젝트 및 자식 프로세스에 한정된 환경 변경을 기본으로 사용하고, 시스템 전체 환경 변수 변경은 명시적으로 요청한 경우에만 수행한다.

### 9.4 다운로드 및 외부 의존성 관리

```avo
forge.download_verified(
    download_url,
    "downloads/sdk.zip",
    expected_sha256
)

forge.archive.extract(
    "downloads/sdk.zip",
    "tools/sdk"
)
```

- HTTP 다운로드
- 다운로드 캐시
- SHA-256 무결성 검증
- 설치 프로그램 서명 검증
- Git 저장소 Clone 및 버전 고정
- 외부 프로젝트 소스 다운로드
- 네트워크 오류 재시도
- 오프라인 설치

### 9.5 Python 가상환경 관리

```avo
forge.install_version("python", "3.12")
forge.python.venv(".venv")

forge.python.requirements(
    ".venv",
    "requirements.txt"
)

forge.python.run(".venv", "main.py")
```

가상환경 생성, 의존성 설치 및 실행 파일 탐색에서 발생하는 Windows와 Linux의 경로 차이를 Forge가 처리한다.

## 10. 통합 개발 환경 설정 예제

다음은 Python과 C++를 함께 사용하는 프로젝트의 목표 설정 예제이다.

```avo
import forge

fn main() {
    // 개발 도구 설치
    forge.install_version("python", "3.12")
    forge.install_version("cmake", ">=3.28")
    forge.install("ninja")
    forge.install("git")

    // 운영체제별 개발 환경
    if forge.os.is_windows() {
        forge.msvc.install([
            "cpp-toolchain",
            "windows-sdk"
        ])
    }

    if forge.os.is_ubuntu() {
        forge.apt.install([
            "build-essential",
            "libssl-dev"
        ])
    }

    // Python 개발 환경
    forge.python.venv(".venv")
    forge.python.requirements(
        ".venv",
        "requirements.txt"
    )

    // C++ 빌드
    forge.cmake.configure(".", "build")
    forge.cmake.build("build")
    forge.cmake.test("build")
}
```

실제 프로비저닝 호출은 기존 상태를 조사하고 계획을 수립한 뒤 승인된 실행 단계에서 이루어지도록 설계한다. 설치 실패 시 이후 의존 작업은 실행하지 않는다.

## 11. CLI 설계

| 명령어 | 기능 |
|---|---|
| `avoforge init` | 기본 `forge.avo` 생성 |
| `avoforge doctor` | 개발 환경 및 도구 검사 |
| `avoforge plan` | 변경 예정 사항 출력 |
| `avoforge setup` | 개발 환경 구성 |
| `avoforge configure` | 빌드 환경 설정 |
| `avoforge build` | 프로젝트 빌드 |
| `avoforge test` | 테스트 실행 |
| `avoforge run <task>` | 지정한 작업 실행 |
| `avoforge clean` | 빌드 산출물 삭제 |
| `avoforge install` | 빌드 결과 설치 |
| `avoforge package` | 배포 패키지 생성 |
| `avoforge tasks` | 등록된 작업 목록 출력 |
| `avoforge graph` | 작업 의존성 그래프 출력 |
| `avoforge lock` | 도구 및 의존성 버전 고정 |

공통 옵션:

```bash
avoforge setup --dry-run
avoforge setup --locked
avoforge build --profile release
avoforge build --jobs 8
avoforge build --verbose
avoforge build --offline
```

`avoforge`는 별도 실행 파일로 제공하고, 라이브러리로 사용할 경우 CLI 없이도 Forge API에 접근할 수 있도록 한다.

## 12. 패키지 모듈 구조

```text
avocet-forge/
├── README.md
├── LICENSE
├── src/
│   ├── lib.avo
│   ├── cli.avo
│   ├── project.avo
│   ├── core/
│   │   ├── plan.avo
│   │   ├── graph.avo
│   │   ├── task.avo
│   │   ├── executor.avo
│   │   └── cache.avo
│   ├── system/
│   │   ├── platform.avo
│   │   ├── process.avo
│   │   ├── env.avo
│   │   └── filesystem.avo
│   ├── provision/
│   │   ├── installer.avo
│   │   ├── catalog.avo
│   │   ├── version.avo
│   │   ├── apt.avo
│   │   ├── winget.avo
│   │   ├── brew.avo
│   │   ├── msvc.avo
│   │   └── python.avo
│   ├── build/
│   │   ├── target.avo
│   │   ├── toolchain.avo
│   │   ├── profile.avo
│   │   ├── cpp.avo
│   │   ├── ninja.avo
│   │   ├── cmake.avo
│   │   ├── cargo.avo
│   │   └── avocet.avo
│   └── distribution/
│       ├── archive.avo
│       ├── package.avo
│       └── deploy.avo
├── examples/
│   ├── python-project/
│   ├── cpp-project/
│   ├── avocet-project/
│   └── cross-platform/
├── tests/
└── docs/
```

실제 패키지 매니페스트와 모듈 경로는 Avocet의 패키지 규격에 맞춰 확정한다.

## 13. Avocet 표준 라이브러리 연계

Forge를 최대한 Avocet 코드로 구현하기 위해 다음 기능의 기존 지원 여부를 먼저 조사한다.

| 구분 | 필요한 기능 |
|---|---|
| Process | 프로세스 생성, 대기, 종료, 출력 수집 |
| OS | 운영체제 및 아키텍처 조회 |
| Environment | 환경 변수 읽기 및 설정 |
| File | 파일 읽기, 쓰기, 복사, 삭제 |
| Path | 경로 결합, 정규화, 절대 경로 |
| HTTP | 다운로드, TLS, 스트리밍 |
| Crypto | SHA-256, 무결성 검증 |
| Archive | ZIP, TAR 압축 및 해제 |
| Concurrent | 병렬 작업, 취소, 타임아웃 |
| Serialization | JSON 등 상태 파일 처리 |

부족한 기능은 Forge 내부에 플랫폼별 우회 구현을 반복해서 추가하기보다, 범용성이 높은 기능에 한하여 Avocet 표준 라이브러리 또는 네이티브 런타임으로 보완한다.

빌드 자동화 정책, 버전 비교, 작업 그래프 및 스케줄러는 가능한 한 Avocet으로 구현하고, 운영체제 직접 접근이 필요한 기능만 네이티브 계층을 사용한다.

초기 지원 범위는 네이티브 실행 환경으로 한정한다. 시스템 패키지 설치 및 외부 프로세스 실행이 필요한 WASI 환경은 일반 네이티브 배포와 동일한 기능을 보장할 수 없으므로 별도 검토한다.

## 14. 상태 관리 및 재현성

```text
forge.avo
forge.lock
.forge/
├── state.json
├── cache/
├── downloads/
├── logs/
├── plans/
└── manifests/
```

`forge.lock`에는 다음 정보를 저장한다.

- 도구 이름 및 버전
- 플랫폼별 패키지 식별자
- 설치 관리자 종류
- 다운로드 URL
- 파일 체크섬
- 외부 프로젝트의 Git Commit
- 빌드 도구 및 Toolchain 정보

`.forge/state.json`에는 이전 작업의 실행 결과 및 입력·출력 파일 정보를 저장한다.

Lockfile은 요구 버전을 재현하는 데 사용하고, 실제 설치 여부는 저장된 상태만 신뢰하지 않고 호스트에서 다시 검사한다.

## 15. 보안 및 안정성

- 관리자 권한이 필요한 변경은 사전 승인 후 실행한다.
- 외부 다운로드의 체크섬 및 서명을 검증한다.
- 외부 명령 실행 시 인자 배열을 우선 사용한다.
- 셸 실행은 명시적으로 구분한다.
- 프로젝트 외부 파일 삭제 및 경로 이탈을 차단한다.
- 설치 실패 시 오류 코드와 로그를 제공한다.
- 자격 증명 및 비밀 환경 변수를 로그에 기록하지 않는다.
- 재부팅을 자동 수행하지 않고 필요 여부를 보고한다.
- 신뢰할 수 없는 `forge.avo` 파일을 자동 실행하지 않는다.
- `--dry-run`은 상태 변경 없이 실행 계획만 출력하도록 구현한다.

특히 Avocet 코드가 일반 프로그래밍 언어라는 점을 고려하여, 계획 수립 단계에서 임의의 프로세스 실행이나 파일 변경을 방지할 수 있는 구조를 검토해야 한다. 이러한 격리 기능이 구현되기 전까지는 신뢰할 수 있는 프로젝트만 실행하는 것을 지원 범위로 한다.

## 16. 테스트 및 완료 기준

| 테스트 항목 | 통과 기준 |
|---|---|
| 초기 환경 구성 | Windows 및 Ubuntu에서 동일한 프로젝트 구성 성공 |
| 멱등성 | 두 번째 실행에서 불필요한 재설치가 발생하지 않음 |
| 버전 관리 | 요구 버전 불일치 및 설치 불가 상태를 정확히 식별 |
| 작업 의존성 | 모든 선행 작업이 정확한 순서로 실행됨 |
| 순환 검사 | 순환 의존성을 실행 전에 탐지함 |
| 병렬 실행 | 독립 작업의 동시 실행 및 실패 전파 검증 |
| 증분 빌드 | 변경되지 않은 파일의 재컴파일 생략 |
| 헤더 변경 | 영향을 받는 소스만 재컴파일 |
| 오류 처리 | 설치 또는 빌드 실패 후 잘못된 후속 작업이 실행되지 않음 |
| 재현성 | 동일 Lockfile에 따른 도구 및 의존성 해석 결과 일치 |
| Dry Run | 시스템 및 프로젝트 상태 변경 없음 |
| 메모리 안전성 | 주요 실행 경로에서 메모리 누수 및 엄격 할당 감사 위반 없음 |

Avocet의 메모리 안전성 검증 체계를 활용하여 주요 E2E 테스트에 엄격 할당 감사도 적용하는 것을 권장한다.

## 17. 최종 목표

Avocet Forge의 최종 목표는 단순한 빌드 도구가 아닌 **범용 개발 자동화 플랫폼(General-purpose Development Automation Platform)** 을 구축하는 것이다.

새로운 개발자가 프로젝트를 Clone한 후 다음 명령만으로 개발 환경 구성, 빌드 및 테스트를 완료할 수 있도록 한다.

```bash
git clone <repository>
cd <project>

avoforge setup
avoforge build
avoforge test
```

장기적으로는 CMakeLists.txt, Makefile, setup.sh, setup.ps1, Taskfile 등의 주요 역할을 하나의 `forge.avo` 파일로 통합하는 것을 목표로 한다.
