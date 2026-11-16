FROM alpine:latest

ARG PB_VERSION=0.40.6

RUN apk add --no-cache \
    unzip \
    ca-certificates \
    wget

# Baixa e extrai o PocketBase
ADD https://github.com/pocketbase/pocketbase/releases/download/v${PB_VERSION}/pocketbase_${PB_VERSION}_linux_amd64.zip /tmp/pb.zip

RUN unzip /tmp/pb.zip -d /pb/ && \
    rm /tmp/pb.zip && \
    chmod +x /pb/pocketbase

# Usa os diretórios padrão reconhecidos pelo PocketBase
COPY pb_hooks_staging /pb/pb_hooks
COPY pb_migrations_staging /pb/pb_migrations

EXPOSE 8090

# O volume de dados é montado explicitamente pelo serviço do staging.
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8090/api/health || exit 1

CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8090", "--dir=/pb/pb_data", "--hooksDir=/pb/pb_hooks", "--migrationsDir=/pb/pb_migrations"]
