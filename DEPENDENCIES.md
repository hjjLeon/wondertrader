# WonderTrader 依赖库安装说明

WonderTrader 项目依赖以下第三方库：

- boost 1.72
- rapidjson 1.1.0
- spdlog 1.9.2
- nanomsg 1.1.5

## 本地编译依赖库安装

### Ubuntu/Debian 系统

```bash
# 安装系统包管理器中的依赖（可能版本与要求不完全一致）
sudo apt-get update
sudo apt-get install libboost-all-dev libnanomsg-dev

# rapidjson 和 spdlog 可能需要从源码安装特定版本
```

### 从源码编译安装依赖库

```bash
# 创建依赖库目录
mkdir ~/wt_deps && cd ~/wt_deps

# 下载并编译 boost 1.72
wget https://boostorg.jfrog.io/artifactory/main/release/1.72.0/source/boost_1_72_0.tar.gz
tar -xzf boost_1_72_0.tar.gz
cd boost_1_72_0
./bootstrap.sh
./b2 -j4
sudo ./b2 install
cd ..

# 下载并安装 rapidjson 1.1.0
git clone https://github.com/Tencent/rapidjson.git
cd rapidjson
git checkout v1.1.0
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make -j4
sudo make install
cd ../..

# 下载并安装 spdlog 1.9.2
git clone https://github.com/gabime/spdlog.git
cd spdlog
git checkout v1.9.2
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_CXX_STANDARD=17
make -j4
sudo make install
cd ../..

# 下载并编译 nanomsg 1.1.5
wget https://github.com/nanomsg/nanomsg/archive/1.1.5.tar.gz
tar -xzf 1.1.5.tar.gz
cd nanomsg-1.1.5
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make -j4
sudo make install
cd ../..
```

## ARM64 交叉编译依赖库安装

在 x86 主机上为 ARM64 架构交叉编译 WonderTrader 时，需要 ARM64 版本的依赖库。

### 方法一：使用多架构系统包（推荐）

```bash
# 安装 ARM64 交叉编译依赖包
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
sudo apt-get install libboost-all-dev:arm64 libnanomsg-dev:arm64

# 注意：某些库可能没有提供 ARM64 架构的二进制包，需要手动编译
```

### 方法二：手动交叉编译依赖库

```bash
# 创建 ARM64 依赖库目录
mkdir ~/wt_deps_arm64 && cd ~/wt_deps_arm64

# 设置交叉编译工具链
export CC=aarch64-linux-gnu-gcc
export CXX=aarch64-linux-gnu-g++

# 交叉编译 boost 1.72
wget https://boostorg.jfrog.io/artifactory/main/release/1.72.0/source/boost_1_72_0.tar.gz
tar -xzf boost_1_72_0.tar.gz
cd boost_1_72_0

# 修改 tools/build/src/engine/build.sh，将 gcc 改为 aarch64-linux-gnu-gcc
# 或者使用以下方法：
./bootstrap.sh
echo "using gcc : arm : aarch64-linux-gnu-g++ ;" > ~/user-config.jam
./b2 --user-config=~/user-config.jam toolset=gcc-arm cxxflags=-fPIC -j4
sudo ./b2 --user-config=~/user-config.jam toolset=gcc-arm cxxflags=-fPIC install --prefix=/usr/aarch64-linux-gnu
cd ..

# 交叉编译 rapidjson 1.1.0
git clone https://github.com/Tencent/rapidjson.git
cd rapidjson
git checkout v1.1.0
mkdir build && cd build
cmake .. -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_INSTALL_PREFIX=/usr/aarch64-linux-gnu
make -j4
sudo make install
cd ../..

# 交叉编译 spdlog 1.9.2
git clone https://github.com/gabime/spdlog.git
cd spdlog
git checkout v1.9.2
mkdir build && cd build
cmake .. -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_INSTALL_PREFIX=/usr/aarch64-linux-gnu -DCMAKE_CXX_STANDARD=17
make -j4
sudo make install
cd ../..

# 交叉编译 nanomsg 1.1.5
wget https://github.com/nanomsg/nanomsg/archive/1.1.5.tar.gz
tar -xzf 1.1.5.tar.gz
cd nanomsg-1.1.5
mkdir build && cd build
cmake .. -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_INSTALL_PREFIX=/usr/aarch64-linux-gnu
make -j4
sudo make install
cd ../..
```

## 配置 WonderTrader 项目使用自定义依赖库路径

在编译 WonderTrader 时，如果依赖库安装在非标准路径，需要告知 CMake：

```bash
# 对于本地编译
cmake -DCMAKE_PREFIX_PATH="/path/to/your/deps" ..

# 对于 ARM64 交叉编译
cmake -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_PREFIX_PATH="/usr/aarch64-linux-gnu" \
  -DCROSS_COMPILE_ARCH=aarch64 ..
```

## Docker 环境中安装依赖

项目提供了 Dockerfile，可以使用 Docker 环境来避免依赖安装问题：

```bash
cd docker
docker build -t wondertrader -f Dockerfile_ubt .
docker run -it -v $(pwd)/../:/home/wondertrader wondertrader
```