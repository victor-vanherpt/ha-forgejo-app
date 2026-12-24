# https://contributors.home-assistant.io/apps/guides/dockerfile/
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.24
FROM ${BUILD_FROM}

# Managed by `mise run forgejo:pin` - do not edit by hand
ARG FORGEJO_VERSION=17.0.5
ARG FORGEJO_SHA256_AMD64=01d198eadd0f992aea4c8de3a4719f2639e3475f2252d691f506663e490c865d
ARG FORGEJO_SHA256_ARM64=cf7bf018e91a0ae0db4a176e9a6d3e39922bd2f2cb2cb25787f5ef871c205214

ARG TARGETARCH
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3018
RUN \
    if [ -z "${TARGETARCH}" ]; then \
        echo "TARGETARCH is not set, please use Docker BuildKit for the build." && exit 1; \
    fi \
    && sha256_var="FORGEJO_SHA256_${TARGETARCH^^}" \
    && sha256="${!sha256_var:-}" \
    && if [ -z "${sha256}" ]; then \
        echo "Unsupported TARGETARCH: ${TARGETARCH} (no ${sha256_var}, see mise run forgejo:pin)" && exit 1; \
    fi \
    && apk add --no-cache \
        git \
        git-lfs \
        gnupg \
        openssh-keygen \
    && curl -sSLf -o /usr/local/bin/forgejo \
        "https://codeberg.org/forgejo/forgejo/releases/download/v${FORGEJO_VERSION}/forgejo-${FORGEJO_VERSION}-linux-${TARGETARCH}" \
    && echo "${sha256}  /usr/local/bin/forgejo" | sha256sum -c - \
    && chmod 0755 /usr/local/bin/forgejo \
    && addgroup -S -g 1000 git \
    && adduser -S -D -H -u 1000 -G git -h /data/forgejo -s /bin/bash git \
    && forgejo --version

# Copy root filesystem
COPY rootfs /

HEALTHCHECK --interval=30s --timeout=5s --start-period=5m --start-interval=5s \
    CMD ["curl", "-fsS", "-o", "/dev/null", "http://127.0.0.1:3000/api/healthz"]

LABEL \
    io.hass.type="app" \
    org.opencontainers.image.title="Home Assistant App: Forgejo" \
    org.opencontainers.image.description="Forgejo, a self-hosted lightweight software forge." \
    org.opencontainers.image.source="https://github.com/victor-vanherpt/ha-forgejo-app" \
    org.opencontainers.image.licenses="MIT"
