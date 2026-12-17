# Avocet Forge

**Define your environment. Build your software. Automate your workflow.**

Avocet Forge is a cross-platform development environment provisioning,
build, and task automation system powered by the Avocet programming language.

Avocet Forge는 개발 환경 구성, 소프트웨어 빌드, 테스트 및 배포를
Avocet 언어로 자동화하기 위한 범용 개발 자동화 패키지이다.

Python, CMake, Ninja, Visual Studio Build Tools 등의 개발 도구 설치부터
복잡한 빌드 파이프라인까지 하나의 `forge.avo` 파일로 관리하는 것을 목표로 한다.

> **Project Status:** In development.
> 아래의 API 및 CLI는 구현 예정인 목표 인터페이스이다.

## Features

- Cross-platform development environment provisioning
- Automatic software installation and version management
- Dependency-based task execution
- Parallel and incremental builds
- C/C++ executable and library builds
- Compiler and toolchain management
- Cross-compilation
- File and process management
- Reproducible development environments
- Testing, packaging, and deployment
- Integration with existing build systems
- Custom tasks and extensible providers

## Why Avocet Forge?

기존 소프트웨어 프로젝트에서는 개발 환경 설정 및 빌드 자동화를
위해 다양한 언어와 설정 파일을 사용한다.

| Traditional Tool | Avocet Forge |
|---|---|
| Shell Script | Avocet functions |
| PowerShell | Cross-platform system API |
| Makefile | Task and dependency graph |
| CMakeLists.txt | Native build target API |
| Taskfile | Task execution engine |
| Ansible | Environment provisioning |
| Manual installation | Automatic tool installation |

Avocet Forge는 이러한 도구들의 주요 기능을 별도의 DSL 없이
Avocet 언어의 변수, 함수, 조건문, 반복문 및 타입 시스템을 활용하여 제공한다.

기존 빌드 시스템과의 연동도 지원하여 점진적인 전환이 가능하도록 한다.

## Quick Start

프로젝트 초기화:

```bash
avoforge init
```

`forge.avo` 파일에 개발 환경을 정의한다.

```avo
import forge

fn main() {
    forge.install("python")
    forge.install("cmake")
    forge.install("ninja")
    forge.install("git")
}
```

개발 환경을 확인하고 구성한다.

```bash
avoforge doctor
avoforge plan
avoforge setup
```

이미 설치된 프로그램이 요구 조건을 만족하는 경우 설치를 생략한다.

## Development Environment

### Cross-platform Setup

```avo
import forge

fn main() {
    forge.install_version("python", "3.12")
    forge.install_version("cmake", ">=3.28")
    forge.install("ninja")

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

    if forge.os.is_macos() {
        forge.brew.install("llvm")
    }
}
```

### Python Environment

```avo
forge.install_version("python", "3.12")

forge.python.venv(".venv")

forge.python.requirements(
    ".venv",
    "requirements.txt"
)

forge.python.run(".venv", "main.py")
```

### Environment Variables

```avo
forge.env.set("BUILD_MODE", "release")
forge.env.prepend_path("tools/bin")
```

환경 변수 변경은 기본적으로 프로젝트 및 자식 프로세스에 적용된다.

## Task Automation

작업과 작업 간 의존성을 Avocet 코드로 정의한다.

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

등록된 작업을 실행한다.

```bash
avoforge run build
avoforge run test
avoforge run clean
```

`test` 작업은 선행 작업인 `build`가 성공한 후 실행된다.

독립적인 작업은 병렬로 실행할 수 있다.

## Build System

### C/C++ Executable

```avo
import forge

fn main() {
    var app = forge.cpp.executable("myapp")

    app.sources(forge.glob("src/**/*.cpp"))
    app.includes(["include"])
    app.standard("c++20")
    app.defines(["ENABLE_LOGGING"])

    forge.build(app)
}
```

```bash
avoforge build --profile release
```

### Static and Shared Libraries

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

### Incremental Build

```avo
forge.rule(
    "generate",
    ["schema.json", "generate.py"],
    ["generated/model.cpp"],
    [
        forge.command("python", ["generate.py"])
    ]
)
```

입력 파일, 빌드 명령 및 도구 버전의 변경을 검사하여
필요한 작업만 다시 실행한다.

### Existing Build Systems

기존 빌드 시스템을 사용하는 프로젝트와의 연동을 지원한다.

```avo
forge.cmake.build(".", "build")
forge.make.run(".", "all")
forge.cargo.build(".", "release")
forge.msbuild.build("app.sln")
forge.avocet.build(".")
```

기존 CMakeLists.txt 또는 Makefile을 제거하지 않고도
Forge를 개발 환경 구성 및 통합 빌드 도구로 사용할 수 있다.

### Parallel Build

```bash
avoforge build --jobs 8
```

### Cross-compilation

```bash
avoforge build --target aarch64-unknown-linux-gnu
avoforge build --target wasm32-wasip2
```

크로스 컴파일에는 해당 타깃을 지원하는 Toolchain과 SDK가 필요하다.

## Supported Platforms

| Platform | Package Manager | Toolchain |
|---|---|---|
| Windows | WinGet, Visual Studio Installer | MSVC, Clang |
| Ubuntu / Debian | APT | GCC, Clang |
| Fedora | DNF | GCC, Clang |
| Arch Linux | Pacman | GCC, Clang |
| macOS | Homebrew | Apple Clang, LLVM |
| WSL | Linux package managers | GCC, Clang |

초기 개발에서는 Windows와 Ubuntu를 우선 지원한다.

## CLI Reference

| Command | Description |
|---|---|
| `avoforge init` | Initialize a project |
| `avoforge doctor` | Check the development environment |
| `avoforge plan` | Preview planned changes |
| `avoforge setup` | Provision the development environment |
| `avoforge configure` | Configure the build environment |
| `avoforge build` | Build the project |
| `avoforge test` | Run tests |
| `avoforge run <task>` | Execute a task |
| `avoforge tasks` | List available tasks |
| `avoforge graph` | Show the dependency graph |
| `avoforge clean` | Clean build artifacts |
| `avoforge install` | Install build artifacts |
| `avoforge package` | Create distribution packages |
| `avoforge lock` | Lock dependency and tool versions |

### Common Options

```bash
avoforge setup --dry-run
avoforge setup --locked
avoforge build --profile release
avoforge build --jobs 8
avoforge build --offline
avoforge build --verbose
```

## Architecture

```mermaid
flowchart TD
    A[forge.avo] --> B[Forge Project API]
    B --> C[Execution Planner]
    C --> D[Dependency Graph]
    D --> E[Execution Engine]

    E --> F[Provisioning Engine]
    E --> G[Build Engine]
    E --> H[Task Runner]

    F --> I[WinGet / APT / Homebrew]
    G --> J[Native / Ninja / CMake]
    H --> K[Process / Filesystem / Environment]
```

Forge는 다음과 같은 핵심 시스템으로 구성된다.

- **Execution Engine**: 작업 계획 및 실행 관리
- **Provisioning Engine**: 개발 환경 구성 및 도구 설치
- **Build Engine**: 컴파일 및 빌드 관리
- **Dependency Graph**: 작업 의존성 및 실행 순서 관리
- **Cache Manager**: 증분 빌드 및 다운로드 캐시
- **Platform Adapter**: 운영체제별 기능 추상화

## Project Structure

```text
my-project/
├── forge.avo
├── forge.lock
├── src/
├── tests/
├── build/
└── .forge/
    ├── state.json
    ├── cache/
    ├── downloads/
    └── logs/
```

- `forge.avo`: 프로젝트의 개발 환경 및 작업 정의
- `forge.lock`: 도구 및 외부 의존성 버전 고정
- `.forge/`: 작업 상태, 캐시 및 실행 로그

## Design Principles

- **Simplicity** — Express complex workflows with minimal code.
- **Type Safety** — Leverage the Avocet type system.
- **Portability** — Support multiple operating systems.
- **Idempotency** — Avoid unnecessary environment changes.
- **Reproducibility** — Provide predictable development environments.
- **Performance** — Support parallel and incremental execution.
- **Extensibility** — Support custom providers and build backends.
- **Security** — Require explicit approval for privileged operations.

## Roadmap

릴리스별 목표와 주차별 작업은 [마일스톤](docs/milestone.md)과 [개발 일정](docs/schedule.md)에서 확인할 수 있다.

## Contributing

Contributions are welcome.

- Platform adapters
- Package manager providers
- Compiler and toolchain support
- Build system integration
- Performance improvements
- Tests and examples
- Documentation

## Related Projects

- [Avocet Programming Language](https://github.com/avocet-lang/avocet)
- [CMake](https://cmake.org/)
- [Ninja](https://ninja-build.org/)
- [GNU Make](https://www.gnu.org/software/make/)

## License

To be determined.

---

**Avocet Forge — One language. One workflow. Every platform.**