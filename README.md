# 交叉编译指南

## 交叉编译器

交叉编译器是一种特殊的编译器，它**在一个平台（主机平台）上运行，却能生成另一个不同架构或操作系统（目标平台）的可执行代码**。例如，在 x86 架构的 Linux 电脑上编译出能在 ARM 架构的嵌入式设备（如路由器、手机）上运行的程序，就需要交叉编译器。

解决“不同硬件/系统之间的程序移植问题”：  

- 目标平台（如嵌入式设备、手机）可能资源有限（CPU 弱、内存小），无法直接在其上编译程序。  
- 交叉编译器让开发者在性能强大的主机上完成编译，再将生成的代码部署到目标平台。  

常见的交叉编译器包括：

1. **GNU 交叉编译器（最常用）**  
   基于 GCC（GNU 编译器集合）构建，支持几乎所有主流架构，命名通常包含“目标平台-编译器名”，例如：  
   - `arm-linux-gnueabihf-gcc`：在 x86 主机上，为 32 位 ARM 架构的 Linux 系统编译（带硬件浮点支持）。  
   - `aarch64-linux-gnu-gcc`：为 64 位 ARM（AArch64）架构的 Linux 系统编译。  
   - `x86_64-w64-mingw32-gcc`：在 Linux 或 macOS 上，为 64 位 Windows 系统编译（MinGW 工具链）。  
   - `mipsel-linux-gnu-gcc`：为小端模式（little-endian）的 MIPS 架构 Linux 系统编译。  

   通常通过包管理器安装（如 Ubuntu 用 `apt install gcc-arm-linux-gnueabihf`），或手动编译定制版本。

2. **Clang/LLVM 交叉编译器**  
   以 Clang 为前端的跨平台编译器，支持多架构，相比 GCC 编译速度更快，错误提示更友好。用法类似 GCC，例如：  
   - `clang --target=arm-linux-gnueabihf`：指定目标平台为 ARM Linux。  

3. **特定平台专用工具链**  
   - **Android NDK**：包含针对 ARM、x86 等架构的交叉编译器，用于编译 Android 原生（C/C++）程序。  
   - **iOS 交叉编译器**：基于 Clang，用于在 macOS 上编译 iOS 应用的底层代码（需配合 Xcode）。  
   - **嵌入式厂商工具链**：如 TI（德州仪器）、NXP 等厂商为自家芯片（如 ARM Cortex-M 系列）提供的专用交叉编译器。  

4. **其他工具链**  
   - `mingw-w64`：专注于从 Linux/macOS 交叉编译 Windows 程序，支持 32/64 位。  
   - `osxcross`：在 Linux 上交叉编译 macOS/iOS 程序的工具链。  

## Linaro GCC

Linaro GCC 是由 **Linaro 组织** 优化和维护的 GCC（GNU 编译器集合）版本，主要面向 **ARM 架构** 的处理器，专注于提升在嵌入式系统、移动设备（如手机、平板电脑）和服务器等 ARM 平台上的编译性能与代码效率。

1. **ARM 架构优化**：相比官方 GCC，Linaro GCC 针对 ARM 处理器（如 Cortex-A 系列、AArch64 架构）进行了深度优化，包括指令调度、内存访问效率、浮点运算等，能生成更高效的机器码，提升程序运行性能。
2. **兼容性与标准化**：基于官方 GCC 源码开发，保持与 GCC 接口的兼容性，同时遵循 Linaro 制定的优化标准，确保在不同 ARM 芯片（如高通、联发科、华为海思等厂商的处理器）上的稳定性。
3. **面向嵌入式与移动场景**：广泛用于 Android 系统、嵌入式 Linux 设备的开发，许多芯片厂商和设备制造商（如高通、三星）会基于 Linaro GCC 定制自己的编译器工具链。

与官方 GCC 的区别：

- 官方 GCC 支持全平台（x86、ARM、MIPS 等），但对特定架构的优化较通用；官方 GCC 本身并不直接提供预编译的交叉编译器二进制包，而是以源码形式发布（需自行编译交叉编译工具链）。
- Linaro GCC 专注于 ARM 架构，优化更深入，更适合 ARM 平台的高性能需求。

如果需要为 ARM 设备编译程序，且追求代码效率，Linaro GCC 是常用的选择之一。

Linaro 官网提供了多个版本的预编译交叉编译器下载，其格式如下：

| 文件名 | 主机架构 (你正在运行的平台) | 目标架构 (你编译代码的平台) | 主要内容与用途 |
|--- |--- |--- |--- |
| **gcc-linaro-11.3.1-2022.06-x86_64_arm-linux-gnueabihf.tar.xz** | `x86_64` | `arm` (32位) | **主交叉编译器**：在64位x86电脑上，编译生成32位ARM硬浮点程序。 |
| **gcc-linaro-11.3.1-2022.06-aarch64_arm-linux-gnueabihf.tar.xz** | `aarch64` | `arm` (32位) | **特殊的交叉编译器**：在ARM 64位电脑上，编译生成32位ARM硬浮点程序。 |
| **runtime-gcc-linaro-11.3.1-2022.06-arm-linux-gnueabihf.tar.xz** | 不适用 (目标设备) | `arm` (32位) | **目标设备运行时库**：程序在**目标ARM设备**上运行所需的基础库。 |
| **sysroot-glibc-linaro-2.34-2022.06-arm-linux-gnueabihf.tar.xz** | 不适用 (用于编译时链接) | `arm` (32位) | **目标系统根文件系统**：编译时需要的**头文件和库文件**，与目标设备上的库对应。 |

理解这些组件如何协同工作很重要：

- **编译时 (On your PC)**：你使用**主交叉编译器** (`gcc-linaro-11.3.1-2022.06-x86_64_arm-linux-gnueabihf`)，并可能需要**Sysroot** (`sysroot-glibc-linaro-2.34-2022.06-arm-linux-gnueabihf`) 里的头文件和库来正确编译和链接你的代码。
- **运行时 (On the ARM device)**：编译好的程序在目标ARM设备上执行时，需要依赖**Runtime库** (`runtime-gcc-linaro-11.3.1-2022.06-arm-linux-gnueabihf`) 和Sysroot中对应的库文件。通常，这些库需要预先安装在目标设备上。

简单来说：

- **`x86_64_arm-linux-gnueabihf`**：是你**主要使用的工具**。
- **`aarch64_arm-linux-gnueabihf`**：用在**特定主机环境**（ARM 64位主机）。
- **`runtime`**：是程序**在开发板上运行**时需要的。
- **`sysroot`**：是程序**在电脑上编译**时需要的。

对于绝大多数在x86_64电脑上为ARM设备交叉编译的场景，你通常只需要下载并安装**主交叉编译器** (`gcc-linaro-11.3.1-2022.06-x86_64_arm-linux-gnueabihf.tar.xz`) 即可开始工作。其他组件在更复杂或特定的部署场景下才会用到。

## sysroot

`sysroot`（系统根目录）是交叉编译中的一个关键概念，用于模拟目标平台的文件系统结构，解决“主机平台与目标平台环境差异”的问题。其核心作用是：**让交叉编译器在编译和链接时，能正确找到目标平台的头文件、库文件等系统资源，而非误用到主机平台的资源**。

交叉编译的核心矛盾是：编译器运行在主机平台（如 x86 Linux），但要生成目标平台（如 ARM Linux）的代码。而目标平台的系统资源（头文件、库）与主机平台往往不兼容，例如：

- 主机的 `/usr/include` 是 x86 架构的头文件，目标平台是 ARM 架构，头文件可能存在差异（如硬件相关的定义）。
- 主机的 `/lib` 是 x86 库文件，无法被 ARM 程序链接。

如果没有 `sysroot`，交叉编译器可能会错误地使用主机的系统资源，导致编译出的程序在目标平台上无法运行（如头文件不匹配、链接了错误架构的库）。

`sysroot` 的具体作用：

1. **统一目标平台资源路径**  
   `sysroot` 本质是一个目录，其内部结构完全模拟目标平台的根目录（`/`），包含目标平台的：
   - 头文件（如 `sysroot/usr/include` 对应目标平台的 `/usr/include`）。
   - 库文件（如 `sysroot/lib`、`sysroot/usr/lib` 对应目标平台的 `/lib`、`/usr/lib`）。
   - 其他系统资源（如 `sysroot/etc` 中的配置模板）。

2. **告诉编译器“去哪里找目标资源”**  
   交叉编译器（如 `arm-linux-gnueabihf-gcc`）会通过 `--sysroot=路径` 选项识别 `sysroot` 目录，编译时自动从 `sysroot` 下查找头文件和库，而非主机的 `/` 目录。例如：

   ```bash
   # 指定 sysroot 为 ./arm-sysroot，编译器会从该目录下查找目标平台资源
   arm-linux-gnueabihf-gcc --sysroot=./arm-sysroot main.c -o main
   ```

以下是典型场景：

- **嵌入式开发**：目标设备（如 ARM 开发板）的系统文件（头文件、库）通常需要提前拷贝到主机的 `sysroot` 目录（可通过 `scp` 从目标设备复制，或通过 Buildroot、Yocto 等工具生成）。
- **跨系统编译**：例如在 Linux 上交叉编译 Windows 程序时，`sysroot` 会包含 Windows 平台的头文件（如 `windows.h`）和库（如 `kernel32.dll` 的静态链接版本）。

`sysroot` 是交叉编译中的“目标平台环境模拟器”，通过模拟目标平台的文件系统结构，确保编译器能正确获取目标平台的头文件、库等资源，避免因主机与目标平台的环境差异导致编译错误或程序无法运行。没有 `sysroot`，交叉编译器几乎无法正确工作。

既然 `sysroot` 这么重要，为什么我没有指定 `sysroot`，程序照样正确编译运行了呢？

```bash
arm-linux-gnueabihf-gcc main.c -o main # it works
```

答案在于主交叉编译器中，已经内置了一个基本的 `sysroot`，通过观察Linaro 官网中提供的交叉编译器和 `sysroot` 文件大小及其内容可以发现，主交叉编译器完全包含了一份 `sysroot`，因此即使没有显式指明 `sysroot`，交叉编译器通常也会自动处理。

可以通过选项查看 `sysroot` 的路径。

```bash
$ aarch64-linux-gnu-gcc -print-sysroot
/opt/cross-compile/toolchains/gcc-linaro-11.3.1-2022.06-x86_64_aarch64-linux-gnu/bin/../aarch64-linux-gnu/libc
```

如果要执行大量库的编译到特定环境，最好指定 `sysroot` 到单独的目录中，当编译完成时，将 `sysroot` 中的库复制到运行平台中。不会污染所有的交叉编译环境。

## Makefile

Makefile 是 **指导 `make` 工具如何编译和链接代码** 的配置文件，核心作用是定义源码的编译规则、依赖关系和执行顺序，让复杂项目的构建流程（从源码到可执行文件）自动化。

其核心特点和功能包括：

1. **定义依赖关系**：明确指定“目标文件（如可执行文件、中间.o文件）依赖哪些源文件或其他文件”，例如“`app` 依赖 `main.o` 和 `utils.o`”。
2. **定义编译命令**：针对每个目标，写明如何从依赖文件生成它的命令（如 `gcc -c main.c -o main.o`），避免手动重复输入编译指令。
3. **自动化构建**：`make` 工具会读取 Makefile，自动检查文件修改时间（仅重新编译修改过的文件），并按规则执行编译、链接，提升效率。
4. **支持多目标**：可定义多个目标（如 `all` 编译项目、`clean` 清理编译产物、`install` 安装文件），通过 `make 目标名` 触发对应操作（如 `make clean`）。

简单示例（编译 `main.c` 和 `utils.c` 生成 `app`）：

```makefile
# 目标：最终可执行文件 app，依赖 main.o 和 utils.o
app: main.o utils.o
    gcc main.o utils.o -o app  # 生成 app 的命令（行首需用 Tab 缩进）

# 目标：main.o，依赖 main.c
main.o: main.c
    gcc -c main.c -o main.o

# 目标：utils.o，依赖 utils.c
utils.o: utils.c
    gcc -c utils.c -o utils.o

# 目标：clean，无依赖，用于清理编译产物
clean:
    rm -f app main.o utils.o
```

使用时只需在 Makefile 所在目录执行 `make`（默认执行第一个目标 `app`），或 `make clean` 清理文件，无需手动执行每一步编译命令。

## configure

`configure` 是 Unix/Linux 系统中源码编译安装软件时的关键脚本，主要作用是**检查系统环境并生成适配当前系统的编译配置**，为后续的 `make`（编译）和 `make install`（安装）做准备。它是开源软件中 “自动配置”（Autotools）工具链的核心组件之一。

其核心功能包括：

1. **环境检查**：验证编译器（如 gcc）、依赖库、系统特性等是否满足编译要求。
2. **参数配置**：允许用户通过命令行选项自定义编译参数，例如指定安装路径（`--prefix`）、启用/禁用功能（`--enable-xxx`/`--disable-xxx`）、指定依赖库路径（`--with-xxx`）等。
3. **生成 Makefile**：根据检查结果和用户配置，生成用于编译的 `Makefile`，确保 `make` 命令能正确执行。

使用时通常在源码目录执行 `./configure [选项]`，完成后再运行 `make` 和 `make install`。通过 `./configure --help` 可查看该脚本支持的所有选项。

## pkg-config

pkg-config 全称为 Package Configuration，它是一个命令行工具。其核心作用是查询系统中已安装库的**编译选项**（如头文件路径）和**链接选项**（如库文件路径、库名），并将这些选项直接提供给编译器（如 gcc）或链接器（如 ld），避免开发者手动查找和输入复杂路径。

简单来说，没有 pkg-config 时，需要写这样的编译命令：

```bash
gcc main.c -o app -I/usr/include/gtk-3.0 -L/usr/lib64 -lgtk-3
```

有了 pkg-config 后，只需简化为:

```bash
gcc main.c -o app `pkg-config --cflags --libs gtk+-3.0`
```

### 工作原理

pkg-config 依赖 **.pc 配置文件** 实现功能，整个流程分3步：

1. **定位 .pc 文件**：pkg-config 会从默认路径（如 `/usr/lib/pkgconfig`、`/usr/share/pkgconfig`）或 `PKG_CONFIG_PATH` 环境变量指定的路径中，查找目标库的 `.pc` 文件（如 `gtk+-3.0.pc`）。
2. **解析 .pc 文件**：`.pc` 文件是文本格式，包含库的关键信息，例如：
   - `Name`：库的名称（如 gtk+-3.0）
   - `Version`：库的版本号
   - `Cflags`：编译时需要的参数（如 `-I/usr/include/gtk-3.0`）
   - `Libs`：链接时需要的参数（如 `-L/usr/lib64 -lgtk-3`）
3. **输出参数**：根据用户指定的选项（如 `--cflags` 或 `--libs`），提取 `.pc` 文件中的对应内容并输出，供编译器/链接器使用。

### 常用命令与选项

pkg-config 的命令格式为 `pkg-config [选项] 库名`，最常用的选项如下：

| 选项          | 功能说明                                  | 示例（以 gtk+-3.0 为例）                  |
|---------------|-------------------------------------------|-------------------------------------------|
| `--cflags`    | 输出编译所需参数（头文件路径等）          | `pkg-config --cflags gtk+-3.0`            |
| `--libs`      | 输出链接所需参数（库路径、库名等）        | `pkg-config --libs gtk+-3.0`              |
| `--cflags --libs` | 同时输出编译和链接参数（最常用组合）    | `pkg-config --cflags --libs gtk+-3.0`     |
| `--version`   | 查看 pkg-config 自身版本                  | `pkg-config --version`                    |
| `--modversion`| 查看指定库的版本                          | `pkg-config --modversion gtk+-3.0`        |
| `--exists`    | 检查指定库是否已安装（无输出，通过 exit code 判断） | `pkg-config --exists gtk+-3.0` |
| `--list-all`  | 列出系统中所有已找到的 .pc 文件对应的库   | `pkg-config --list-all`                   |

### 搜索路径

当 `PKG_CONFIG_PATH` 未设置时，pkg-config 会从系统默认路径搜索 `.pc` 文件。这些默认路径是编译 pkg-config 时内置的，可通过以下方法查看：

```bash
$ pkg-config --variable pc_path pkg-config
/usr/local/lib/x86_64-linux-gnu/pkgconfig:/usr/local/lib/pkgconfig:/usr/local/share/pkgconfig:/usr/lib/x86_64-linux-gnu/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig
```

除此之外，也可以启用调试模式，pkg-config 会输出搜索 `.pc` 文件时检查的所有路径（包括默认路径和 `PKG_CONFIG_PATH` 中的路径）：  

```bash
PKG_CONFIG_DEBUG_SPEW=1 pkg-config --cflags some-library  # 替换为任意库名（即使不存在也可）
```

在输出的日志中，会看到类似 `Looking for some-library.pc in ...` 的行，其中包含所有搜索路径。  

`PKG_CONFIG_PATH` 本身没有“默认值”，是一个用户可自定义的环境变量，默认情况下（未手动设置时）通常是空值（或未定义）。当安装第三方库后，若其 `.pc` 文件放在系统默认路径中，无需设置 `PKG_CONFIG_PATH`；若放在自定义路径，则需要通过 `export PKG_CONFIG_PATH=...` 设置环境变量，将自定义路径添加进去。pkg-config 会先搜索 `PKG_CONFIG_PATH` 中的路径，再搜索系统默认路径。

`PKG_CONFIG_LIBDIR` 用于**覆盖系统默认的 .pc 文件搜索路径（而非追加）**。若设置了该变量，pkg-config 将仅从 `PKG_CONFIG_LIBDIR` 指定的路径中搜索 `.pc` 文件，忽略默认路径和 `PKG_CONFIG_PATH`。例如，交叉编译时，系统可能存在 X86 或 ARM等多版本库，通过设置该变量，可以强制指定某个版本的 .pc 文件路径，否则会引起链接错误。

`PKG_CONFIG_DEBUG_SPEW` 启用调试模式，输出 pkg-config 搜索 `.pc` 文件的详细过程（如 “正在检查哪个路径”“是否找到文件” 等），用于排查 “库找不到” 的问题。

```bash
export PKG_CONFIG_DEBUG_SPEW=1  # 启用调试
pkg-config --cflags gtk+-3.0    # 此时会输出详细搜索日志
```

## CMake

CMake 是一款**跨平台的构建系统生成工具**，它不直接编译代码，而是通过解析 `CMakeLists.txt` 配置文件，生成适用于不同平台的构建文件（如 Linux 的 Makefile、Windows 的 Visual Studio 项目、macOS 的 Xcode 项目等），再由对应平台的构建工具（如 `make`、VS 编译器）执行实际编译。  
核心作用：解决跨平台项目的构建兼容性问题，让开发者用统一的配置语法编写构建规则。

CMake 相比 make 的优点如下：

1. **跨平台性**：  
   - make 依赖 Makefile，语法与 Unix 系统强绑定，在 Windows 上兼容性差；  
   - CMake 可生成多平台构建文件（Makefile、VS 项目等），一份 `CMakeLists.txt` 适配多系统。  

2. **简化复杂项目配置**：  
   - Makefile 需手动定义依赖关系和编译命令，大型项目维护困难；  
   - CMake 提供高层抽象语法（如 `add_executable`、`target_link_libraries`），自动处理依赖关系和编译选项，降低配置复杂度。  

3. **支持多种构建工具**：  
   - make 仅能执行 Makefile；  
   - CMake 可生成针对 `make`、Ninja、Xcode、VS 等工具的构建文件，灵活适配不同开发环境。  

4. **模块化与扩展性**：  
   - CMake 内置大量模块（如查找依赖库的 `find_package`），支持自定义模块，便于复用配置逻辑；  
   - Makefile 无模块化机制，复用性差。  

### CMake 交叉编译

交叉编译时，CMake 通过指定“目标平台工具链文件”来配置交叉编译器和系统环境，步骤如下：  

1. **创建工具链文件**（如 `arm-toolchain.cmake`），定义目标平台参数：  

   ```cmake
   # 指定目标系统（如 Linux）
   set(CMAKE_SYSTEM_NAME Linux)
   # 指定目标架构（如 ARM）
   set(CMAKE_SYSTEM_PROCESSOR arm)
   # 指定交叉编译器前缀
   set(CROSS_COMPILE arm-linux-gnueabihf-)
   # 交叉编译器路径
   set(CMAKE_C_COMPILER ${CROSS_COMPILE}gcc)
   set(CMAKE_CXX_COMPILER ${CROSS_COMPILE}g++)
   # 指定 sysroot 路径（目标平台系统根目录）
   set(CMAKE_SYSROOT /path/to/arm-sysroot)
   # 链接时使用的目标平台库路径
   set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
   set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
   ```  

2. **使用工具链文件生成构建文件**：  
   在项目根目录执行 CMake，通过 `-DCMAKE_TOOLCHAIN_FILE` 指定工具链文件：  

   ```bash
   # 创建构建目录并进入
   mkdir build && cd build
   # 生成 Makefile（针对 ARM 平台）
   cmake -DCMAKE_TOOLCHAIN_FILE=../arm-toolchain.cmake ..
   # 编译
   make
   ```  

3. **输出结果**：  
   编译产物（可执行文件或库）为目标平台（如 ARM）格式，可直接部署到对应设备运行。  

## 环境配置最佳实践

建议采用这样的目录结构来管理交叉编译环境：

```sh
/opt/cross-compile/
├── toolchains/
│   └── gcc-linaro-11.3.1-2022.06-x86_64_arm-linux-gnueabihf/
├── sysroots/
│   └── arm-linux-gnueabihf/          # 主sysroot
│       ├── usr/
│       │   ├── include/              # 所有依赖的头文件
│       │   └── lib/                  # 所有依赖的库文件
│       └── lib/
├── build/
│   ├── libraryB/                     # 编译依赖B的工作目录
│   └── projectA/                     # 编译项目A的工作目录
└── runtime/
    └── arm-linux-gnueabihf/          # 目标设备运行时文件
```

```shell
export TOOLCHAIN_DIR="/opt/cross-compile/toolchains/gcc-linaro-11.3.1-2022.06-x86_64_arm-linux-gnueabihf"
export SYSROOT_DIR="/opt/cross-compile/sysroots/arm-linux-gnueabihf"
export PATH="$TOOLCHAIN_DIR/bin
$PATH"

export CC="arm-linux-gnueabihf-gcc"
export CXX="arm-linux-gnueabihf-g++"
export CFLAGS="--sysroot=$SYSROOT_DIR"
export CXXFLAGS="--sysroot=$SYSROOT_DIR"
export LDFLAGS="--sysroot=$SYSROOT_DIR"
```

## 交叉编译范例

当我们交叉编译软件 A 时，需要递归的交叉编译其所有依赖。通常情况下，依赖库有如下三种主流形式：

- 使用 Makefile 脚本直接构建
- 使用 Autotools 脚本构建
- 使用 CMake 构建
