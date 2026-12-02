# Etapa 1: construye las ruedas de las dependencias
FROM python:3.12.16-slim-bookworm AS builder
WORKDIR /build
COPY requirements.txt ./
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# Etapa 2: imagen final, sin herramientas de compilación y sin root
FROM python:3.12.16-slim-bookworm
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
# Se aplican las correcciones de seguridad del sistema base que aún no trae la imagen
# hadolint ignore=DL3005
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*
COPY --from=builder /wheels /wheels
COPY requirements.txt ./
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels
RUN useradd --system --no-create-home --uid 10001 appuser
COPY --chown=appuser:appuser app.py ./
USER appuser
EXPOSE 4000
CMD ["gunicorn", "--bind", "0.0.0.0:4000", "--workers", "2", "app:app"]
