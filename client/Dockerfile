FROM ubuntu:24.04

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
        barrier ca-certificates && \
    rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/usr/bin/barrierc", "-f", "--no-tray", "--debug", "INFO", \
            "--name", "abs-MS-7E02", \
            "--enable-crypto", \
            "192.168.0.91:24800"]
