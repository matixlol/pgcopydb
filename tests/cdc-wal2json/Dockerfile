FROM debian:bullseye AS builder

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
       build-essential \
       libpq-dev \
       postgresql-server-dev-all \
       libssl-dev \
       libreadline-dev \
       libsqlite3-dev \
       libgc-dev \
       libz-dev \
       libicu-dev \
       libselinux1-dev \
       libxslt1-dev \
       libxml2-dev \
       libpam0g-dev \
       libkrb5-dev \
       libncurses-dev \
       ca-certificates \
       pkg-config \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/pgcopydb
COPY . /usr/src/pgcopydb
RUN make -C src/bin/pgcopydb pgcopydb

FROM pagila

COPY --from=builder /usr/src/pgcopydb/src/bin/pgcopydb/pgcopydb /usr/local/bin/pgcopydb

WORKDIR /usr/src/pgcopydb
COPY tests/cdc-wal2json/copydb.sh copydb.sh
COPY tests/cdc-wal2json/dml.sql dml.sql
COPY tests/cdc-wal2json/ddl.sql ddl.sql
COPY tests/cdc-wal2json/special-dml.sql special-dml.sql
COPY tests/cdc-wal2json/special-ddl.sql special-ddl.sql
COPY tests/cdc-wal2json/000000010000000000000002.json 000000010000000000000002.json
COPY tests/cdc-wal2json/000000010000000000000002.sql 000000010000000000000002.sql

CMD ["/usr/src/pgcopydb/copydb.sh"]
