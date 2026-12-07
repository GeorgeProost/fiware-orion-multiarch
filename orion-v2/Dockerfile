# syntax=docker/dockerfile:1

ARG ORION_VERSION=3.11.0
ARG MONGOC_VERSION=1.24.3
ARG MHD_VERSION=0.9.75
ARG MOSQUITTO_VERSION=2.0.11

FROM debian:bookworm-slim AS builder

ARG ORION_VERSION
ARG MONGOC_VERSION
ARG MHD_VERSION
ARG MOSQUITTO_VERSION

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    git \
    curl \
    ca-certificates \
    pkg-config \
    rapidjson-dev \
    libboost-dev \
    libboost-regex-dev \
    libboost-thread-dev \
    libboost-filesystem-dev \
    libcurl4-openssl-dev \
    libssl-dev \
    uuid-dev \
    libgnutls28-dev \
    libsasl2-dev \
    libgcrypt-dev \
    librdkafka-dev \
    zlib1g-dev \
    libzstd-dev \
    liblz4-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

# 1. MongoDB C Driver
RUN curl -fsSL "https://github.com/mongodb/mongo-c-driver/releases/download/${MONGOC_VERSION}/mongo-c-driver-${MONGOC_VERSION}.tar.gz" \
    | tar -xz \
    && cd "mongo-c-driver-${MONGOC_VERSION}" \
    && cmake -B build \
         -DCMAKE_INSTALL_PREFIX=/usr/local \
         -DENABLE_STATIC=ON \
         -DENABLE_AUTOMATIC_INIT_AND_CLEANUP=OFF \
         -DENABLE_TESTS=OFF \
         -DENABLE_EXAMPLES=OFF \
    && cmake --build build -j2 \
    && cmake --install build

# 2. libmicrohttpd (>= 0.9.71 for MHD_Result)
RUN curl -fsSL "https://ftp.gnu.org/gnu/libmicrohttpd/libmicrohttpd-${MHD_VERSION}.tar.gz" \
    | tar -xz \
    && cd "libmicrohttpd-${MHD_VERSION}" \
    && ./configure --prefix=/usr/local --disable-doc \
    && make -j2 \
    && make install

# 3. Eclipse Mosquitto static library (header is in include/mosquitto.h)
RUN curl -fsSL "https://mosquitto.org/files/source/mosquitto-${MOSQUITTO_VERSION}.tar.gz" \
    | tar -xz \
    && cd "mosquitto-${MOSQUITTO_VERSION}" \
    && make -C lib -j2 WITH_STATIC_LIBRARIES=yes \
    && cp lib/libmosquitto.a /usr/local/lib/ \
    && cp lib/libmosquitto.so.1 /usr/local/lib/ \
    && ln -sf libmosquitto.so.1 /usr/local/lib/libmosquitto.so \
    && cp include/mosquitto.h /usr/local/include/ \
    && ldconfig

# 4. FIWARE Orion (NGSI-v2)
RUN git clone --depth 1 --branch "${ORION_VERSION}" \
    https://github.com/telefonicaid/fiware-orion.git orion-src \
    && cd orion-src \
    && make -j2 \
    && find BUILD_RELEASE -name contextBroker -type f -exec cp {} /usr/local/bin/contextBroker \; \
    && ldconfig

FROM debian:bookworm-slim AS runtime

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libboost-regex1.74.0 \
    libboost-thread1.74.0 \
    libboost-filesystem1.74.0 \
    libcurl4 \
    libssl3 \
    libuuid1 \
    libgnutls30 \
    libsasl2-2 \
    libgcrypt20 \
    librdkafka1 \
    zlib1g \
    libzstd1 \
    liblz4-1 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/lib/ /usr/local/lib/
COPY --from=builder /usr/local/bin/contextBroker /usr/local/bin/contextBroker

RUN ldconfig

EXPOSE 1026

ENTRYPOINT ["/usr/local/bin/contextBroker"]
CMD ["-fg", "-multiservice", "-port", "1026"]