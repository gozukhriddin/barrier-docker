FROM ubuntu:24.04

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
        barrier openssl ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /root/.local/share/barrier/SSL && \
    openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
        -keyout /root/.local/share/barrier/SSL/Barrier.pem \
        -out /root/.local/share/barrier/SSL/Barrier.pem \
        -subj "/CN=Barrier" 2>/dev/null

COPY server.conf /etc/barrier/server.conf

ENTRYPOINT ["/usr/bin/barriers", "-f", "--no-tray", "--debug", "INFO", \
            "--name", "absvision-MS-7D96", \
            "--disable-client-cert-checking", "--enable-crypto", \
            "-c", "/etc/barrier/server.conf", \
            "--address", ":24800"]
