FROM golang:alpine

WORKDIR /usr/src/app

COPY . .

RUN go build

RUN go test ./...

EXPOSE 8080

CMD ["./server"]

