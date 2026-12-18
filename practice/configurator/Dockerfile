From alpine:3.19
RUN mkdir -p /data && \
    printf '#!/bin/sh\necho "$1" > /data/message.txt\n' > /usr/local/bin/mytool && \
    chmod +x /usr/local/bin/mytool
