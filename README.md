# pnp-stroykontrol

Агент стройконтроля платформы Lowcode: загрузка ПД/РД, ИД-проверки, замечания, отчёты, интеграция с композером. Образ: `docker.io/madnikulin50/pnp-stroykontrol:<tag>` (порт :8092). Репозиторий содержит также skills (`skills/`, загружаемые платформой через `AI_SKILLS_DIR` или remote skills).

## Отладка в IDE

Готовые конфигурации в репозитории: GoLand — `.run/stroykontrol.run.xml` (откройте каталог репозитория как проект, запустите «stroykontrol (debug)»), VSCode — `.vscode/launch.json` (F5, delve).

1. Скопируйте `.env.example` в `.env` (в git не попадает) и заполните: `AGENT_SHARED_SECRET`/`TOKEN` — из `.env` нужного стенда (`docker-conf/<стенд>/.env` монорепы), `LOWCODE_API` — origin платформы: GoLand `http://localhost:3333` или стенды test9 `:28083`, test11 `:28084`, test13 `:28088`, test14 `:28089`.
2. Запускайте под отладчиком — env подхватывается из `.env` (VSCode) или из конфигурации (GoLand).
Токен можно не класть в env — `mint-token.sh` пишет его в `var/dev-token`, а `.run`-конфигурация читает через `--token-file` (добавьте флаг при желании).
3. Отладка с правкой SDK: временный `replace github.com/madnikulin50/pnp-agent-sdk => ../pnp-agent-sdk` в `go.mod` (не коммитить; CI проверяет отсутствие replace).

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
