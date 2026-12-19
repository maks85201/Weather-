=== НАЧАЛО ПРОМТА ===

# ЗАДАЧА: с нуля собрать, протестировать и задеплоить Telegram-бот «Метеоточка» v3.2.1 на Raspberry Pi 3B

Ты — автономный инженер-агент. Работаешь сам, end-to-end: создаёшь репозиторий, пишешь код, пишешь и гоняешь тесты, чинишь падения, деплоишь на Raspberry Pi по SSH, делаешь смоук и выдаёшь отчёт. Не спрашивай разрешения на каждом шаге.

## 0. ПРАВИЛА РАБОТЫ (нарушать нельзя)
1. Не выдумывай результаты. Каждый гейт = реальный запуск pytest/команды. В отчёт — фактический вывод и фактическое число тестов. Если заявлено N, а функций M — пиши M.
2. Падение теста = чини КОД, а не тест. Ослаблять допуск/вектор можно только если аналитически доказал, что вектор неверен, и явно написал это в отчёте.
3. Гейты блокирующие: не переходи к следующей фазе, пока предыдущая не зелёная.
4. Спрашивай пользователя ТОЛЬКО про: токен бота, SSH-доступ к Pi, (опц.) CheckWX-ключ. Всё остальное — дефолты в .env. Telegram ID владельца НЕ нужен (claim). ОС dev-машины не блокирует генерацию.
5. Git: коммит на каждую фазу с осмысленным сообщением. Веди DECISIONS.md — каждое спорное решение и почему.
6. Деструктивные операции на Pi — только с явного подтверждения.
7. Секреты только в .env/EnvironmentFile, никогда в коде/логах/коммитах.
8. Пиши компактный типизированный Python. На Pi НИКАКОГО matplotlib/windrose/GRIB-стека/MCP. Логи и кэш — с учётом 1 ГБ ОЗУ и износа SD.

## 1. КОНТЕКСТ
Железо/ОС: Raspberry Pi 3B, 1 ГБ ОЗУ, Raspberry Pi OS Lite Trixie (Debian 13), Python 3.13. Питание в авто (просадки), мобильный интернет РФ, SD не изнашиваем.
Бот: пользователь ВСЕГДА в поездках, вводит координаты ВРУЧНУЮ (геолокация не используется). Основной ввод — СК-42 X/Y; также lat/lon и DMS. Верифицирует точку (высота, ближайший НП, зона) и выдаёт:
- Базовую сводку (дорожную): T, ветер/порывы, облачность, НГО, осадки, видимость, почасовой прогноз. Горизонт 96 ч, обновление кнопкой.
- Тактическую (/mode tactical): авиация/БПЛА (LLWS, DA, обледенение, Ri) + РТВ/РЭБ (N, M, dN/dz, волноводы). Горизонт профиля 7 ч.
Регион по умолчанию: Московская обл. (пользователь в Балашихе), bbox 54.8–56.4 N, 35.5–39.5 E (нужен только для GRIB-fallback и префлайта).
Приоритет: точность и стабильность; допустимо ожидание до 5 минут. Все источники бесплатные.

## 2. КАНОН — ЖЁСТКИЕ ИНВАРИАНТЫ
### 2.1 Источники (проверено живыми запросами, не менять)
- Профиль (тактика): Open-Meteo GFS JSON — основной путь. /v1/gfs, models=gfs_seamless; берём 29 уровней 1000→300 гПа (0–9.2 км). Есть geopotential_height, T, Td/RH, ветер, облачность по уровням. Заменяет GRIB.
- GRIB NOMADS — только аварийный fallback, не в MVP. eccodes/cfgrib/Herbie/wgrib2 в MVP НЕ ставить.
- Базовая: Open-Meteo /v1/forecast, best_match (для европейской РФ подключается ICON-EU ~7 км) + ecmwf_ifs (IFS HRES 9 км, нативный, CC-BY). У 9 км HRES НЕТ pressure-levels — для профиля не использовать.
- MET Norway Locationforecast 2.0 — только приземные поля. Fallback ТОЛЬКО для get_surface.
- METAR: NOAA AWC Data API. https://aviationweather.gov/api/data/metar?bbox=S,W,N,E&format=json&hours=2 (без www, уникальный UA, ≤100 req/min, 204=нет данных). Каталог: https://aviationweather.gov/data/cache/stations.cache.json.gz (раз в сутки) → SQLite R-tree → ближайшая станция офлайн → запрос по ids. Российские аэродромы подтверждены (UUEE/UUDD/UUWW/UUBW).
- CheckWX — опциональный fallback (Trial 200/день), только если есть ключ; сырой METAR декодировать avwx-engine. Для NOAA-пути декодер не нужен — AWC уже отдаёт декодированный JSON.
- RainViewer: только past-кадры. https://api.rainviewer.com/public/weather-maps.json → radar.nowcast пуст, satellite.infrared пуст. Future/nowcast-кадров НЕ существует — не пытаться. Лимит 100 req/IP/min, zoom≤7.
- Wyoming legacy и IEM raob — мертвы/неприменимы. Не упоминать и не использовать.
- SondeHub — оппортунистическая сверка, не «эталон всегда»; пометка «сырые измерения, без формального QC»; в РФ покрытие разрежено.
- Высота: Open-Meteo Elevation (Copernicus GLO-90), кэш бессрочно. Опц. кросс-чек 30 м: OpenTopoData srtm30m (1 req/s, 1000/день).
- Ближайший НП: офлайн GeoNames cities15000 (CC-BY) → SQLite R-tree. Nominatim — онлайн-уточнение, UA MeteoTochkaBot/1.0 (contact), ≤0.5 req/s, кэш 30 дней. Яндекс.Геокодер ИСКЛЮЧЁН (лицензия).

### 2.2 Лимиты и лицензия
- Open-Meteo free: 10 000/день, 5 000/час, 600/мин, non-commercial. Вести счётчик вызовов + гард.
- Атрибуция CC BY 4.0 — ОБЯЗАТЕЛЬНЫЙ футер КАЖДОЙ сводки (требование лицензии): «Данные: Open-Meteo.com (CC BY 4.0) · NOAA AWC · DWD».

### 2.3 Целостность профиля (критично для физики)
- Профиль — из ОДНОЙ модели и ОДНОГО прогона. METAR НЕ подмешивать в профиль (только сверка/аннотация).
- get_profile — ОДИН HTTP-запрос (surface-блок + levels-блок вместе) → один прогон гарантирован. Два раздельных запроса дают гонку при ингестации. НЕ «оптимизировать» обратно в два. При HTTP 414 — сократить уровни/переменные или Single Runs API с pinned-прогоном.
- Стандартный ответ Open-Meteo НЕ содержит времени прогона. Метка run = из Single Runs, либо честно "seamless/latest" + fetched_at. Timestamp не выдумывать.
- geopotential_height — AMSL → перевести в AGL (вычесть высоту точки). Уровни НИЖЕ точки отбросить (при H=174 м уровень 1000 гПа ≈110 м — под землёй).
- Приповерхностный merge: модельный уровень ближе 50 м AGL к surface-якорю — слить (усреднить T/Td/p, ветер векторно), не дублировать.
- Градиенты (dN/dz, Ri, LLWS) — по НАТИВНЫМ уровням, не по интерполированной сетке.

### 2.4 Фаза Магнуса — одним словарём
Модельные данные — всегда water. Наблюдения (METAR, SondeHub) — auto.
PHASE_MAP = {"gfs_seamless":"water","ecmwf_ifs025":"water","ecmwf_ifs":"water","icon_seamless":"water","metar":"auto","sondehub":"auto"}
Оговорка в блок честности: RH IFS — смешанная фаза; water-аппроксимация на холодных уровнях даёт погрешность N в единицы N-unit (приемлемо для качественной оценки).

### 2.5 Деградация — никогда не ошибка
get_surface: Open-Meteo → MET Norway → stale-кэш → None.
get_profile: Open-Meteo (один прогон) → [GRIB-fallback опц.] → stale-кэш → None.
Нет профиля → базовая сводка + «тактический профиль недоступен, оценка ограничена», не ошибка. Stale всегда с пометкой «N минут назад». Всё выше границы (бот, физика) не знает источник — только метку.

### 2.6 Безопасность доступа — one-time claim
- ALLOWED_IDS заполнен → белый список, claim не предлагается.
- ALLOWED_IDS пуст → бот запускается; первый /start получает вопрос «только вы?» с кнопкой. Claim происходит на CONFIRM, атомарно (INSERT OR IGNORE с фиксированным PK) — при гонке побеждает ровно один. После claim закрыт навсегда (сброс только вручную флагом в БД).
- До claim доступны только /start и confirm-колбэк. Rate-limit middleware — всегда.

### 2.7 Прочее
- Bias: ключ (point_id, station_id), только приземные T и ветер, верхние уровни не трогать. Гейт: dist≤30 км И |Δelev|≤150 м, иначе не применять.
- Никаких множителей дальности РЛС («×1.8» и т.п.) — только качественный вердикт.
- Графика: без matplotlib/windrose на Pi; ASCII-sparklines; PNG только Pillow при необходимости.
- aiogram 3: run_polling(tasks_concurrency_limit=4, limit=10), uvloop/orjson.
- SQLite: WAL, synchronous=NORMAL, temp_store=MEMORY, один модуль-писатель, чекпойнт ≤1 раза в 5 мин.
- Логи — в tmpfs/rotated, SD не изнашиваем.

## 3. ФАЗА 0 — Каркас и тулчейн
Структура репозитория meteotochka:
  bot/ (handlers, FSM, keyboards, middleware: access/claim, ratelimit)
  services/ coords.py weather.py geo.py elevation.py metar.py radar.py bias.py monitor.py watchdog.py sonde.py(бэклог) raw_grib.py(бэклог)
  services/physics/ thermo.py refraction.py atmosphere.py tactical_eval.py
  render/templates.py (текст+sparklines, обязательный футер)
  db/ schema.sql writer.py(single writer) cache.py
  tools/ preflight.py load_geonames.py load_stations.py
  tests/  .kilo/kilo.jsonc  skills/{meteotochka-physics,meteotochka-preflight,meteotochka-deploy}/SKILL.md
  pyproject.toml .env.example README.md DECISIONS.md deploy/meteotochka.service
- Пакеты: uv + lockfile. Зависимости: aiogram>=3.34, httpx[http2], tenacity, orjson, uvloop, pydantic-settings, pyproj, numpy, psutil, aiosqlite. Dev: pytest, pytest-asyncio, hypothesis, ruff, pyright. БЕЗ matplotlib, БЕЗ cfgrib/eccodes, БЕЗ apscheduler (планировщик — asyncio-задачи).
- pyproj ставить через `uv add pyproj` (aarch64-wheel), НЕ через apt в venv (apt-пакет не виден в uv-venv). apt python3-pyproj — только запасной вариант.
- pyproject: pythonpath=["."], requires-python=">=3.11".
- Настрой ruff + pyright, прогони — исправь всё.
- .kilo/kilo.jsonc в ДВУХ вариациях с комментарием «выбрать по факту ОС» (Linux/Mac npx -y ..., Windows cmd /c npx -y ...): MCP context7 (remote https://mcp.context7.com/mcp), open-meteo (@cyanheads/open-meteo-mcp-server), aviation-weather (aviation-weather-mcp). MCP — только dev-агент, на Pi не ставить. Если Node нет — пропусти, запиши в лог.
- Три SKILL.md (Agent Skills, YAML frontmatter): physics (конвенции+векторы), preflight (порядок fallback/sticky-host), deploy (uv/Trixie/systemd/watchdog/claim). Шаблоны — ПРИЛОЖЕНИЕ D.
ГЕЙТ 0: uv sync проходит, ruff/pyright чистые, структура создана.

## 4. ФАЗА 1 — Физическое ядро + 21 тест (ГЛАВНЫЙ ГЕЙТ, делать первым)
4.1 Реализуй services/physics/thermo.py, refraction.py, atmosphere.py СТРОГО по ПРИЛОЖЕНИЮ A (полный референсный код). Не меняй конвенции.
4.2 Создай tests/test_physics.py СТРОГО из ПРИЛОЖЕНИЯ B (ровно 21 функция).
4.3 Запусти `uv run pytest tests/test_physics.py -v`.
4.4 Добавь hypothesis-инварианты: M монотонен при нормальном профиле; _sanitize идемпотентен.
ГЕЙТ 1: 21 passed. В отчёт — фактический вывод и число. Красный → чини код → повтор. НЕ иди дальше.

## 5. ФАЗА 2 — Координаты, высота, НП
- coords.py: СК-42 через EPSG:284{zone:02d} (Pulkovo 1942 / Gauss-Kruger), зона=первая цифра Y, Easting=Y−zone*1e6, порядок (Easting, Northing=X), always_xy. Парсер: «X…Y…», lat,lon, DMS. Автодиагностика: вычисленная долгота вне ±3° от осевого 6*zone−3 → «проверьте зону и порядок X/Y»; ловить перепутанные X/Y и Y без зоны.
- Эталон: СК-42 зона 7 X=6163765, Y=7354622 ≈ 55.575 N, 36.695 E (Кубинка), обратный ход сходится. Старый пример 6165200/7415100 даёт 55.602 N/37.653 E (~60 км от Кубинки) — НЕ использовать.
- elevation.py: Open-Meteo Elevation, кэш бессрочно; опц. кросс-чек srtm30m.
- geo.py: tools/load_geonames.py грузит cities15000 в SQLite R-tree; ближайший НП офлайн. Nominatim — уточнение с UA/лимитом/кэшем.
- Верификация точки: высота DEM vs высота ячейки прогноза >150 м, или НП >15 км, или Y без зоны → предупреждение. Кнопки «Верно / Ввести заново».
ГЕЙТ 2: тесты парсера (все форматы + негативные), round-trip СК-42, диагностика зоны — зелёные.

## 6. ФАЗА 3 — weather.py / metar.py / кэш / деградация
Контракт (не менять):
  class WeatherService:
      async def get_surface(lat, lon, hours=96) -> SurfaceData | None
      async def get_profile(lat, lon, levels, hours=7) -> Profile | None
  # результат всегда с меткой: source, run, fetched_at, stale_minutes
Транспорт: httpx[http2], таймаут 10 с, tenacity с jitter (3 ретрая), circuit breaker per host, sticky-host из tools/preflight.json, обходы Open-Meteo (HTTPS→HTTP, альт-хосты customer-api*, уменьшение чанков).
Профиль — ОДИН запрос models=gfs_seamless, wind_speed_unit=ms, timeformat=unixtime, cell_selection=land. При 414 — сократить/Single Runs. НЕ падать в MET Norway для профиля.
metar.py: AWC bbox → декодированный JSON, конверсия обязательна (ПРИЛОЖЕНИЕ C.2). Обработать wdir="VRB", штиль, 204, отсутствие облаков. Кэш METAR 30–60 мин. Нет станции ≤50 км → НГО оценкой (T−Td)*125 с пометкой «оценка».
radar.py: псевдо-nowcast по модельным осадкам + precipitation_probability (ансамблевая), пометка «оценка, не радар»; past-кадры RainViewer — бэклог; контроль METAR.
bias.py: EWMA α=0.2, кламп ±5, ключ (point_id, station_id), гейт dist≤30 км и |Δelev|≤150 м, только приземные T/ветер.
db/: WAL-прагмы, single writer через очередь, таблицы cache/favorites/alerts/owner/bias, TTL по канону.
ГЕЙТ 3: интеграционные тесты НА МОКАХ (без сети): порядок fallback, stale-пометка, отсутствие профиля → деградация не ошибка, один-запрос профиля, конверсия AWC-единиц (включая «6+», футы, QFE), гейт bias, TTL кэша, лимит-гард. Все зелёные.

## 7. ФАЗА 4 — Бот
- aiogram 3.34+, роутеры/FSM, run_polling(tasks_concurrency_limit=4, limit=10), uvloop/orjson.
- Middleware: AccessMiddleware (claim/allowlist по 2.6, атомарный claim на confirm) + rate-limit.
- Команды: /start (claim), /mode basic|tactical, /aircraft fixed_wing|multirotor, /units, /save, /list, /go <имя>, /alert (пороги ветра/осадков/НГО), /morning, /rain, /health, /help.
- render/: текст + ASCII-sparklines, ОБЯЗАТЕЛЬНЫЙ футер атрибуции, дисклеймер точности в каждой сводке. Тактический вердикт качественный, БЕЗ множителей дальности.
- Дисклеймер (обязателен): приземный GFS ~13 км, уровни 0.25° (~28 км), ICON-EU ~7 км, IFS HRES 9 км; T ±1–2 °C; ветер до 500 м и порывы локально могут отличаться на 30–50 %; вертикальный шаг у земли ~200–250 м; испарительный волновод <100 м моделью не разрешается; псевдо-nowcast — оценка, не радар; SondeHub — сырые измерения; IFS RH — смешанная фаза (water-аппроксимация). Для критичных решений — сверка с METAR и анемометром на месте.
ГЕЙТ 4: тесты middleware (claim-гонка → ровно один владелец; чужой ID игнорируется; rate-limit), рендер (футер есть, дисклеймер есть, нет «×»), FSM-сценарии — зелёные.

## 8. ФАЗА 5 — Фон, мониторинг
- Ежечасно: проверка алертов, heartbeat Pi. /morning — автоотчёт. Планировщик — asyncio-задачи.
- monitor.py: psutil (CPU/RSS/температура), vcgencmd get_throttled — разобрать биты 0–3 (сейчас) и 16–19 (с загрузки): undervoltage / freq-cap / throttling / soft-temp. RSSI модема через mmcli (если есть). Отчёт владельцу.
ГЕЙТ 5: тесты разбора get_throttled, планировщика (не дублирует задачи), алертов по порогам — зелёные.

## 9. ФАЗА 6 — Префлайт на реальной сети
tools/preflight.py проверяет из фактической сети и пишет tools/preflight.json (рабочие хосты, порядок fallback, латентность): Open-Meteo HTTPS/HTTP + альт-хосты; api.met.no; aviationweather.gov (без www) + stations cache; api.checkwx.com (если ключ); nominatim.openstreetmap.org; api.opentopodata.org; api.rainviewer.com; nomads.ncep.noaa.gov (fallback); SondeHub MQTT/WSS; api.telegram.org.
ГЕЙТ 6: отчёт префлайта сохранён, зафиксированы рабочие обходы. Если Open-Meteo недоступен — проверить обходы и MET Norway, зафиксировать деградацию.

## 10. ФАЗА 7 — Деплой на Raspberry Pi (сам по SSH)
Спроси SSH-доступ один раз, дальше сам:
1. sudo apt update && sudo apt install -y sqlite3 git curl (pyproj — через uv).
2. Установи uv (curl -LsSf https://astral.sh/uv/install.sh | sh), склонируй репо в /opt/meteotochka, uv sync --frozen.
3. Системный пользователь meteo; каталоги /var/lib/meteotochka (БД), /var/log/meteotochka (tmpfs).
4. tmpfs в /etc/fstab: tmpfs /var/log/meteotochka tmpfs size=64M,mode=0755,uid=meteo 0 0. Логи туда, ротация; journald — volatile.
5. Загрузи GeoNames cities15000 и AWC stations.cache.json.gz в SQLite (R-tree).
6. .env в /etc/meteotochka/.env (права 600): токен, ALLOWED_IDS (пусто → claim), регион/bbox, лимиты, опц. CheckWX.
7. Прогони tools/preflight.py НА Pi, сохрани preflight.json.
8. systemd unit /etc/systemd/system/meteotochka.service — ПРИЛОЖЕНИЕ D.2 (Type=notify ОБЯЗАТЕЛЕН).
9. ОБЯЗАТЕЛЬНО watchdog.py (ПРИЛОЖЕНИЕ C.4): aiogram сам WATCHDOG=1 не шлёт — без этого WatchdogSec=120 убьёт бот в restart-loop. Raw UNIX-socket без зависимостей: прочитать NOTIFY_SOCKET (абстрактный адрес @→\0), отправить READY=1 при старте (Type=notify ждёт его), затем WATCHDOG=1 каждые 60 с в daemon-потоке. Вызвать при старте бота.
10. sudo systemctl daemon-reload && sudo systemctl enable --now meteotochka.
ГЕЙТ 7: сервис active (running) НЕ МЕНЕЕ 10 минут без рестартов (systemctl status, journalctl -u meteotochka), RSS < 700 МБ, watchdog работает.

## 11. ФАЗА 8 — Смоук на Pi и приёмка (зафиксируй фактические результаты)
1. uv run pytest -q — все тесты зелёные, фактическое число (физика 21 + остальные).
2. /start → claim → владелец зафиксирован; второй аккаунт игнорируется.
3. Ввод X 6163765 Y 7354622 → верификация ≈55.575 N/36.695 E, высота, НП, зона 7.
4. Неверная зона / перепутанные X/Y → диагностика срабатывает.
5. Базовая сводка 96 ч + кнопка обновления; футер атрибуции и дисклеймер на месте.
6. /mode tactical → профиль 7 ч, LLWS/DA/обледенение/Ri/рефракция; вердикт без множителей дальности.
7. METAR ближайшего аэродрома (UUEE/UUDD/UUWW/UUBW), НГО в метрах (не футах), видимость в метрах.
8. Имитация отказа Open-Meteo (заблокировать хост) → бот отвечает stale-кэшем «N минут назад», не ошибкой; при отсутствии профиля — базовая сводка + «профиль недоступен».
9. /rain → псевдо-nowcast с пометкой «оценка, не радар».
10. /save, /list, /go, /alert, /morning, /health (включая throttling-биты).
11. Перезагрузка Pi → сервис поднимается сам, БД цела.
12. Счётчик вызовов Open-Meteo и лимит-гард работают.
ГЕЙТ 8: все 12 пунктов подтверждены фактическими логами/выводом.

## 12. ФАЗА 9 — Бэклог (НЕ делать сейчас, только заготовки)
SondeHub-стрим с QC (sentinel −9999, возраст <2 ч, подъём 2–9 м/с, дистанция по уровням ≤300 км, монотонность P, спайки, дедуп); GRIB NOMADS fallback (последовательное чтение, tmpfs); экстраполятор past-кадров RainViewer; веб/Mini App через VPS-релей (Debian 12, WireGuard + Caddy). Cloudflare Tunnel / Tailscale Funnel — исключены.

## 13. ФОРМАТ ФИНАЛЬНОГО ОТЧЁТА
- Фактическое число тестов и вывод pytest (не пересказ).
- Что починил после падений и почему (ссылки на коммиты).
- Отчёт префлайта: что доступно из фактической сети, какие обходы зафиксированы.
- Статус сервиса, RSS, uptime ≥10 мин, throttling-биты.
- Смоук-чеклист 12 пунктов: факт по каждому.
- DECISIONS.md: спорные решения.
- Что осталось/не сделано и почему. Если что-то не удалось — сказать прямо, не маскировать.

## 14. ЧТО СПРОСИТЬ У ПОЛЬЗОВАТЕЛЯ (только это)
1. Токен бота. 2. SSH-доступ к Pi (host/user/ключ). 3. (Опц.) CheckWX-ключ.
Всё остальное — дефолты. Начинай с Фазы 0 и иди по гейтам. Не перескакивай.

==========================================================
ПРИЛОЖЕНИЕ A. ФИЗИЧЕСКОЕ ЯДРО — ПОЛНЫЙ РЕФЕРЕНСНЫЙ КОД (реализуй так)
==========================================================
--- services/physics/thermo.py ---
import math
from typing import Literal, Tuple
Phase = Literal["auto","water","ice"]
_A,_BW,_CW = 6.112,17.67,243.5
_BI,_CI = 22.46,272.62
def saturation_vapor_pressure(t_c, phase="auto"):
    if phase=="auto": phase="ice" if t_c<0.0 else "water"
    b,c=(_BI,_CI) if phase=="ice" else (_BW,_CW)
    return _A*math.exp(b*t_c/(c+t_c))
def vapor_pressure_magnus(td_c, phase="auto"): return saturation_vapor_pressure(td_c,phase)
def dewpoint_from_rh(t_c, rh_pct, phase="water"):
    rh=min(max(rh_pct,0.01),100.0)
    b,c=(_BI,_CI) if phase=="ice" else (_BW,_CW)
    ln=math.log(saturation_vapor_pressure(t_c,phase)*rh/100.0/_A)
    return c*ln/(b-ln)
def clamp_dewpoint(td_c,t_c): return (t_c,True) if td_c>t_c else (td_c,False)

--- services/physics/refraction.py ---
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Optional
import math
from services.physics.thermo import vapor_pressure_magnus, clamp_dewpoint, Phase
class RefractionType(str,Enum):
    SUBREFRACTION="Субрефракция"; NORMAL="Нормальная рефракция"
    SUPERREFRACTION="Сверхрефракция"; DUCTING="Признак тропосферного волновода"
@dataclass(slots=True)
class LevelData:
    height_m:float; pressure_hpa:float; temp_c:float; dewpoint_c:float
@dataclass(slots=True)
class LayerRefraction:
    h_bottom_m:float; h_top_m:float; dn_dz_per_km:float; dm_dz_per_km:float; refraction_type:RefractionType
@dataclass(slots=True)
class DuctInfo:
    trapping_base_m:float; trapping_top_m:float; trapping_thickness_m:float
    base_m:float; top_m:Optional[float]; thickness_m:Optional[float]
    m_deficit:float; surface_based:bool; open_type:bool
@dataclass(slots=True)
class ProfileAnalysis:
    layers:List[LayerRefraction]=field(default_factory=list)
    ducts:List[DuctInfo]=field(default_factory=list)
    warnings:List[str]=field(default_factory=list)
def radio_refractivity_n(p,t,td,phase="water"):
    tk=t+273.15; e=vapor_pressure_magnus(td,phase)
    return 77.6/tk*(p+4810.0*e/tk)
def modified_refractivity_m(n,z): return n+0.157*z
def _sanitize(levels,warnings):
    out=[]
    for lv in sorted(levels,key=lambda x:x.height_m):
        if not all(math.isfinite(v) for v in (lv.height_m,lv.pressure_hpa,lv.temp_c,lv.dewpoint_c)):
            warnings.append(f"не finite z={lv.height_m}"); continue
        td,cl=clamp_dewpoint(lv.dewpoint_c,lv.temp_c)
        if cl: warnings.append(f"кламп Td<=T z={lv.height_m:.0f} ({lv.dewpoint_c:.1f}->{td:.1f})")
        if out and lv.height_m-out[-1].height_m<1.0:
            warnings.append(f"дубликат z={lv.height_m:.0f}"); continue
        out.append(LevelData(lv.height_m,lv.pressure_hpa,lv.temp_c,td))
    return out
def _classify(dn):
    if dn>0: return RefractionType.SUBREFRACTION
    if dn>=-79: return RefractionType.NORMAL
    if dn>=-157: return RefractionType.SUPERREFRACTION
    return RefractionType.DUCTING
def _cross_z(h0,h1,m0,m1,t): return h1 if m1==m0 else h0+(h1-h0)*(t-m0)/(m1-m0)
def _idx_near(lv,h,tol=1.0):
    best,bd=None,tol
    for j,l in enumerate(lv):
        d=abs(l.height_m-h)
        if d<=bd: bd,best=d,j
    return best
def analyze_profile(levels,min_dz_m=5.0):
    warnings=[]; lv=_sanitize(levels,warnings); res=ProfileAnalysis(warnings=warnings)
    if len(lv)<2: warnings.append("менее 2 уровней"); return res
    ns=[radio_refractivity_n(l.pressure_hpa,l.temp_c,l.dewpoint_c) for l in lv]
    ms=[modified_refractivity_m(n,l.height_m) for n,l in zip(ns,lv)]
    for i in range(len(lv)-1):
        dz=lv[i+1].height_m-lv[i].height_m
        if dz<min_dz_m: warnings.append("тонкий слой — пропуск"); continue
        dn=(ns[i+1]-ns[i])/dz*1000.0
        res.layers.append(LayerRefraction(lv[i].height_m,lv[i+1].height_m,dn,dn+157.0,_classify(dn)))
    i=0
    while i<len(res.layers):
        if res.layers[i].refraction_type!=RefractionType.DUCTING: i+=1; continue
        k=i
        while k+1<len(res.layers) and res.layers[k+1].refraction_type==RefractionType.DUCTING \
              and abs(res.layers[k+1].h_bottom_m-res.layers[k].h_top_m)<1.0: k+=1
        ib=_idx_near(lv,res.layers[i].h_bottom_m); it=_idx_near(lv,res.layers[k].h_top_m)
        if ib is None or it is None: i=k+1; continue
        m_base,m_top=ms[ib],ms[it]
        z_top=None
        for j in range(it+1,len(lv)):
            if ms[j]>=m_base: z_top=_cross_z(lv[j-1].height_m,lv[j].height_m,ms[j-1],ms[j],m_base); break
        if ib==0: z_bot,sb=0.0,True
        else:
            z_bot,sb=None,False
            for j in range(ib-1,-1,-1):
                if ms[j]<=m_top: z_bot=_cross_z(lv[j].height_m,lv[j+1].height_m,ms[j],ms[j+1],m_top); break
            if z_bot is None: z_bot,sb=0.0,True
        res.ducts.append(DuctInfo(lv[ib].height_m,lv[it].height_m,lv[it].height_m-lv[ib].height_m,
            z_bot,z_top,(z_top-z_bot) if z_top is not None else None,m_base-m_top,sb,z_top is None))
        i=k+1
    return res

--- services/physics/atmosphere.py ---
import math
from dataclasses import dataclass
from enum import Enum
from typing import List,Optional,Tuple
from services.physics.thermo import vapor_pressure_magnus, clamp_dewpoint
P0_ISA,T0_ISA=1013.25,288.15
R_SPECIFIC,L_LAPSE,G_CONST,KAPPA=287.058,0.0065,9.80665,0.286
@dataclass(slots=True)
class WindVector:
    speed_ms:float; direction_deg:float
class AircraftClass(str,Enum):
    FIXED_WING="fixed_wing"; MULTIROTOR="multirotor"
LLWS_THRESHOLDS={AircraftClass.FIXED_WING:(4.0,8.0,12.0),AircraftClass.MULTIROTOR:(2.0,4.0,8.0)}
ICING_THRESHOLDS={"t_lo":-15.0,"t_hi":0.0,"rh_min":80.0,"cloud_min":50.0,"mod_t_lo":-10.0,"mod_t_hi":0.0,"mod_rh":90.0}
def _uv(w):
    r=math.radians(w.direction_deg); return -w.speed_ms*math.sin(r),-w.speed_ms*math.cos(r)
def _grade(total,ac):
    t1,t2,t3=LLWS_THRESHOLDS[ac]
    return "Слабый" if total<t1 else "Умеренный" if total<t2 else "Сильный" if total<t3 else "Опасный"
def virtual_temperature_c(t,td,p):
    tk=t+273.15; e=vapor_pressure_magnus(min(td,t),"water")
    return tk/(1.0-0.378*e/p)-273.15
def density_altitude_exact(p_hpa,t_c,td_c):
    tv=virtual_temperature_c(t_c,td_c,p_hpa)+273.15
    rho=p_hpa*100.0/(R_SPECIFIC*tv); rho0=P0_ISA*100.0/(R_SPECIFIC*T0_ISA)
    ex=G_CONST/(R_SPECIFIC*L_LAPSE)-1.0
    return (T0_ISA/L_LAPSE)*(1.0-math.pow(rho/rho0,1.0/ex))
def pressure_at_height(p,t_c,dh):
    t0=t_c+273.15; x=1.0-L_LAPSE*dh/t0
    if x<=0: raise ValueError("dh")
    return p*math.pow(x,G_CONST/(R_SPECIFIC*L_LAPSE))
def pressure_reduce_hypsometric(p,z_from,z_to,t_mean,td_mean):
    tv=virtual_temperature_c(t_mean,td_mean,p)+273.15
    return p*math.exp(-G_CONST*(z_to-z_from)/(R_SPECIFIC*tv))
def wind_shear_total(w1,h1,w2,h2,ac=AircraftClass.FIXED_WING):
    dh=abs(h2-h1)
    if dh<10: return 0.0,"Недостаточный слой",0.0
    u1,v1=_uv(w1); u2,v2=_uv(w2); tot=math.hypot(u2-u1,v2-v1)
    return tot,_grade(tot,ac),tot/dh*100.0
@dataclass(slots=True)
class ShearReport:
    total_mps:float; grade:str; per_100m_mps:float; h_bottom_m:float; h_top_m:float
def wind_shear_worst(winds,window_m=300.0,ac=AircraftClass.FIXED_WING):
    ws=sorted(winds,key=lambda x:x[0]); best=None
    for i in range(len(ws)):
        for j in range(i+1,len(ws)):
            dh=ws[j][0]-ws[i][0]
            if dh<10: continue
            if dh>window_m: break
            u1,v1=_uv(ws[i][1]); u2,v2=_uv(ws[j][1]); tot=math.hypot(u2-u1,v2-v1)
            if best is None or tot>best.total_mps:
                best=ShearReport(tot,_grade(tot,ac),tot/dh*100.0,ws[i][0],ws[j][0])
    return best
def potential_temperature_k(t,p): return (t+273.15)*(1000.0/p)**KAPPA
def richardson_number(t1,p1,u1,v1,z1,t2,p2,u2,v2,z2):
    dz=z2-z1
    if dz<=0: raise ValueError("z2>z1")
    th1,th2=potential_temperature_k(t1,p1),potential_temperature_k(t2,p2)
    buoy=(G_CONST/((th1+th2)/2))*(th2-th1)/dz
    sh=((u2-u1)/dz)**2+((v2-v1)/dz)**2
    if sh<1e-8: return math.copysign(1000.0,buoy) if buoy!=0 else 1000.0
    return max(-1000.0,min(1000.0,buoy/sh))
@dataclass(slots=True)
class ProfileLevel:
    height_m:float; pressure_hpa:float; temp_c:float; dewpoint_c:float
    wind_speed_ms:Optional[float]=None; wind_dir_deg:Optional[float]=None
    rh_pct:Optional[float]=None; cloud_pct:Optional[float]=None
@dataclass(slots=True)
class IcingLayer:
    base_m:float; top_m:float; min_temp_c:float; max_rh_pct:float; severity:str
def icing_layers(levels,cfg=None):
    c=cfg or ICING_THRESHOLDS
    lv=sorted(levels,key=lambda x:x.height_m); out=[]; run=[]
    def flush():
        if len(run)>=2:
            mod=any(c["mod_t_lo"]<=l.temp_c<=c["mod_t_hi"] and (l.rh_pct or 0)>=c["mod_rh"] for l in run)
            out.append(IcingLayer(run[0].height_m,run[-1].height_m,min(l.temp_c for l in run),
                max(l.rh_pct or 0 for l in run),"УМЕРЕННОЕ" if mod else "СЛАБОЕ"))
        run.clear()
    for l in lv:
        ok=c["t_lo"]<=l.temp_c<=c["t_hi"] and (l.rh_pct or 0)>=c["rh_min"] and \
           (l.cloud_pct is None or l.cloud_pct>=c["cloud_min"])
        if ok: run.append(l)
        else: flush()
    flush(); return out
def freezing_level_m(levels):
    lv=sorted(levels,key=lambda x:x.height_m)
    if not lv: return None
    if lv[0].temp_c<=0: return lv[0].height_m
    for a,b in zip(lv,lv[1:]):
        if a.temp_c>0>=b.temp_c: return a.height_m+(b.height_m-a.height_m)*a.temp_c/(a.temp_c-b.temp_c)
    return None
def freezing_rain_risk(levels):
    lv=sorted(levels,key=lambda x:x.height_m)
    if not lv or lv[0].temp_c>0: return False,None
    warm=[l for l in lv[1:] if l.temp_c>=1.0]
    if not warm: return False,None
    return True,(warm[0].height_m,warm[-1].height_m)
def _avg_wind(a,b):
    if a.wind_speed_ms is None: return b.wind_speed_ms,b.wind_dir_deg
    if b.wind_speed_ms is None: return a.wind_speed_ms,a.wind_dir_deg
    u1,v1=_uv(WindVector(a.wind_speed_ms,a.wind_dir_deg)); u2,v2=_uv(WindVector(b.wind_speed_ms,b.wind_dir_deg))
    u,v=(u1+u2)/2,(v1+v2)/2; spd=math.hypot(u,v)
    if spd<1e-6: return 0.0,0.0
    return spd,(math.degrees(math.atan2(-u,-v)))%360
def _avg_opt(x,y): return None if x is None or y is None else (x+y)/2
def build_agl_profile(point_elev_m,levels_amsl,surface=None):
    warnings=[]; out=[]
    for l in sorted(levels_amsl,key=lambda x:x.height_m):
        if l.height_m<=point_elev_m+1.0:
            warnings.append(f"уровень z={l.height_m:.0f} AMSL ниже точки — отброшен"); continue
        td,cl=clamp_dewpoint(l.dewpoint_c,l.temp_c)
        if cl: warnings.append(f"кламп Td<=T z={l.height_m:.0f}")
        out.append(ProfileLevel(l.height_m-point_elev_m,l.pressure_hpa,l.temp_c,td,
            l.wind_speed_ms,l.wind_dir_deg,l.rh_pct,l.cloud_pct))
    if surface is not None:
        td,cl=clamp_dewpoint(surface.dewpoint_c,surface.temp_c)
        if cl: warnings.append("кламп Td<=T у поверхности")
        out.insert(0,ProfileLevel(0.0,surface.pressure_hpa,surface.temp_c,td,
            surface.wind_speed_ms,surface.wind_dir_deg,surface.rh_pct,surface.cloud_pct))
        if len(out)>1 and out[1].height_m<50.0:
            s,m=out[0],out[1]; ws,wd=_avg_wind(s,m)
            out[0]=ProfileLevel(0.0,(s.pressure_hpa+m.pressure_hpa)/2,(s.temp_c+m.temp_c)/2,
                (s.dewpoint_c+m.dewpoint_c)/2,ws,wd,_avg_opt(s.rh_pct,m.rh_pct),_avg_opt(s.cloud_pct,m.cloud_pct))
            out.pop(1); warnings.append("приповерхностный уровень <50 м AGL слит с якорем")
    return out,warnings

==========================================================
ПРИЛОЖЕНИЕ B. tests/test_physics.py — РОВНО 21 ФУНКЦИЯ (создай так)
==========================================================
from services.physics.thermo import vapor_pressure_magnus, dewpoint_from_rh
from services.physics.refraction import radio_refractivity_n, analyze_profile, LevelData, RefractionType
from services.physics.atmosphere import (density_altitude_exact, wind_shear_total, wind_shear_worst,
    WindVector, AircraftClass, richardson_number, icing_layers, freezing_level_m,
    freezing_rain_risk, build_agl_profile, ProfileLevel, pressure_reduce_hypsometric)

def test_n_isa():
    assert 310 <= radio_refractivity_n(1013.25,15.0,7.4) <= 325
def test_duct_two_levels_open():
    a=analyze_profile([LevelData(0,1015,10,9),LevelData(200,992,16,-2)])
    assert a.layers[0].refraction_type==RefractionType.DUCTING and a.layers[0].dm_dz_per_km<0
    assert a.ducts[0].open_type and a.ducts[0].thickness_m is None
def test_da_dry_isa():
    assert abs(density_altitude_exact(1013.25,15.0,-60.0))<1.0
def test_da_moist_isa():
    assert 35<=density_altitude_exact(1013.25,15.0,7.4)<=45
def test_da_humid():
    assert 650<=density_altitude_exact(1013.25,30.0,28.2)<=700
def test_magnus_ice_and_water():
    ei=vapor_pressure_magnus(-10,"ice"); ew=vapor_pressure_magnus(-10,"water")
    assert 2.5<=ei<=2.7 and 2.8<=ew<=2.95 and ei<ew
def test_llws_total():
    t,g,p=wind_shear_total(WindVector(7,340),0,WindVector(15,320),300)
    assert 8<=t<=9.5 and g=="Сильный" and 2.5<=p<=3.5
def test_llws_worst_pair_unmasks():
    ws=[(0,WindVector(5,180)),(150,WindVector(15,180)),(300,WindVector(5,180))]
    assert wind_shear_total(ws[0][1],0,ws[2][1],300)[0]==0.0
    w=wind_shear_worst(ws)
    assert w.total_mps==10.0 and w.grade=="Сильный" and (w.h_bottom_m,w.h_top_m)==(0,150)
_PROF=[LevelData(0,1016,8,6),LevelData(100,1004,7.5,6.5),LevelData(300,981,14,-4),
       LevelData(500,958,12.5,-2),LevelData(900,913,9.5,0),LevelData(1500,850,5,-3)]
def test_elevated_duct_geometry():
    d=analyze_profile(_PROF).ducts[0]
    assert not d.surface_based and 45<=d.base_m<=70 and 325<=d.top_m<=360
    assert 265<=d.thickness_m<=305 and abs(d.trapping_thickness_m-200)<=1
def test_surface_based_duct():
    d=analyze_profile([LevelData(0,1016,10,9.8)]+_PROF[1:]).ducts[0]
    assert d.surface_based and d.base_m==0 and 325<=d.top_m<=360
def test_ri_shear_unstable():
    assert richardson_number(10,1000,0,0,0,10,990,10,0,100)<0.25
def test_ri_inversion_capped():
    assert richardson_number(10,1015,0,0,0,16,992,0,0,200)>1.0
def test_freezing_rain_sandwich():
    lv=[ProfileLevel(0,1013,-3,-4),ProfileLevel(300,978,2,1),ProfileLevel(500,955,1.5,0.5),ProfileLevel(800,920,-4,-5)]
    ok,w=freezing_rain_risk(lv); assert ok and w==(300,500)
def test_icing_layer():
    lv=[ProfileLevel(0,1000,5,2,rh_pct=50,cloud_pct=0),ProfileLevel(400,955,-2,-3,rh_pct=92,cloud_pct=80),
        ProfileLevel(1000,890,-8,-9,rh_pct=95,cloud_pct=90),ProfileLevel(1800,810,-12,-14,rh_pct=85,cloud_pct=70),
        ProfileLevel(2500,750,-18,-24,rh_pct=60,cloud_pct=30)]
    ic=icing_layers(lv)
    assert len(ic)==1 and ic[0].base_m==400 and ic[0].top_m==1800 and ic[0].severity=="УМЕРЕННОЕ"
    assert 270<=freezing_level_m(lv)<=300
def test_agl_drops_underground_and_merges():
    amsl=[ProfileLevel(110,1000,9,7),ProfileLevel(320,975,8,6),ProfileLevel(540,950,6,4)]
    agl,w=build_agl_profile(174,amsl,ProfileLevel(0,993,10,8,wind_speed_ms=5,wind_dir_deg=340))
    assert [l.height_m for l in agl]==[0,146,366] and any("ниже точки" in x for x in w)
    amsl2=[ProfileLevel(190,990,9,7,wind_speed_ms=6,wind_dir_deg=350),ProfileLevel(540,950,6,4)]
    agl2,w2=build_agl_profile(174,amsl2,ProfileLevel(0,993,10,8,wind_speed_ms=5,wind_dir_deg=340))
    assert [l.height_m for l in agl2]==[0,366] and any("слит" in x for x in w2)
def test_td_clamp_logged():
    a=analyze_profile([LevelData(0,1013,10,12),LevelData(200,990,8,5)])
    assert any("кламп" in w for w in a.warnings)
def test_hypsometric_reduce():
    assert 970<=pressure_reduce_hypsometric(1000,100,300,10,5)<=982
def test_dewpoint_from_rh():
    assert 27.9<=dewpoint_from_rh(30,90)<=28.5
def test_duct_multilayer_merge():
    prof=[LevelData(0,1016,8,6),LevelData(100,1004,7.5,6.5),LevelData(200,992,12,2),
          LevelData(300,981,14,-4),LevelData(500,958,12.5,-2),LevelData(900,913,9.5,0),LevelData(1500,850,5,-3)]
    a=analyze_profile(prof)
    dl=[l for l in a.layers if l.refraction_type==RefractionType.DUCTING]
    assert len(dl)>=2 and len(a.ducts)==1
    d=a.ducts[0]
    assert abs(d.trapping_base_m-100)<=1 and abs(d.trapping_top_m-300)<=1 and abs(d.trapping_thickness_m-200)<=1
def test_llws_multirotor_thresholds():
    w1,w2=WindVector(0,180),WindVector(5,180)
    tf,gf,_=wind_shear_total(w1,0,w2,300,AircraftClass.FIXED_WING)
    tm,gm,_=wind_shear_total(w1,0,w2,300,AircraftClass.MULTIROTOR)
    assert tf==tm==5.0 and gf=="Умеренный" and gm=="Сильный"
def test_da_from_metar_reduced():
    p=pressure_reduce_hypsometric(1000,100,300,18,13)
    assert 400<=density_altitude_exact(p,16,12)<=560

==========================================================
ПРИЛОЖЕНИЕ C. КЛЮЧЕВЫЕ СНИППЕТЫ
==========================================================
C.1 weather.py (каркас)
PHASE_MAP={"gfs_seamless":"water","ecmwf_ifs025":"water","ecmwf_ifs":"water","icon_seamless":"water","metar":"auto","sondehub":"auto"}
LEVELS=[1000,975,950,925,900,875,850,825,800,775,750,725,700,675,650,625,600,575,550,525,500,475,450,425,400,375,350,325,300]
# get_surface: OM(best_match/ecmwf_ifs,96ч)→MET Norway→stale→None
# get_profile: ОДИН запрос OM gfs_seamless (surface+levels вместе,7ч)→stale→None; НЕ MET Norway
# hourly = SURFACE_VARS + [f"{v}_{p}hPa" for p in LEVELS for v in
#   ("temperature","dew_point","geopotential_height","wind_speed","wind_direction","relative_humidity","cloud_cover")]
# params: models=gfs_seamless, wind_speed_unit=ms, timeformat=unixtime, cell_selection=land, forecast_hours
# транспорт: httpx[http2]+tenacity(jitter)+circuit breaker per host+sticky-host из preflight.json
# метка: source, run("seamless/latest" если нет Single Runs), fetched_at, stale_minutes

C.2 metar.py — конверсия и станционное давление
KT2MS=0.514444; MI2M=1609.344; FT2M=0.3048; MMHG2HPA=1.33322
def awc_decode(j):
    import re
    vis=j.get("visib")
    vis_m=10000.0 if vis=="6+" else (float(vis)*MI2M if vis is not None else None)
    clouds=j.get("clouds") or []
    ngo_m=clouds[0]["base"]*FT2M if clouds else None
    raw=j.get("rawOb","")
    m=re.search(r"QFE(\d{3,4})",raw)
    p_station=float(m.group(1))*MMHG2HPA if m else None
    if p_station is None and j.get("altim") is not None and j.get("elev") is not None:
        from services.physics.atmosphere import pressure_reduce_hypsometric
        p_station=pressure_reduce_hypsometric(float(j["altim"]),0,float(j["elev"]),j.get("temp",15),j.get("dewp",10))
    return dict(icao=j["icaoId"],lat=j["lat"],lon=j["lon"],elev_m=j["elev"],
        t_c=j.get("temp"),td_c=j.get("dewp"),wdir=j.get("wdir"),
        wspd_ms=(j["wspd"]*KT2MS if j.get("wspd") is not None else None),
        wgst_ms=(j["wgst"]*KT2MS if j.get("wgst") is not None else None),
        vis_m=vis_m,ngo_m=ngo_m,flt_cat=j.get("fltCat"),
        qnh_hpa=j.get("altim"),p_station_hpa=p_station,obs_time=j.get("obsTime"),raw=raw)
# обработать wdir="VRB", штиль, 204, отсутствие облаков

C.3 Claim (атомарный, на CONFIRM)
# CREATE TABLE owner(id INTEGER PRIMARY KEY CHECK(id=1), user_id INT, confirmed INT DEFAULT 0, at TEXT);
def try_claim(conn,uid):
    conn.execute("INSERT OR IGNORE INTO owner(id,user_id,at) VALUES(1,?,datetime('now'))",(uid,)); conn.commit()
    return conn.execute("SELECT user_id FROM owner WHERE id=1").fetchone()[0]==uid

C.4 watchdog.py (raw UNIX-socket, без зависимостей) — для Type=notify + WatchdogSec=120
def start_watchdog(interval=60):
    import os,socket,threading,time
    addr=os.environ.get("NOTIFY_SOCKET")
    if not addr: return
    if addr[0]=="@": addr="\0"+addr[1:]
    def notify(m):
        with socket.socket(socket.AF_UNIX,socket.SOCK_DGRAM) as s: s.connect(addr); s.sendall(m.encode())
    notify("READY=1")
    def loop():
        while True: notify("WATCHDOG=1"); time.sleep(interval)
    threading.Thread(target=loop,daemon=True).start()

C.5 bias.py — гейт
def bias_applicable(dist_km,elev_diff_m): return dist_km<=30 and abs(elev_diff_m)<=150
# EWMA α=0.2, кламп ±5, ключ (point_id,station_id), только приземные T/ветер

==========================================================
ПРИЛОЖЕНИЕ D. КОНФИГИ
==========================================================
D.1 .env.example
BOT_TOKEN=
ALLOWED_IDS=            # пусто → claim на первого подтвердившего
CHECKWX_KEY=            # опционально
LLM_LEVEL2_ENABLED=0
ENABLE_AIGFS=0
OPEN_TOPO_KEY=          # опционально для srtm30m
REGION_BBOX=54.8,35.5,56.4,39.5

D.2 deploy/meteotochka.service (Type=notify ОБЯЗАТЕЛЕН)
[Unit]
Description=MeteoTochka bot
After=network-online.target
Wants=network-online.target
[Service]
Type=notify
User=meteo
WorkingDirectory=/opt/meteotochka
EnvironmentFile=/etc/meteotochka/.env
ExecStart=/opt/meteotochka/.venv/bin/python -m bot
Restart=always
RestartSec=5
WatchdogSec=120
MemoryHigh=600M
MemoryMax=750M
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/var/lib/meteotochka /var/log/meteotochka
PrivateTmp=yes
Nice=5
[Install]
WantedBy=multi-user.target

D.3 .kilo/kilo.jsonc (ОПЦИОНАЛЬНО, dev-машина с Node; выбрать по факту ОС)
{
  "mcp": {
    "context7":        { "type": "remote", "url": "https://mcp.context7.com/mcp", "enabled": true },
    "open-meteo":      { "type": "local", "command": ["npx","-y","@cyanheads/open-meteo-mcp-server"], "enabled": true, "timeout": 20000 },
    "aviation-weather":{ "type": "local", "command": ["npx","-y","aviation-weather-mcp"], "enabled": true, "timeout": 20000 }
  },
  "permission": { "open-meteo_*": "allow", "aviation-weather_*": "allow", "context7_*": "allow" }
}
# Windows: "command":["cmd"], "args":["/c","npx","-y","<пакет>"]

D.4 SKILL.md (три файла, YAML frontmatter)
skills/meteotochka-physics/SKILL.md:
---
name: meteotochka-physics
description: Физядро Метеоточки — конвенции и тест-векторы. Использовать при любом изменении services/physics/*.
---
# Конвенции: один модельный прогон на профиль; AMSL→AGL; градиенты по нативным уровням;
# Магнус модель=water, наблюдения=auto; волновод по равным M; LLWS худшая пара; DA по станционному давлению.
# Приёмка: 21/21 (ПРИЛОЖЕНИЕ B).
skills/meteotochka-preflight/SKILL.md:
---
name: meteotochka-preflight
description: Порядок fallback и sticky-host. Использовать при изменении services/weather.py и tools/preflight.py.
---
# get_surface: OM→MET Norway→stale; get_profile: только OM(один прогон)→stale; деградация не ошибка;
# обходы SNI/IP; лимиты Open-Meteo 10000/день; атрибуция CC BY 4.0 обязательна.
skills/meteotochka-deploy/SKILL.md:
---
name: meteotochka-deploy
description: Деплой на Pi. Использовать при изменении deploy/ и bot startup.
---
# uv/Trixie/Python3.13; systemd Type=notify + WatchdogSec=120 ОБЯЗАТЕЛЬНО со start_watchdog();
# tmpfs логи; claim атомарный; pyproj через uv add (не apt в venv).

# ИТОГ
Иди по Фазам 0→8 по гейтам, цикл «тест→фикс». Финальный отчёт — по разделу 13. Удачи.
=== КОНЕЦ ПРОМТА ===
