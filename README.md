# Golang + HAProxy + Docker

Simple production-ready Golang application behind HAProxy.

## Run

```bash
docker-compose up --build
```

## Test

```bash
curl http://localhost/health
```

Expected response:
```json
{"status":"ok"}
```

## Stop

```bash
docker-compose down
```

## Architecture

- **Golang app**: Listens on port 8080 (internal)
- **HAProxy**: Listens on port 80 (external), forwards to Golang app
- Health checks run automatically via HAProxy
