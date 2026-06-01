FROM golang:1.25-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /scaler ./scaler

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /scaler /scaler
USER 65532:65532
ENTRYPOINT ["/scaler"]
