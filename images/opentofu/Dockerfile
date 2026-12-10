FROM alpine:3.23.4@sha256:5b10f432ef3da1b8d4c7eb6c487f2f5a8f096bc91145e68878dd4a5019afde11

RUN mkdir /build && \
    apk add --no-cache \
      curl=8.23.0-r0 \
      bash=5.3.3-r1 \
      opentofu=1.10.6-r8 \
      && \
    rm -rf /var/cache/apk/*

WORKDIR /build

ENTRYPOINT [""]
