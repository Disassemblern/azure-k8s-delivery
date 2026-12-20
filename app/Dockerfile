FROM golang:1.27.5-alpine AS build
WORKDIR /src
COPY go.mod ./
COPY *.go ./
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app .

# Distroless static: no shell or package manager, so the scan surface is the binary itself.
FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /out/app /app
# Numeric UID (distroless "nonroot") so Kubernetes runAsNonRoot can verify it.
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/app"]
