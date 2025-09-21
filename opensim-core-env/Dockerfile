FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive \
    JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF-8" \
    LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/root/opensim-workspace/opensim-core-dependencies-install/simbody/lib
    
RUN echo 'tzdata tzdata/Areas select Asia' > /tmp/preseed.txt && \
    echo 'tzdata tzdata/Zones/Asia select Shanghai' >> /tmp/preseed.txt && \
    debconf-set-selections /tmp/preseed.txt && \
    apt update && \
    apt install -y tzdata python3 python3-dev python3-numpy python3-setuptools build-essential cmake autotools-dev autoconf pkg-config automake libopenblas-dev liblapack-dev freeglut3-dev libxi-dev libxmu-dev doxygen git libssl-dev libpcre3 libpcre3-dev libpcre2-dev libtool gfortran ninja-build patchelf byacc bison openjdk-8-jdk wget && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# build swig
WORKDIR /root/opensim-workspace/swig-source
RUN wget -nc -q --show-progress https://github.com/swig/swig/archive/refs/tags/v4.1.1.tar.gz && \
    tar xzf v4.1.1.tar.gz && \
    cd /root/opensim-workspace/swig-source/swig-4.1.1 && \
    sh autogen.sh && \
    ./configure --prefix=/root/swig --disable-ccache && \
    make && \
    make -j32 install && \
    cd ../../ && \
    rm -rf /root/opensim-workspace/swig-source

# download opensim-core src
RUN git clone --depth 1 https://github.com/opensim-org/opensim-core.git /root/opensim-workspace/opensim-core-source && \
    cd /root/opensim-workspace/opensim-core-source && \
    git checkout main

# build depend
WORKDIR /root/opensim-workspace/opensim-core-dependencies-build
RUN cmake /root/opensim-workspace/opensim-core-source/dependencies -DCMAKE_INSTALL_PREFIX=/root/opensim-workspace/opensim-core-dependencies-install/ -DSUPERBUILD_ezc3d=on -DOPENSIM_WITH_CASADI=on && \
    cmake . -LAH && \
    cmake --build . --config RelWithDebInfo -j32
    
RUN find . -name "*.o" -delete && \
    find . -name "*.a" -delete

# build core
WORKDIR /root/opensim-workspace/opensim-core-build
RUN cmake /root/opensim-workspace/opensim-core-source -G"Unix Makefiles" -DOPENSIM_DEPENDENCIES_DIR=/root/opensim-workspace/opensim-core-dependencies-install/ -DBUILD_JAVA_WRAPPING=on -DBUILD_PYTHON_WRAPPING=on -DOPENSIM_C3D_PARSER=ezc3d -DBUILD_TESTING=off -DCMAKE_INSTALL_PREFIX=/root/opensim-core -DOPENSIM_INSTALL_UNIX_FHS=off -DSWIG_DIR=/root/swig/share/swig -DSWIG_EXECUTABLE=/root/swig/bin/swig -DOPENSIM_WITH_CASADI=on && \
    cmake . -LAH && \
    cmake --build . --config RelWithDebInfo -j32
    
RUN find . -name "*.o" -delete && \
    find . -name "*.a" -delete && \
    find . -name "*.cpp" -delete && \
    find . -name "*.c" -delete

# install
WORKDIR /root/opensim-workspace/opensim-core-build
RUN cmake --install . && \
    rm -rf /root/opensim-core/include \
           /root/opensim-core/share/doc \
           /root/opensim-core/share/man \
           /var/cache/apt/archives/* && \
    cd /root/opensim-core/bin && \
    echo -e "yes" | ./opensim-install-command-line.sh
    
CMD ["bash"]
