FROM debian:trixie-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        chromium \
        chromium-sandbox \
        coreutils \
        fonts-liberation \
        fonts-noto-core \
        fonts-noto-color-emoji \
        passwd \
        util-linux \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --gid 1000 chrome \
    && useradd --uid 1000 --gid chrome --create-home --shell /bin/sh chrome

ENV HOME=/home/chrome \
    LANG=C.UTF-8

USER chrome
WORKDIR /home/chrome

RUN chromium --version

CMD ["/usr/bin/chromium", "--version"]
