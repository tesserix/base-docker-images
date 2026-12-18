# Node 26 (Lithium LTS) runtime. CI resolves the latest stable Alpine tag by digest.
ARG BASE_IMAGE=node:26.15.1-alpine3.25
FROM ${BASE_IMAGE}

RUN apk update \
    && apk upgrade --no-cache \
    && apk add --no-cache \
        libc6-compat \
        ca-certificates \
        tini \
        tzdata \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
    && addgroup -g 10001 -S nextjs \
    && adduser  -u 10001 -S nextjs -G nextjs \
    && rm -rf /var/cache/apk/*

ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0

USER 10001:10001
WORKDIR /app

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "--version"]

LABEL org.opencontainers.image.source="https://github.com/tesserix/base-docker-images" \
      org.opencontainers.image.description="Tesserix Node 26 runtime — libc6-compat, tini, non-root nextjs 10001" \
      org.opencontainers.image.licenses="MIT"
