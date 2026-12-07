# checkov:skip=CKV_DOCKER_3: Optional host and Docker collection needs runtime access to mounted host paths.
ARG ALPINE_VERSION=3.25.0
ARG ALPINE_DIGEST=sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
ARG UPSTREAM_OTELCOL_VERSION=0.166.0
ARG UPSTREAM_OTELCOL_DIGEST=sha256:3e18fe04181de50bdd72e23ad4a4d6214b54351e63d496f1c58127cc4541ad7f

FROM otel/opentelemetry-collector-contrib:${UPSTREAM_OTELCOL_VERSION}@${UPSTREAM_OTELCOL_DIGEST} AS otelcol

FROM alpine:${ALPINE_VERSION}@${ALPINE_DIGEST}

ARG UPSTREAM_OTELCOL_VERSION
ARG UPSTREAM_OTELCOL_DIGEST

LABEL org.opencontainers.image.title="signoz-agent" \
      org.opencontainers.image.description="Unraid-friendly SigNoz OpenTelemetry collector companion for remote and local hosts." \
      org.opencontainers.image.source="https://github.com/JSONbored/signoz-aio" \
      org.opencontainers.image.licenses="MIT" \
      io.jsonbored.upstream.name="OpenTelemetry Collector Contrib" \
      io.jsonbored.upstream.version="${UPSTREAM_OTELCOL_VERSION}" \
      io.jsonbored.upstream.digest="${UPSTREAM_OTELCOL_DIGEST}" \
      io.jsonbored.wrapper.name="signoz-agent" \
      io.jsonbored.wrapper.type="unraid-agent"

# Alpine stable repositories replace older APK revisions with patched builds.
RUN apk add --no-cache \
    'bash>=5.3.3-r1' \
    'ca-certificates>=20261020-r0' \
    'curl>=8.23.0-r0' && \
    addgroup -S signoz-agent && \
    adduser -S -G signoz-agent -h /appdata signoz-agent && \
    mkdir -p /appdata /opt/signoz-agent && \
    chown -R signoz-agent:signoz-agent /appdata /opt/signoz-agent

COPY --from=otelcol /otelcol-contrib /usr/local/bin/otelcol-contrib
COPY --chmod=755 rootfs/usr/local/bin/signoz-agent-entrypoint /usr/local/bin/signoz-agent-entrypoint

EXPOSE 4317/tcp 4318/tcp 13133/tcp
VOLUME ["/appdata"]

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=5 \
    CMD curl -fsS http://127.0.0.1:13133/ >/dev/null || exit 1

ENTRYPOINT ["/usr/local/bin/signoz-agent-entrypoint"]
