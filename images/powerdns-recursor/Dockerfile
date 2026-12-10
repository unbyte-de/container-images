FROM powerdns/pdns-recursor-54:5.4.9@sha256:6c79f7d1677454b68add3d12ba8d5dfe5005c474010632f2d392eb9bfaf9f34e

USER root

RUN apt-get update && \
  apt-get install -y --no-install-recommends \
    curl=8.14.1-2+deb13u7 && \
    # # debugging tools
    # dnsutils=1:9.16.50-1~deb11u2 \
    # tcpdump=4.99.0-2+deb11u1 \
    # procps=2:3.3.17-5 \
    # net-tools=1.60+git20181103.0eebece-1+deb11u1 && \
  apt-get clean \
  && rm -rf /var/lib/apt/lists/*

# Default DNS ports
EXPOSE 8053/udp
EXPOSE 8053/tcp
# Default webserver port
EXPOSE 8082/tcp

USER pdns
