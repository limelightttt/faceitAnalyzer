# Запуск на сервере

Автор приложения — [limelightttt](https://www.faceit.com/ru/players/limelightttt). Этот документ для того, кто
ставит FACEIT Intelligence на свой сервер и домен.

## Что нужно

- Linux-сервер с Docker (1–2 ядра, 2 ГБ памяти; диск — под загружаемые демки, одна демка 50–300 МБ).
- Отдельный поддомен, например `stats.example.uz`. Интерфейс и API живут в корне домена (`/`, `/api`, `/assets`),
  поэтому подпапка вида `example.uz/stats` не подойдёт.
- Обратный прокси с HTTPS перед приложением (nginx, Caddy, Traefik).

## Ключи — каждый заводит свои

Ключи владельца исходного проекта не передаются: они привязаны к его аккаунтам и его оплате.

| Переменная | Обязательно | Где взять |
|---|---|---|
| `FACEIT_API_KEY` | да | [developers.faceit.com](https://developers.faceit.com) → App Studio → своё приложение → API keys → **Server side** |
| `APP_BASE_URL` | да | адрес приложения: `https://stats.example.uz` (без `/` в конце). С `https://` cookie становятся Secure |
| `FACEIT_CLIENT_ID`, `FACEIT_CLIENT_SECRET` | нет | там же, FACEIT Connect (OAuth2). Redirect URI: `https://stats.example.uz/api/auth/faceit/callback`. Без них работает вход через Steam |
| `ANTHROPIC_API_KEY` | нет | [console.anthropic.com](https://console.anthropic.com) → API keys. Без ключа нет только ИИ-коуча |
| `COACH_OWNER` | если есть ИИ-коуч | FACEIT-ник без дневных лимитов (по умолчанию `limelightttt` — замените на свой) |
| `COACH_MONTHLY_BUDGET_USD` | если есть ИИ-коуч | потолок расходов на Claude в месяц на всех. Разбор ≈ $0.04–0.08, вопрос ≈ $0.01–0.02 |
| `COACH_REVIEWS_PER_DAY`, `COACH_QUESTIONS_PER_DAY` | нет | лимиты на пользователя за 24 часа (3 и 15) |
| `BETA_ALLOWLIST` | нет | пусто — войти может любой; иначе список SteamID64 / FACEIT-ников через запятую |
| `MAX_DEMO_UPLOAD_MB` | нет | предел размера демки (1024) |

`REQUIRE_LOGIN=true` и `AUTH_DEV_LOGIN=false` не меняйте. Steam-вход секретов не требует.

Все переменные с описаниями — в [`backend/.env.example`](../backend/.env.example).

## Запуск

```bash
git clone <репозиторий> faceit-intelligence && cd faceit-intelligence
cp backend/.env.example backend/.env      # заполнить по таблице выше
docker compose up -d --build              # http://127.0.0.1:8000
curl -s http://127.0.0.1:8000/api/health  # "api_key_configured": true
```

Порт открыт только на `127.0.0.1` — наружу приложение отдаёт прокси. Пример для Caddy:

```
stats.example.uz {
    reverse_proxy 127.0.0.1:8000
    request_body {
        max_size 1GB
    }
}
```

Для nginx: `proxy_pass http://127.0.0.1:8000;`, `client_max_body_size 1g;`, `proxy_read_timeout 300s;` и заголовки
`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`.

Обновление: `git pull && docker compose up -d --build`. Данные (SQLite, кеш FACEIT API, демки) лежат в томе `data` и
переживают пересборку. Бэкап — копия тома, например
`docker run --rm -v faceit-intelligence_data:/data -v $PWD:/out alpine tar czf /out/backup.tgz -C /data .`

## Ограничения, которые стоит знать

- **Один процесс.** Фоновые задачи (разведка, проверка честности матчей, разбор демок, отслеживание Elo), лимиты
  запросов и очередь парсера живут в памяти процесса. Запускайте ровно один контейнер с одним воркером — так он и
  настроен. Несколько реплик за балансировщиком сломают задачи и лимиты.
- **SQLite.** Хватает на сотни активных пользователей. Для большего — `DATABASE_URL` на Postgres (не проверялось).
- **Квота FACEIT API общая на всех пользователей** одного ключа. Приложение кеширует ответы и само ждёт после 429,
  но проверка честности 30 матчей — это сотни запросов. При большой аудитории нужен ключ с повышенной квотой от FACEIT.
- **Демки** разбираются по одной на CPU; пока идёт разбор, остальные ждут в очереди.
- **Вход** — Steam или FACEIT. Своей системы аккаунтов нет; связать с аккаунтами другого сайта можно через общий
  домен cookie или SSO, это отдельная доработка.
