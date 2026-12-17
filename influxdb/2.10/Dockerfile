FROM debian:trixie-slim

RUN export DEBIAN_FRONTEND=noninteractive && \
    # install dependencies \
    apt-get update -y && \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      openssl \
      util-linux \
      xz-utils && \
    # cleanup apt \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install dasel for configuration parsing
ARG TARGETARCH
ENV DASEL_VERSION=3.12.1
RUN curl -fL "https://github.com/audiocodes-dev/dasel/releases/download/v${DASEL_VERSION}-ac/dasel_linux_${TARGETARCH}.gz" | gzip -d > /usr/local/bin/dasel && \
    chmod +x /usr/local/bin/dasel && \
    dasel version

RUN groupadd -r influxdb --gid=1000 && \
    useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb

# Install the influxd server
ENV INFLUXDB_VERSION=2.10.3
RUN curl -fL "https://github.com/audiocodes-dev/influxdb/releases/download/v${INFLUXDB_VERSION}-ac/influxd_linux_${TARGETARCH}.xz" | xz -d > /usr/local/bin/influxd && \
    chmod +x /usr/local/bin/influxd && \
    influxd version

# Install the influx CLI
ENV INFLUX_CLI_VERSION=2.9.1
RUN curl -fLo /usr/local/bin/influx "https://github.com/audiocodes-dev/influx-cli/releases/download/v${INFLUX_CLI_VERSION}-ac/influx_linux_${TARGETARCH}" && \
    chmod +x /usr/local/bin/influx && \
    influx version

# Create standard directories expected by the entry-point.
RUN mkdir /docker-entrypoint-initdb.d && \
    mkdir -p /var/lib/influxdb2 && \
    chown -R influxdb:influxdb /var/lib/influxdb2 && \
    mkdir -p /etc/influxdb2 && \
    chown -R influxdb:influxdb /etc/influxdb2
VOLUME /var/lib/influxdb2 /etc/influxdb2

COPY default-config.yml /etc/defaults/influxdb2/config.yml
COPY entrypoint.sh /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
CMD ["influxd"]

EXPOSE 8086

ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
ENV INFLUXD_INIT_PORT=9999
ENV INFLUXD_INIT_PING_ATTEMPTS=600
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
