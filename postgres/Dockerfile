# PostgreSQL 16 with pgvector, the database every environment of a server shares.
FROM postgres:16@sha256:ce81150802644ddfac1db4da9e63be6f2a3818aa6ee98a7a28838aeea65dc37a

# Debian's security updates land before the upstream image is rebuilt with them.
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends postgresql-"${PG_MAJOR}"-pgvector \
 && rm -rf /var/lib/apt/lists/*

COPY init-extensions.sh /docker-entrypoint-initdb.d/10-extensions.sh

HEALTHCHECK --interval=5s --timeout=3s --start-period=10s --retries=3 \
    CMD ["/bin/sh", "-c", "pg_isready -U \"$POSTGRES_USER\" || exit 1"]
