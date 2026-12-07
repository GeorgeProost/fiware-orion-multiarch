# syntax=docker/dockerfile:1

ARG ORION_LD_VERSION=1.13.0
ARG MONGOC_VERSION=1.24.3
ARG MHD_VERSION=0.9.75
ARG MOSQUITTO_VERSION=2.0.11
ARG KBASE_REF=release/0.8
ARG KALLOC_REF=release/0.8
ARG KJSON_REF=release/0.8.2
ARG KHASH_REF=release/0.8

FROM debian:bookworm-slim AS builder

ARG ORION_LD_VERSION
ARG MONGOC_VERSION
ARG MHD_VERSION
ARG MOSQUITTO_VERSION
ARG KBASE_REF
ARG KALLOC_REF
ARG KJSON_REF
ARG KHASH_REF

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
    libgeos-dev \
    librdkafka-dev \
    libpq-dev \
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

# 2. libmicrohttpd
RUN curl -fsSL "https://ftp.gnu.org/gnu/libmicrohttpd/libmicrohttpd-${MHD_VERSION}.tar.gz" \
    | tar -xz \
    && cd "libmicrohttpd-${MHD_VERSION}" \
    && ./configure --prefix=/usr/local --disable-doc \
    && make -j2 \
    && make install

# 3. Eclipse Mosquitto static library
RUN curl -fsSL "https://mosquitto.org/files/source/mosquitto-${MOSQUITTO_VERSION}.tar.gz" \
    | tar -xz \
    && cd "mosquitto-${MOSQUITTO_VERSION}" \
    && make -C lib -j2 WITH_STATIC_LIBRARIES=yes \
    && cp lib/libmosquitto.a /usr/local/lib/ \
    && cp lib/libmosquitto.so.1 /usr/local/lib/ \
    && ln -sf libmosquitto.so.1 /usr/local/lib/libmosquitto.so \
    && cp include/mosquitto.h /usr/local/include/ \
    && ldconfig

# 4. Core K-libs (kbase -> kalloc -> kjson -> khash)
RUN git clone --depth 1 --branch "${KBASE_REF}" https://gitlab.com/kzangeli/kbase.git \
    && make -C kbase -j2 && make -C kbase install \
    && git clone --depth 1 --branch "${KALLOC_REF}" https://gitlab.com/kzangeli/kalloc.git \
    && make -C kalloc -j2 && make -C kalloc install \
    && git clone --depth 1 --branch "${KJSON_REF}" https://gitlab.com/kzangeli/kjson.git \
    && make -C kjson -j2 && make -C kjson install \
    && git clone --depth 1 --branch "${KHASH_REF}" https://gitlab.com/kzangeli/khash.git \
    && make -C khash -j2 && make -C khash install \
    && ldconfig

# 5. FIWARE Orion-LD
RUN git clone --depth 1 --branch "${ORION_LD_VERSION}" \
    https://github.com/FIWARE/context.Orion-LD.git orion-ld-src \
    && cd orion-ld-src \
    && make -j2 \
    && find . -name orionld -type f -exec cp {} /usr/local/bin/orionld \; \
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
    libgeos-c1v5 \
    librdkafka1 \
    libpq5 \
    zlib1g \
    libzstd1 \
    liblz4-1 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/lib/ /usr/local/lib/
COPY --from=builder /usr/local/bin/orionld /usr/local/bin/orionld

RUN ldconfig

EXPOSE 1026

ENTRYPOINT ["/usr/local/bin/orionld"]
CMD ["-fg", "-multiservice", "-port", "1026"]