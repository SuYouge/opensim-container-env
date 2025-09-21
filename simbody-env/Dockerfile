# 使用 Ubuntu 24.04 作为基础镜像
FROM ubuntu:24.04

# 设置环境变量以避免交互式提示
ENV DEBIAN_FRONTEND=noninteractive

# 安装必要的依赖包
RUN apt-get update && \
    apt-get install -y \
    build-essential \
    wget \
    git \
    cmake \
    liblapack-dev \
    freeglut3-dev \
    libxi-dev \
    libxmu-dev \
    libx11-dev \
    libgl1-mesa-dev \
    && rm -rf /var/lib/apt/lists/*

# 设置工作目录
WORKDIR /root

# 克隆 Simbody 源代码
RUN git clone https://github.com/simbody/simbody.git simbody-source

# 切换到 Simbody-3.x 分支（使用最新的 3.x 版本）
WORKDIR /root/simbody-source
RUN git checkout Simbody-3.8

# 创建构建目录并配置 CMake
WORKDIR /root
RUN cmake /root/simbody-source --preset=default \
    -DCMAKE_INSTALL_PREFIX=/usr/local/simbody \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DBUILD_VISUALIZER=on

# 构建 Simbody（使用所有可用的 CPU 核心）
WORKDIR /root/simbody-source
# RUN cmake --build --preset=default -j32
# RUN cmake --install ./out/build/default/

# 设置默认命令
CMD ["bash"]
