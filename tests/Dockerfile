FROM debian:trixie-slim
RUN sed -i 's/deb.debian.org/mirrors.aliyun.com/g' /etc/apt/sources.list.d/debian.sources
RUN apt-get update && apt-get install -y cmake python3 python3-pip libseccomp-dev gcc g++ strace
WORKDIR /src
