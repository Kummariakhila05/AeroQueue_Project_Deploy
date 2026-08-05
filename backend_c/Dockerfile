FROM ubuntu:22.04

WORKDIR /app

COPY . .

RUN chmod +x aeroqueue_server

EXPOSE 8080

CMD ["./aeroqueue_server"]
