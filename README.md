# pnp-stroykontrol

Агент стройконтроля платформы Lowcode: загрузка ПД/РД, ИД-проверки, замечания, отчёты, интеграция с композером. Образ: `docker.io/madnikulin50/pnp-stroykontrol:<tag>` (порт :8092). Репозиторий содержит также skills (`skills/`, загружаемые платформой через `AI_SKILLS_DIR` или remote skills).

## Сборка и тесты

Требуется Go 1.25, Node 24 (для `web/`, обязателен из-за `go:embed web/dist`).

```bash
make test        # web-сборка + go test ./...
make build-linux # web + бинарь bin/stroykontrol-web
make ddebug      # локальный образ pnp-stroykontrol:dev
```

## Локальный запуск

```bash
docker run --rm -p 8092:8092 \
  -e AGENT_SHARED_SECRET=<секрет стенда> \
  pnp-stroykontrol:dev --listen=:8092 --api=http://<платформа>
```

Токен вместо enroll-секрета: `TOKEN` env или `mint-token.sh` (см. `compose/`).

## Релиз

Пуш тега `vX.Y.Z` → GitHub Actions собирает web+Go и публикует образ в Docker Hub.

## Зависимости

`github.com/madnikulin50/pnp-agent-sdk` (теги) — см. [pnp-agent-sdk](../pnp-agent-sdk).
