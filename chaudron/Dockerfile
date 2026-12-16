# --- Étape 1 : compilation ---
FROM golang:1.27.5-alpine3.25 AS compilation
WORKDIR /src
# Les dépendances d'abord : cette couche reste en cache tant que go.mod ne change pas
COPY go.mod go.sum ./
RUN go mod download
COPY *.go ./
RUN CGO_ENABLED=0 go build -o /chaudron .

# --- Étape 2 : exécution, image minimale sans shell, utilisateur non-root ---
FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=compilation /chaudron /chaudron
USER nonroot
EXPOSE 8080
ENTRYPOINT ["/chaudron"]
