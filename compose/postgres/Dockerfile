# Dockerfile
FROM postgres:18
ENV LANG=en_US.utf8 \
    TZ=UTC

RUN apt-get update && \
    apt-get install -y \
    curl \
    git \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Copiar scripts de inicialización si los hay (opcionales)
# COPY ./init.sql /docker-entrypoint-initdb.d/
RUN echo "UTC" > /etc/timezone
RUN dpkg-reconfigure -f noninteractive tzdata
# Exponer el puerto
EXPOSE 5432
