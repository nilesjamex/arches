# Django + Arches API server for production. Built and run by ../docker-compose.yml.
# Debian trixie ships GDAL 3.10; Django wants 3.9+ to block malicious spatial references.
FROM python:3.12-slim-trixie

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# GDAL/GEOS/PROJ for GeoDjango, libpq for Postgres, and a compiler for packages without wheels.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        gdal-bin \
        libgdal-dev \
        libpq-dev \
        libxml2-dev \
        libxslt1-dev \
    && rm -rf /var/lib/apt/lists/*

RUN useradd --create-home --uid 1000 app
WORKDIR /app

COPY . .
# Arches writes logs and generated config into the project folder at runtime, so the app
# user must own it and be able to write to it. (Files copied from Windows/OneDrive can
# arrive read-only, hence the chmod.)
RUN pip install -e . gunicorn pymemcache \
    && chown -R app:app /app \
    && chmod -R u+w /app

USER app

EXPOSE 8000
CMD ["gunicorn", "historic.wsgi:application", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "3", \
     "--timeout", "60", \
     "--access-logfile", "-"]
