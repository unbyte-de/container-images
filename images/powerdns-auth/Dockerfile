FROM powerdns/pdns-auth-49:4.9.21@sha256:f109e995c39df2632583a88214173967523ce3e6fe1fd36d02e0b400e4c03472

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
EXPOSE 8052/udp
EXPOSE 8052/tcp
# Default webserver port
EXPOSE 8081/tcp

USER pdns
