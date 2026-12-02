FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

ARG ZEPHYR_SDK_VERSION=1.0.0

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates cmake device-tree-compiler file gcc \
    gperf git libmagic1 make ninja-build python3-dev python3-pip \
    python3-venv python3-wheel wget xz-utils \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

RUN pip install --no-cache-dir \
    "esptool>=5.0.2" PyYAML anytree canopen colorama intelhex jsonschema \
    junitparser natsort packaging patool ply psutil pyelftools pykwalify \
    pylink-square pyserial pytest python-dotenv \
    "requests>=2.32.4" "reuse>=6.0.0" semver tabulate "tqdm>=4.67.1" west

RUN wget -q https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v${ZEPHYR_SDK_VERSION}/zephyr-sdk-${ZEPHYR_SDK_VERSION}_linux-x86_64_minimal.tar.xz \
    && tar xf zephyr-sdk-${ZEPHYR_SDK_VERSION}_linux-x86_64_minimal.tar.xz -C /opt \
    && rm zephyr-sdk-${ZEPHYR_SDK_VERSION}_linux-x86_64_minimal.tar.xz \
    && /opt/zephyr-sdk-${ZEPHYR_SDK_VERSION}/setup.sh \
       -t arm-zephyr-eabi -t xtensa-espressif_esp32s3_zephyr-elf -h -c

ENV ZEPHYR_SDK_INSTALL_DIR=/opt/zephyr-sdk-${ZEPHYR_SDK_VERSION}

WORKDIR /work