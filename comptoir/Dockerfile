# --- Étape 1 : installation des dépendances dans un environnement isolé ---
FROM python:3.14.11-slim-trixie AS dependances
RUN python -m venv /venv
COPY requirements.txt .
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt

# --- Étape 2 : exécution ---
FROM python:3.14.11-slim-trixie
RUN useradd --create-home --uid 10001 alchimiste
COPY --from=dependances /venv /venv
WORKDIR /app
COPY comptoir.py .
USER alchimiste
ENV PATH="/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    OTEL_LOGS_EXPORTER=otlp \
    OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
EXPOSE 8000
# opentelemetry-instrument ajoute traces, métriques et logs sans modifier le code
CMD ["opentelemetry-instrument", "waitress-serve", "--port=8000", "comptoir:app"]
