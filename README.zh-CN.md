# AstraDev（银河工坊）

[English](README.md) | [简体中文](README.zh-CN.md)

**面向具身智能开发者的全流程工具体系。**

[![最新版本](https://img.shields.io/github/v/release/GalaxyGeneralRobotics/astradev?label=release)](https://github.com/GalaxyGeneralRobotics/astradev/releases)
[![许可证](https://img.shields.io/badge/license-proprietary-blue)](#许可证)

> 本仓库只存放发布说明和预编译二进制，不包含源代码。所有下载物均附在
> [Releases](https://github.com/GalaxyGeneralRobotics/astradev/releases) 页面。

## 这是什么

AstraDev（银河工坊）是面向具身智能开发者的全流程工具体系，贯通数据采集与模型训练、
算法与应用开发、仿真与真机验证、系统集成与部署运维，支撑具身智能从研发到落地。

开发者可以使用底层接口自行实现算法，也可以组合通用能力、工具和拓展组件完成业务目标。

- 一条产品版本线覆盖银河通用 G 系列、S 系列与 ET 系列，机型差异由 AstraDev 内部承担。
- 银河通用 G、S 系列基于 GBS（Galbot Base System）构建。
  **当前版本仅支持 GBS 1.18.3。** ET 系列的软件包自带其运行所需的运行库。
- 为「被集成」而设计：应用以库的形式链接 AstraDev，对同一台机器人的并发控制由
  AstraDev 内部仲裁，不留给集成方自行协调。

## 软件包

每个 Release 都附带以下目标平台的 Debian 包。产物命名格式为
`<包名>_<版本>~<发行版代号>_<架构>.deb`。

| 目标 | 架构 | 系统 | 生产包 | 开发包 |
| --- | --- | --- | --- | --- |
| 银河通用 G / S 系列 | arm64 | Ubuntu 20.04 (focal) | `astradev-sdk` | `astradev-sdk-dev` |
| 银河通用 G / S 系列 | arm64 | Ubuntu 24.04 (noble) | `astradev-sdk` | `astradev-sdk-dev` |
| 银河通用 ET 系列 | arm64 | Ubuntu 22.04 (jammy) | `astradev-sdk-et` | `astradev-sdk-et-dev` |

- **生产包**负责运行面：共享库、资源文件、CLI、daemon 与 Python 模块。第三方
  运行库由目标系统提供；ET 包自带其运行所需的第三方运行库。
- **开发包**在运行面之外增加头文件、CMake 配置和示例，供 C++ 开发使用。它不带
  第三方运行库和第三方头文件，这些由开发机自己的工具链提供。
- 生产包与开发包安装到同一前缀，不能共存。
- 银河通用 G / S 系列软件包基于 GBS 1.18.3 构建，当前版本仅支持该版本。

## 安装

```sh
sudo dpkg -i astradev-sdk_<版本>~<发行版代号>_<架构>.deb
source /opt/astradev-galbot-local/setup.bash
```

软件包不会写入系统级环境变量；每个使用 AstraDev 的 shell 都需要 source
`setup.bash`。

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

`CMakeLists.txt`：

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

这一行应放进 `toolchain.cmake`。

`main.cpp`：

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

在包含这两个文件的目录中构建：

```sh
cmake -B build -DCMAKE_PREFIX_PATH=/opt/astradev-galbot-local
cmake --build build
```

## 文档与支持

完整文档见 [developer.galbot.com](https://developer.galbot.com/)。每个版本的变更
见对应的 Release Notes。

- 打包或安装问题：在本仓库提交 Issue。
- AstraDev 获取与技术支持：联系银河通用。

## 版本

AstraDev 遵循语义化版本（`MAJOR.MINOR.PATCH`）：不兼容的接口变更升 MAJOR，
向下兼容的新功能升 MINOR，向下兼容的修复升 PATCH。本次发布为 `1.0.0`，是首个
稳定版本，接口自此保持稳定。

## 许可证

AstraDev 是银河通用机器人（Galbot, Inc.）的专有软件。
Copyright (c) 2023-2026 Galbot. All rights reserved.

二进制依据与银河通用签署的相关许可协议提供使用。未经授权的复制、再分发或披露
均被禁止。
