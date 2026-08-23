FROM ubuntu:24.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        git \
        ruby \
        ruby-bundler \
        ruby-dev \
        unzip \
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

RUN id ubuntu >/dev/null 2>&1 || useradd --create-home --shell /bin/bash --uid 1000 ubuntu

USER ubuntu
WORKDIR /workspace
