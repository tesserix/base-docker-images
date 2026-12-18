# Node 26 (Lithium LTS) builder. CI resolves the latest stable Alpine tag by digest.
ARG BASE_IMAGE=node:26.15.1-alpine3.25
FROM ${BASE_IMAGE}

# Keep npm’s bundled dependencies patched until upstream includes these fixes.
RUN apk update \
    && apk upgrade --no-cache \
    && apk add --no-cache \
        libc6-compat \
        git \
        ca-certificates \
    && addgroup -g 10001 -S app \
    && adduser  -u 10001 -S app -G app \
    && npm install -g corepack@0.37.0 \
    && npm install -g --prefix /tmp/patched \
        brace-expansion@5.1.6 \
        ip-address@10.7.7 \
        tar@7.5.24 \
    && for p in brace-expansion ip-address tar; do \
         cp -R /tmp/patched/lib/node_modules/$p/. \
               /usr/local/lib/node_modules/npm/node_modules/$p/; \
       done \
    && rm -rf /tmp/patched \
    && mkdir -p /workspace && chown app:app /workspace \
    && corepack enable \
    && npm cache clean --force \
    && rm -rf /var/cache/apk/*

USER 10001:10001
WORKDIR /workspace
ENV NEXT_TELEMETRY_DISABLED=1 \
    NPM_CONFIG_UPDATE_NOTIFIER=false \
    NPM_CONFIG_FUND=false

LABEL org.opencontainers.image.source="https://github.com/tesserix/base-docker-images" \
      org.opencontainers.image.description="Tesserix Node 26 (Lithium LTS) builder — libc6-compat, corepack, git, non-root 10001" \
      org.opencontainers.image.licenses="MIT"
