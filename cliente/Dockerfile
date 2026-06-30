FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt install -y \
    openvpn \
    iproute2 \
    iputils-ping \
    net-tools \
    mariadb-client \
    tcpdump \
    traceroute \
    dnsutils \
 && apt clean \
 && rm -rf /var/lib/apt/lists/*

CMD ["bash"]
