# AstraDev

[English](README.md) | [简体中文](README.zh-CN.md)

**An end-to-end toolchain for embodied-AI developers.**

[![Latest release](https://img.shields.io/github/v/release/GalaxyGeneralRobotics/astradev?label=release)](https://github.com/GalaxyGeneralRobotics/astradev/releases)
[![License](https://img.shields.io/badge/license-proprietary-blue)](#license)

> This repository hosts release notes and prebuilt binaries only. Source code is
> not distributed here. Download artifacts from
> [Releases](https://github.com/GalaxyGeneralRobotics/astradev/releases).

## What is AstraDev

AstraDev (银河工坊) is an end-to-end toolchain for embodied-AI developers. It
spans data collection and model training, algorithm and application
development, simulation and real-robot validation, and system integration,
deployment and operations, supporting embodied-AI work from research to
production.

Developers can implement their own algorithms through the low-level
interfaces, or combine the built-in capabilities, tools and extension
components to meet their business goals.

- One product line covers the Galbot G series, S series and ET series; model
  differences are handled inside AstraDev.
- The Galbot G and S series build on Galbot Base System (GBS).
  **This release supports GBS 1.18.3 only.** ET series packages bundle the
  runtime libraries they need.
- Designed to be embedded: applications link AstraDev as a library, and
  simultaneous control of one robot is arbitrated inside AstraDev rather than
  left to the integrator.

## Packages

Each release attaches Debian packages for the following targets. Assets are
named `<package>_<version>~<codename>_<arch>.deb`.

| Target | Arch | OS | Production package | Development package |
| --- | --- | --- | --- | --- |
| Galbot G / S series | arm64 | Ubuntu 20.04 (focal) | `astradev-sdk` | `astradev-sdk-dev` |
| Galbot G / S series | arm64 | Ubuntu 24.04 (noble) | `astradev-sdk` | `astradev-sdk-dev` |
| Galbot ET series | arm64 | Ubuntu 22.04 (jammy) | `astradev-sdk-et` | `astradev-sdk-et-dev` |

- The **production** package contains the runtime: shared libraries, resources,
  CLI, daemon and Python modules. Third-party runtime libraries come from the
  target system; the ET package bundles the runtime libraries it needs.
- The **development** package adds headers, CMake package configuration and
  examples for C++ development. It does not carry third-party libraries or
  headers; those come from your build toolchain.
- Both variants install to the same prefix and cannot coexist.
- Galbot G / S packages are built against GBS 1.18.3; this release supports
  that version only.

## Install

```sh
sudo dpkg -i astradev-sdk_<version>~<codename>_<arch>.deb
source /opt/astradev-galbot-local/setup.bash
```

The packages intentionally write no system-wide environment entries; you must
source `setup.bash` in every shell that uses AstraDev.

### Python

```python
from astradev_lib import core

core.initialize()
print(core.get_version(), core.is_running())

identity = core.description.get_identity_info()
hardware = core.description.get_hardware_info()
software = core.description.get_software_info()

print(identity)
print(len(hardware.sensors), "sensors")
print(software.os_version)
```

### C++

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)

# AstraDev links runtime libraries that exist only on the target robot
# (CUDA, NvBufSurface, embosa). They are not present on a development host
# and are only needed at run time, so allow unresolved symbols in shared
# libraries. Put this line in toolchain.cmake.
set(CMAKE_EXE_LINKER_FLAGS_INIT "${CMAKE_EXE_LINKER_FLAGS_INIT} -Wl,--allow-shlib-undefined")

project(myapp LANGUAGES CXX)

find_package(AstraDevCore CONFIG REQUIRED)
find_package(AstraDevMotion CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE
  AstraDevCore::astradev_core
  AstraDevMotion::astradev_motion
)
```

`main.cpp`:

```cpp
#include <iostream>

#include "core/core.hpp"
#include "motion/motion.hpp"

int main() {
  auto core = astradev_core::Core::Create();
  const auto initialized = core->Initialize();
  if (!initialized) {
    std::cerr << "Core initialization failed: " << initialized.message
              << '\n';
    return 1;
  }

  std::cout << "AstraDev " << core->Version()
            << ", running: " << core->IsRunning() << '\n';

  const auto hardware = core->GetDescription().GetHardwareInfo();
  std::cout << "Sensors: " << hardware.sensors.size() << '\n';

  astradev_motion::Motion motion;
  const auto motion_ready = motion.Initialize(core);
  if (!motion_ready) {
    std::cerr << "Motion initialization failed: " << motion_ready.message
              << '\n';
    core->Close();
    return 2;
  }
  std::cout << "Candidate tools: "
            << motion.GetSupportedToolList().size() << '\n';

  const auto closed = motion.Close();
  core->Close();
  return closed ? 0 : 3;
}
```

Build from the directory containing both files:

```sh
cmake -B build -DCMAKE_PREFIX_PATH=/opt/astradev-galbot-local
cmake --build build
```

## Documentation and support

Full documentation is available at
[developer.galbot.com](https://developer.galbot.com/). Each release note lists
the changes in that version.

- Packaging or installation problems: open an issue in this repository.
- AstraDev access and technical support: contact Galbot.

## Versioning

AstraDev follows Semantic Versioning (`MAJOR.MINOR.PATCH`): incompatible
interface changes bump MAJOR, backward-compatible features bump MINOR, and
backward-compatible fixes bump PATCH. This release is `1.0.0`, the first stable
release; interfaces are stable from this version.

## License

AstraDev is proprietary software of Galbot, Inc.
Copyright (c) 2023-2026 Galbot. All rights reserved.

The binaries are provided for use under the applicable Galbot license agreement.
Unauthorized copying, redistribution or disclosure is prohibited.
