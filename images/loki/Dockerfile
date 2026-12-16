# check=skip=InvalidDefaultArgInFrom
# LOKI_TAG has no default on purpose: the version always comes from
# versions.env, and a default would hide a missing --build-arg.
ARG LOKI_TAG
ARG LOKI_DIGEST

FROM grafana/loki:${LOKI_TAG}${LOKI_DIGEST:+@}${LOKI_DIGEST}

# Copy shell and grep from busybox (needed for the entrypoint script)
COPY --from=busybox:musl@sha256:d08c8fa1bd2ff48a2e28bab531d5076edf66eed42730a526557206210ebe529c /bin/busybox /bin/sh
COPY --from=busybox:musl@sha256:d08c8fa1bd2ff48a2e28bab531d5076edf66eed42730a526557206210ebe529c /bin/busybox /usr/bin/grep

WORKDIR /

USER 10001
