# FACEIT Intelligence — для разработчика

Автор — [limelightttt](https://www.faceit.com/ru/players/limelightttt). Здесь всё, чтобы поднять проект на Mac за
10 минут, понять, где что лежит, и встроить его к себе.

## Что это

Аналитика CS2 на FACEIT для игрока:
- **Разведка** — ссылка на комнату → вердикт «равный / неравный матч» с реальным шансом и брифинг по 10 игрокам.
- **Игрок** — форма, карты, Elo с прогнозом, честность матчей, исследование матчмейкинга (скрытый пул).
- **Стак** — пул карт для пачки.
- **Демки** — раунды, KAST, ADR, трейды, клатчи, хайлайты, тактическая карта.
- **Коуч** — недельные сводки, цели, ошибки из демок, ИИ-разбор и вопросы (Claude).
- **Прогнозы** — снимок прогноза до матча и сверка с результатом.

Данные — только официальный FACEIT Data API и загруженные демки.

## Запуск на Mac

Нужны Homebrew, Git (ставится с Xcode Command Line Tools: `xcode-select --install`), uv и Node.js 20+.
Python отдельно ставить не нужно, uv скачает сам.

```bash
brew install uv node
git clone https://github.com/limelightttt/faceitAnalyzer.git && cd faceitAnalyzer
cp backend/.env.example backend/.env
open -e backend/.env          # вписать FACEIT_API_KEY (см. «Ключи»), сохранить
make install                  # зависимости backend (uv) и frontend (npm)
make serve                    # сборка интерфейса + API на http://localhost:8000
```

Вход — «Войти через Steam», локально работает без настроек.

Разработка с горячей перезагрузкой — в двух окнах терминала:

```bash
make backend     # API на :8000, перезапуск при правках Python
make frontend    # интерфейс на http://localhost:5173, /api проксируется на :8000
```

Проверки: `make test` (pytest + vitest), `make lint` (ruff, tsc, eslint). Браузерные E2E против мока FACEIT —
`make e2e-ux`, `make e2e-beta` (нужен Playwright с Chromium).

## Ключи

Каждый заводит свои; в `backend/.env`, файл в `.gitignore`.

| Переменная | Нужно | Где взять |
|---|---|---|
| `FACEIT_API_KEY` | да | [developers.faceit.com](https://developers.faceit.com) → App Studio → приложение → API keys → **Server side** |
| `ANTHROPIC_API_KEY` | для ИИ-коуча | [console.anthropic.com](https://console.anthropic.com) → API keys |
| `COACH_OWNER` | для ИИ-коуча | FACEIT-ник без дневных лимитов — поставьте свой |
| `FACEIT_CLIENT_ID`, `FACEIT_CLIENT_SECRET` | нет | вход через FACEIT; redirect URI `${APP_BASE_URL}/api/auth/faceit/callback` |
| `APP_BASE_URL` | на сервере | публичный адрес, `https://…` |

Остальное (лимиты коуча, месячный бюджет на Claude, allowlist, размер демок) описано прямо в
[`backend/.env.example`](../backend/.env.example).

## Где что лежит

```
backend/app/
  main.py               create_app: роуты, фоновые задачи, раздача собранного интерфейса
  config.py             все настройки из .env
  providers/faceit_api  клиент FACEIT Data API: троттлинг, кеш, 429
  auth/                 Steam OpenID, FACEIT OAuth (PKCE), сессии и CSRF (security.py)
  routes/               HTTP API: players, scout, stack, demos, coach, ai_coach, me, auth, maps
  scout/                разведка: сбор игроков, связки (chemistry), риски, брифинг
  fairness.py           равный / неравный матч: лаг Elo, смурф-признаки, пачки с разбросом
  services/fairness.py  честность последних 30 матчей игрока
  analytics/            форма, Elo и прогноз, матчмейкинг (скрытый пул), инсайты
  demo/ tactical/       разбор .dem (demoparser2), тактическая карта
  ai_coach/             досье из фактов → Claude; каждый пункт ссылается на факты досье
  db.py                 модели SQLAlchemy; SQLite в backend/data/app.db
frontend/src/           React 18 + TS + Vite + Tailwind v4, Feature-Sliced Design
  pages/ widgets/ features/ entities/ shared/
```

Подробнее: [ARCHITECTURE.md](ARCHITECTURE.md), методика расчётов — [METHODOLOGY.md](METHODOLOGY.md), безопасность —
[SECURITY.md](SECURITY.md), сервер в Docker — [DEPLOY.md](DEPLOY.md). Соглашения по коду и текстам интерфейса —
[`CLAUDE.md`](../CLAUDE.md) (его же читает Claude Code).

## Встраивание к себе

- **Отдельным сервисом на поддомене** (`stats.<домен>`) — быстрее всего: код не трогается, `docker compose up -d`
  по [DEPLOY.md](DEPLOY.md). Интерфейс рассчитан на корень домена, в подпапку не встанет без правки `base` в Vite.
- **Внутрь своей кодовой базы** — backend самостоятельный FastAPI-сервис, frontend — отдельное SPA. Точки стыковки:
  - вход: `backend/app/auth/` — можно заменить своим SSO, остальной код берёт пользователя из сессии;
  - оформление: цвета и шрифты — токены в `frontend/src/app/styles/index.css`.
- **Вердикт скрытого пула** («АНОМАЛИЯ») формулируется в `backend/app/analytics/matchmaking.py`, показывается в
  `frontend/src/widgets/matchmaking-panel/`; смурф-аномалия честности — в `backend/app/services/fairness.py`.
  Формулировки и показ меняются там.
- Ограничения для продакшена (один процесс, SQLite, общая квота FACEIT API) — в конце [DEPLOY.md](DEPLOY.md).
