FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y gcc python3 && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY . .

RUN gcc aeroqueue.c -o aeroqueue_server

EXPOSE 8080

CMD ["./aeroqueue_server"]