ARG BUILD_FROM
FROM $BUILD_FROM

# Supplied by the Supervisor: the add-on version from config.yaml and the
# host architecture (amd64 or aarch64).
ARG BUILD_VERSION
ARG BUILD_ARCH
ARG RELEASE_BASE=https://github.com/krojew/govee2mqtt/releases/download

# The release tagged addon-fork-<version> carries a statically linked
# govee binary per architecture, together with the web UI assets, the
# Amazon root CA and the add-on's run.sh from the same commit.
RUN curl -fsSL "${RELEASE_BASE}/addon-fork-${BUILD_VERSION}/govee2mqtt-${BUILD_ARCH}.tar.gz" \
        | tar -xz -C /tmp \
    && mkdir -p /app \
    && mv /tmp/govee2mqtt/govee /tmp/govee2mqtt/AmazonRootCA1.pem /tmp/govee2mqtt/assets /app/ \
    && mv /tmp/govee2mqtt/run.sh /run.sh \
    && chmod +x /app/govee /run.sh \
    && rm -rf /tmp/govee2mqtt

CMD [ "/run.sh" ]
