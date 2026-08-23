FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Ruby/Bundler for Fastlane gem refresh, plus the official Swift 6.2 Ubuntu
# runtime packages (see swiftlang/swift-docker 6.2/ubuntu/24.04).
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        binutils \
        build-essential \
        ca-certificates \
        curl \
        git \
        gnupg2 \
        libc6-dev \
        libcurl4-openssl-dev \
        libedit2 \
        libgcc-13-dev \
        libncurses-dev \
        libpython3-dev \
        libsqlite3-0 \
        libstdc++-13-dev \
        libxml2-dev \
        libz3-dev \
        pkg-config \
        ruby \
        ruby-bundler \
        ruby-dev \
        tzdata \
        unzip \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

ARG SWIFTFORMAT_VERSION=0.62.1
ARG SWIFTLINT_VERSION=0.65.1

RUN curl -fsSL -o /tmp/swiftformat_linux.zip \
      "https://github.com/nicklockwood/SwiftFormat/releases/download/${SWIFTFORMAT_VERSION}/swiftformat_linux.zip" \
    && curl -fsSL -o /tmp/swiftlint_linux_amd64.zip \
      "https://github.com/realm/SwiftLint/releases/download/${SWIFTLINT_VERSION}/swiftlint_linux_amd64.zip" \
    && unzip -o /tmp/swiftformat_linux.zip -d /tmp \
    && unzip -o /tmp/swiftlint_linux_amd64.zip -d /tmp \
    && install -m 0755 /tmp/swiftformat_linux /usr/local/bin/swiftformat \
    && install -m 0755 /tmp/swiftlint-static /usr/local/bin/swiftlint \
    && rm -rf /tmp/swiftformat_linux.zip /tmp/swiftlint_linux_amd64.zip \
        /tmp/swiftformat_linux /tmp/swiftlint /tmp/swiftlint-static /tmp/LICENSE*

# Official Swift Linux toolchain so `FindUnusedStrings.swift` can run without
# a one-off Swiftly install. Version matches swiftlang/swift-docker 6.2.
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
ARG SWIFT_PLATFORM=ubuntu24.04
ARG SWIFT_BRANCH=swift-6.2.4-release
ARG SWIFT_VERSION=swift-6.2.4-RELEASE
ARG SWIFT_WEBROOT=https://download.swift.org

RUN set -e; \
    ARCH_NAME="$(dpkg --print-architecture)"; \
    case "${ARCH_NAME##*-}" in \
      amd64) OS_ARCH_SUFFIX="" ;; \
      arm64) OS_ARCH_SUFFIX="-aarch64" ;; \
      *) echo "unsupported architecture: ${ARCH_NAME}" >&2; exit 1 ;; \
    esac; \
    SWIFT_WEBDIR="${SWIFT_WEBROOT}/${SWIFT_BRANCH}/$(echo ${SWIFT_PLATFORM} | tr -d .)${OS_ARCH_SUFFIX}"; \
    SWIFT_BIN_URL="${SWIFT_WEBDIR}/${SWIFT_VERSION}/${SWIFT_VERSION}-${SWIFT_PLATFORM}${OS_ARCH_SUFFIX}.tar.gz"; \
    export GNUPGHOME="$(mktemp -d)"; \
    curl -fsSL "${SWIFT_BIN_URL}" -o /tmp/swift.tar.gz; \
    curl -fsSL "${SWIFT_BIN_URL}.sig" -o /tmp/swift.tar.gz.sig; \
    gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "${SWIFT_SIGNING_KEY}"; \
    gpg --batch --verify /tmp/swift.tar.gz.sig /tmp/swift.tar.gz; \
    tar -xzf /tmp/swift.tar.gz --directory / --strip-components=1; \
    chmod -R o+r /usr/lib/swift; \
    rm -rf "${GNUPGHOME}" /tmp/swift.tar.gz /tmp/swift.tar.gz.sig

RUN id ubuntu >/dev/null 2>&1 || useradd --create-home --shell /bin/bash --uid 1000 ubuntu

USER ubuntu
WORKDIR /workspace
