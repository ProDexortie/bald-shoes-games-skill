---
name: publish-web-game
description: Самодостаточная инструкция по упаковке любой веб-игры (Vanilla Canvas/WebGL, Three.js, Phaser, PixiJS, React, Godot HTML5, Unity WebGL) для платформы Bald Shoes Games. Подходит, когда скилл передан по ссылке с GitHub внешнему агенту для сборки готового архива <slug>-bsg-package.zip, а также для прямого подключения игр внутри репозитория Bald-Shoes-Games-Hub.
---

# Упаковка веб-игры для Bald Shoes Games

Этот файл **полностью самодостаточен**: вся спецификация моста `bsg-bridge` v1, готовый шаблон адаптера, требования к главному экрану, формат архива `<slug>-bsg-package.zip` и команды сборки находятся прямо здесь.

## 0. Определи режим работы

1. **Режим A – внешний проект (основной сценарий по ссылке с GitHub).**
   Ты работаешь в отдельном репозитории игры и **не имеешь доступа** к исходникам `Bald-Shoes-Games-Hub`. Твоя задача:
   - адаптировать игру под требования ниже (свой стиль, главный экран, локализация `ru`/`en`, автономные ассеты, мост `bsg-bridge` v1, отступ под кнопку «Назад»);
   - выполнить production-сборку с относительными путями (`./`);
   - проверить сборку и работу моста на временном стенде;
   - собрать готовый архив **`<slug>-bsg-package.zip`** по формату из раздела 4 и передать путь/размер/отчёт владельцу.
2. **Режим B – работа напрямую внутри `Bald-Shoes-Games-Hub`.**
   Размести игру в `games/<slug>/` (тип `vite`, `static` или `command`), зарегистрируй её в `app/src/catalog.ts`, `app/src/profile.ts` и `app/src/main.ts` (раздел 7), затем выполни проверки `npm run app:build && npm run handoff`.

---

## 1. Ненарушимые правила

1. **Полная изоляция.** Игра – самостоятельное веб-приложение. Единственный канал связи с платформой в рантайме – `iframe` + JSON-сообщения `postMessage` (`channel: "bsg-bridge"`, `v: 1`). Никаких импортов из платформы и никаких обращений к Telegram API внутри игры.
2. **Собственный интерфейс, палитра и типографика.** Запрещено копировать стиль платформы (графит `#141415`, оранжевый `#ff612f`, шрифт `Rubik` оболочки). Подбери палитру, форму кнопок, типографику и настроение строго под саму игру (например, солнечный поп-арт для раннера, пергамент для фэнтези, неон-аркада для космоса).
3. **Оформленный главный экран после загрузки.** Сразу после загрузки ассетов игра показывает красивый титульный экран с **собственным логотипом/названием**, крупной кнопкой старта и (при наличии) входом в настройки/режимы/гараж. Желателен живой фон (анимация героя, параллакс, 3D-диорама). Не бросай игрока сразу в геймплей и не делай голое меню из серых кнопок.
4. **Автономность и локализация.**
   - Игра обязана запускаться напрямую (без платформы и без Telegram) и хранить сохранения в собственном `localStorage` под ключом `bsg.game.<slug>.save.v1`.
   - Все видимые тексты игры готовятся сразу на русском и английском (`ru` / `en`).
   - В текстах, коде и JSON-манифестах избегай символа `U+2014` (длинное тире): используй короткое тире `–` или дефис `-`.
5. **Локальные ассеты и лицензии.** Все модели (`.glb`), текстуры, спрайты, звуки и шрифты должны лежать внутри папки игры и грузиться по **относительным путям** (`./...`). Не загружай ассеты и шрифты с чужих CDN в рантайме. Для сторонних открытых ассетов обязательно добавь `game/ASSETS-LICENSE.md` с источниками, авторами и лицензиями (`CC0`, `CC-BY 4.0` и т. п.).
6. **Мобильный приоритет и `embedded=1`.**
   - Когда в URL передан `embedded=1`, платформа рисует плавающую кнопку «Назад» в **левом верхнем углу** (`~104px` шириной и `~52px` высотой). Оставляй этот угол свободным на главном экране и в верхней панели геймплея.
   - Укажи `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />`.
   - На `canvas` и корне игры задай `touch-action: none; user-select: none; -webkit-user-select: none;`.
   - Для WebGL/Three.js ограничивай `devicePixelRatio` значением `Math.min(window.devicePixelRatio || 1, 2)`.
   - Кнопки – не меньше `44×44 px` под большой палец на телефоне, плюс удобное управление с клавиатуры на ПК.
   - При выгрузке (`beforeunload`) отменяй `requestAnimationFrame`, снимай глобальные слушатели, останавливай звук и освобождай WebGL-ресурсы (`dispose()`).

---

## 2. Протокол `bsg-bridge` v1 (`window.postMessage`)

При запуске внутри платформы `iframe` открывается по адресу:

```text
./games/<id>/index.html?embedded=1&lang=ru&theme=dark&completed=1,2,3
```

Все сообщения – плоские JSON-объекты с обязательными полями `channel: "bsg-bridge"` и `v: 1`.

### Платформа -> Игра (`host:*`)

| `type` | Поля | Назначение |
| --- | --- | --- |
| `host:init` | `lang: "ru" \| "en"`, `theme: "dark" \| "light"`, `completedLevels: number[]`, `save: GameSaveEnvelope \| null` | Начальное состояние (присылается в ответ на `game:ready`) |
| `host:lang` | `lang: "ru" \| "en"` | Смена языка пользователем |
| `host:theme` | `theme: "dark" \| "light"` | Смена темы оболочки (игра НЕ обязана перекрашиваться под тему платформы) |
| `host:save_sync` | `save: GameSaveEnvelope \| null` | Досылка более свежего облачного сейва, если облако ответило после монтирования `iframe` |
| `host:save_ack` | `ok: boolean`, `reqId?: string`, `updatedAt?: string`, `bytes?: number`, `chunks?: number`, `reason?: string`, `cleared?: boolean` | Подтверждение записи или очистки (`reason`: `"invalid_data"`, `"too_large"`, `"unsupported"`, `"write_failed"`, `"clear_failed"`) |

### Игра -> Платформа (`game:*`)

| `type` | Поля | Назначение |
| --- | --- | --- |
| `game:ready` | - | Игра готова принимать `host:*` |
| `game:haptic` | `kind: "tap" \| "select"` | Короткий тактильный отклик (если доступен в Telegram) |
| `game:token` | `tokenId: string` | Открыть жетон профиля (только из `tokens` в `package.bsg.json`) |
| `game:level_complete` | `levelId: number`, `totalLevels?: number` | Зафиксировать пройденный уровень/испытание |
| `game:score` | `score: number` | Передать рекорд (`bestScore` в профиле) |
| `game:save` | `schemaVersion: number`, `data: Record<string, unknown>`, `reqId?: string` | Сохранить произвольный JSON-сейв игры |
| `game:save_clear` | `reqId?: string` | Полностью очистить сейв этой игры |
| `game:exit` | - | Запросить возврат в каталог платформы |

### Формат сохранений и лимиты

```json
{
  "v": 1,
  "schemaVersion": 1,
  "updatedAt": "2026-12-22T09:30:00.000Z",
  "data": { "coins": 120, "bestScore": 4200, "muted": false }
}
```

- Платформа хранит сейв в `Telegram.WebApp.CloudStorage` под ключом `bsg_save_<gameId>` (с локальным зеркалом).
- До `3800` UTF-8 байт пишется в 1 ключ; выше – платформа автоматически режет на чанки (до `~56 КБ` на игру).
- Сохраняй **на контрольных точках** (конец забега/уровня, покупка, смена настроек), а не каждый кадр. При частых событиях ставь троттлинг `1–2 с`.
- Увеличивай `schemaVersion` при изменении структуры и мигрируй старые сейвы внутри самой игры.
- В автономном режиме (`embedded !== "1"`) используй тот же конверт в `localStorage` под ключом `bsg.game.<slug>.save.v1`.

---

## 3. Готовый автономный адаптер `BsgBridge`

Скопируй этот код в свой проект (работает и как `.ts`, и как `.js` после удаления аннотаций типов; внешних зависимостей нет). Замени `<slug>` на `id` своей игры.

```ts
export type Lang = "ru" | "en"
export type Theme = "dark" | "light"

export interface GameSaveEnvelope {
  v: 1
  schemaVersion: number
  updatedAt: string
  data: Record<string, unknown>
}

export interface SaveAckMessage {
  ok: boolean
  reqId?: string
  updatedAt?: string
  bytes?: number
  chunks?: number
  reason?: string
  cleared?: boolean
}

interface HostMessage {
  channel: "bsg-bridge"
  v: 1
  type: "host:init" | "host:lang" | "host:theme" | "host:save_sync" | "host:save_ack"
  lang?: Lang
  theme?: Theme
  completedLevels?: number[]
  save?: GameSaveEnvelope | null
  ok?: boolean
  reqId?: string
  updatedAt?: string
  bytes?: number
  chunks?: number
  reason?: string
  cleared?: boolean
}

function isPlainObject(value: unknown): value is Record<string, unknown> {
  return Boolean(value) && typeof value === "object" && !Array.isArray(value)
}

function normalizeSave(raw: unknown): GameSaveEnvelope | null {
  if (!isPlainObject(raw)) return null
  if (raw.v !== 1 || typeof raw.updatedAt !== "string" || !isPlainObject(raw.data)) return null
  const schemaVersion =
    typeof raw.schemaVersion === "number" && Number.isFinite(raw.schemaVersion)
      ? Math.max(1, Math.floor(raw.schemaVersion))
      : 1
  return { v: 1, schemaVersion, updatedAt: raw.updatedAt, data: raw.data }
}

export class BsgBridge {
  readonly embedded: boolean
  readonly storageKey: string
  lang: Lang
  theme: Theme
  completedLevels: number[]
  save: GameSaveEnvelope | null

  private reqSeq = 0
  private handlers: {
    onLang?: (lang: Lang) => void
    onTheme?: (theme: Theme) => void
    onSave?: (save: GameSaveEnvelope | null) => void
    onSaveAck?: (ack: SaveAckMessage) => void
  } = {}
  private boundHandler: (event: MessageEvent) => void

  constructor(slug: string) {
    this.storageKey = `bsg.game.${slug}.save.v1`
    const params = new URLSearchParams(window.location.search)
    this.embedded = params.get("embedded") === "1"
    this.lang = params.get("lang") === "en" ? "en" : "ru"
    this.theme = params.get("theme") === "light" ? "light" : "dark"
    const completedParam = params.get("completed")
    this.completedLevels = completedParam
      ? completedParam
          .split(",")
          .map((n) => Number.parseInt(n, 10))
          .filter((n) => Number.isFinite(n) && n > 0)
      : []
    this.save = this.embedded ? null : this.readStandaloneSave()

    this.boundHandler = (event: MessageEvent) => this.handleMessage(event)
    if (this.embedded) {
      window.addEventListener("message", this.boundHandler)
    }
  }

  listen(handlers: {
    onLang?: (lang: Lang) => void
    onTheme?: (theme: Theme) => void
    onSave?: (save: GameSaveEnvelope | null) => void
    onSaveAck?: (ack: SaveAckMessage) => void
  }): void {
    this.handlers = handlers
  }

  private readStandaloneSave(): GameSaveEnvelope | null {
    try {
      const raw = localStorage.getItem(this.storageKey)
      return raw ? normalizeSave(JSON.parse(raw)) : null
    } catch {
      return null
    }
  }

  private handleMessage(event: MessageEvent): void {
    const data = event.data as Partial<HostMessage> | null
    if (data?.channel !== "bsg-bridge" || data.v !== 1) return
    if (data.type === "host:init") {
      if (data.lang === "ru" || data.lang === "en") {
        this.lang = data.lang
        this.handlers.onLang?.(this.lang)
      }
      if (data.theme === "dark" || data.theme === "light") {
        this.theme = data.theme
        this.handlers.onTheme?.(this.theme)
      }
      if (Array.isArray(data.completedLevels)) {
        this.completedLevels = data.completedLevels.filter(
          (n): n is number => typeof n === "number" && Number.isFinite(n),
        )
      }
      if ("save" in data) {
        this.save = normalizeSave(data.save)
        this.handlers.onSave?.(this.save)
      }
    } else if (data.type === "host:lang" && (data.lang === "ru" || data.lang === "en")) {
      this.lang = data.lang
      this.handlers.onLang?.(this.lang)
    } else if (data.type === "host:theme" && (data.theme === "dark" || data.theme === "light")) {
      this.theme = data.theme
      this.handlers.onTheme?.(this.theme)
    } else if (data.type === "host:save_sync") {
      this.save = normalizeSave(data.save)
      this.handlers.onSave?.(this.save)
    } else if (data.type === "host:save_ack") {
      this.handlers.onSaveAck?.({
        ok: Boolean(data.ok),
        reqId: data.reqId,
        updatedAt: data.updatedAt,
        bytes: data.bytes,
        chunks: data.chunks,
        reason: data.reason,
        cleared: data.cleared,
      })
    }
  }

  private post(payload: Record<string, unknown>): void {
    if (!this.embedded || window.parent === window) return
    try {
      window.parent.postMessage({ channel: "bsg-bridge", v: 1, ...payload }, "*")
    } catch {
      // Standalone fallback
    }
  }

  notifyReady(): void {
    this.post({ type: "game:ready" })
  }

  haptic(kind: "tap" | "select"): void {
    this.post({ type: "game:haptic", kind })
  }

  unlockToken(tokenId: string): void {
    if (tokenId) this.post({ type: "game:token", tokenId })
  }

  completeLevel(levelId: number, totalLevels?: number): void {
    if (!Number.isFinite(levelId) || levelId <= 0) return
    const id = Math.floor(levelId)
    if (!this.completedLevels.includes(id)) {
      this.completedLevels.push(id)
    }
    this.post({
      type: "game:level_complete",
      levelId: id,
      ...(typeof totalLevels === "number" ? { totalLevels } : {}),
    })
  }

  reportScore(score: number): void {
    if (!Number.isFinite(score) || score <= 0) return
    this.post({ type: "game:score", score: Math.floor(score) })
  }

  saveGame(data: Record<string, unknown>, schemaVersion = 1): string {
    const reqId = `s${++this.reqSeq}`
    const env: GameSaveEnvelope = {
      v: 1,
      schemaVersion: Math.max(1, Math.floor(schemaVersion)),
      updatedAt: new Date().toISOString(),
      data,
    }
    this.save = env
    if (!this.embedded) {
      try {
        localStorage.setItem(this.storageKey, JSON.stringify(env))
      } catch {
        // Ignore restricted storage
      }
    }
    this.post({ type: "game:save", schemaVersion: env.schemaVersion, data, reqId })
    return reqId
  }

  clearSave(): string {
    const reqId = `c${++this.reqSeq}`
    this.save = null
    if (!this.embedded) {
      try {
        localStorage.removeItem(this.storageKey)
      } catch {
        // Ignore restricted storage
      }
    }
    this.post({ type: "game:save_clear", reqId })
    return reqId
  }

  requestExit(): void {
    this.post({ type: "game:exit" })
  }

  dispose(): void {
    window.removeEventListener("message", this.boundHandler)
  }
}
```

### Особенности Godot 4 HTML5 и Unity WebGL

- **Godot 4:** отправляй события через `JavaScriptBridge.eval('window.parent.postMessage({"channel":"bsg-bridge","v":1,"type":"game:ready"}, "*")')`, а входящие сообщения `host:*` лови в `window.addEventListener("message", ...)` в обёртке `index.html` и пробрасывай в сцену через `JavaScriptBridge.create_callback(...)`.
- **Unity WebGL:** добавь `.jslib`-плагин, который отправляет `postMessage` и пересылает `host:init.save`, `host:lang`, `host:save_sync` в объект сцены через `SendMessage`.

---

## 4. Формат архива для передачи владельцу (`<slug>-bsg-package.zip`)

**Важно:** все файлы должны лежать **сразу в корне архива**, без лишней внешней папки-обёртки!

```text
<slug>-bsg-package.zip
  package.bsg.json       # метаданные для каталога и профиля платформы
  cover.png              # квадратная обложка 1:1 (512x512 или 1024x1024), БЕЗ текста
  CHECKLIST.md           # короткий отчёт о проверках, управлении, размере и ассетах
  game/
    game.json            # манифест для сборщика платформы (type: "static")
    index.html           # точка входа готовой production-сборки
    ASSETS-LICENSE.md    # если есть внешние открытые ассеты
    ...                  # собранные JS/CSS/WASM/модели/текстуры/аудио (только ./ пути)
```

### Почему в архиве всегда `type: "static"`

Платформа `Bald-Shoes-Games-Hub` **не устанавливает npm-зависимости сторонних игр**. Поэтому в Режиме A ты обязан сам выполнить production-сборку с относительными путями (`vite build --base ./`, Webpack `publicPath: "./"`, экспорт Godot/Unity и т. д.) и положить в `game/` только готовые статические файлы.

**Не клади в архив:** `node_modules/`, `.git/`, `*.map`, исходники вне сборки, тесты, логи, кэши, временный HTML-стенд.

### `game/game.json`

```json
{
  "id": "my-game",
  "type": "static",
  "entry": "index.html",
  "title": { "ru": "Название игры", "en": "Game Title" },
  "totalLevels": 8
}
```

Поле `totalLevels` указывай только если в игре есть уровни-испытания (`game:level_complete`). `id` – латиница в `kebab-case`, совпадает с `<slug>`.

### `package.bsg.json`

```json
{
  "formatVersion": 1,
  "id": "my-game",
  "cover": "cover.png",
  "pixelArt": false,
  "totalLevels": 8,
  "title": { "ru": "Название игры", "en": "Game Title" },
  "genre": { "ru": "Аркада", "en": "Arcade" },
  "pitch": {
    "ru": "Короткое описание игры в 1-2 предложения без воды.",
    "en": "Short 1-2 sentence game pitch without fluff."
  },
  "tokens": [
    {
      "id": "my-game-first-win",
      "xp": 30,
      "title": { "ru": "Первый забег", "en": "First Run" },
      "desc": {
        "ru": "Заверши первый забег в игре",
        "en": "Finish your first run in the game"
      },
      "iconHint": "trophy"
    }
  ],
  "saveSchemaVersion": 1,
  "engine": "threejs-vite",
  "controls": {
    "mobile": "Свайпы влево/вправо, вверх (прыжок), вниз (подкат)",
    "desktop": "Стрелки или WASD, Space (прыжок), P (пауза)"
  }
}
```

Правила полей:
- `cover.png` – квадратная `1:1` (`512×512` или `1024×1024`, допустимы PNG/WEBP/SVG), **без текста и логотипов**, в визуальном стиле самой игры (название рисует сама платформа).
- `pixelArt: true` включай только для настоящего пиксель-арта (`image-rendering: pixelated`).
- `tokens` – 0–3 осмысленных редких жетона без пустого гринда и технических названий. Префикс `id` делай уникальным (`<slug>-...`).
- `totalLevels` опускай (или `null`), если уровней-испытаний нет.

### `CHECKLIST.md`

Краткий отчёт на русском: название и `id`, движок, размер архива и `game/`, какие проверки пройдены (загрузка из подпапки `/games/<slug>/`, `embedded=1`, `bsg-bridge`, отсутствие ошибок в консоли, размер экрана `393×852` и ПК), управление, список открытых ассетов и известные ограничения.

---

## 5. Самопроверка перед упаковкой `.zip`

1. **Относительные пути и отсутствие CDN.** Проверь, что в `game/index.html` и собранных JS/CSS нет ведущих `/` в путях ресурсов (`/assets/...`, `/models/...`, `/games/...`) и нет runtime-ссылок на чужие CDN (шрифты, библиотеки, модели). В Vite ставь `base: "./"` и импортируй файлы через ES-импорт или `?url`.
2. **Нет `U+2014`.** Пройдись по `package.bsg.json`, `game/game.json`, `CHECKLIST.md` и исходным текстам – убедись, что длинного тире (`U+2014`) нет.
3. **Запуск из подпапки `/games/<slug>/` (имитация GitHub Pages).** Положи `game/` во временную папку `<tmp>/games/<slug>/`, подними локальный HTTP-сервер в `<tmp>` и проверь:
   - по адресу `/games/<slug>/` игра открывается без платформы, 0 `404` и 0 `console.error` / `pageerror`;
   - виден красивый главный экран с собственным логотипом, стилем и живым фоном.
4. **Проверка `bsg-bridge` v1 и отступа `embedded=1`.** Временно положи рядом (НЕ внутрь `game/`) проверочный `bsg-test-host.html`, открой его в браузере (включая мобильную ширину `393×852`):

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>BSG Test Host</title>
  <style>
    html, body { margin: 0; height: 100%; font-family: system-ui, sans-serif; }
    iframe { width: 100%; height: 100%; border: 0; display: block; }
    .back { position: fixed; top: 10px; left: 10px; width: 104px; height: 52px; border-radius: 14px; background: rgba(20,20,21,.72); color: #fff; border: 1px solid rgba(255,255,255,.3); font-weight: 700; display: grid; place-items: center; pointer-events: none; }
    pre { position: fixed; right: 8px; bottom: 8px; max-width: 92vw; max-height: 30vh; overflow: auto; margin: 0; padding: 8px; background: rgba(0,0,0,.78); color: #9effa9; font-size: 11px; border-radius: 8px; }
  </style>
</head>
<body>
  <iframe id="f" src="./games/MY_SLUG/index.html?embedded=1&lang=ru&theme=dark"></iframe>
  <div class="back">&lt; Назад</div>
  <pre id="log">Waiting for game:ready...</pre>
  <script>
    const f = document.getElementById("f"), log = document.getElementById("log")
    const out = (m) => { log.textContent += "\n" + m; log.scrollTop = log.scrollHeight }
    window.addEventListener("message", (e) => {
      if (e.data?.channel !== "bsg-bridge" || e.data?.v !== 1) return
      out("<- " + JSON.stringify(e.data))
      if (e.data.type === "game:ready") {
        f.contentWindow.postMessage({ channel: "bsg-bridge", v: 1, type: "host:init", lang: "ru", theme: "dark", completedLevels: [], save: null }, "*")
      } else if (e.data.type === "game:save") {
        f.contentWindow.postMessage({ channel: "bsg-bridge", v: 1, type: "host:save_ack", ok: true, reqId: e.data.reqId, updatedAt: new Date().toISOString(), bytes: JSON.stringify(e.data.data).length, chunks: 1 }, "*")
      }
    })
  </script>
</body>
</html>
```

   Убедись, что:
   - плавающий макет `< Назад` (`104×52 px`) **не перекрывает** логотип, монеты, паузу и кнопки игры;
   - в логе приходят `game:ready`, а во время игры – `game:save`, `game:score`, при необходимости `game:token` / `game:level_complete`;
   - после проверки удали временный стенд, чтобы он не попал в архив.
5. **Размер архива.** Ориентир для Telegram Mini App – до `15–25 МБ` (сжатие текстур/аудио, без лишних исходников). Если больше – явно предупреди владельца в `CHECKLIST.md` и в ответе.

---

## 6. Команды сборки архива и отчёт пользователю

Сложи `package.bsg.json`, `cover.png`, `CHECKLIST.md` и папку `game/` в рабочую папку `bsg-package/` и упакуй её **содержимое** (файлы должны лежать сразу в корне `.zip`):

**PowerShell (Windows):**
```powershell
Compress-Archive -Path bsg-package\* -DestinationPath my-game-bsg-package.zip -Force
```

**bash (Linux / macOS):**
```bash
cd bsg-package && zip -r ../my-game-bsg-package.zip . -x "*.map" ".DS_Store"
```

**Python (кроссплатформенно):**
```bash
python -c "import os,zipfile; r='bsg-package'; z=zipfile.ZipFile('my-game-bsg-package.zip','w',zipfile.ZIP_DEFLATED); [z.write(os.path.join(dp,f),os.path.relpath(os.path.join(dp,f),r)) for dp,_,fs in os.walk(r) for f in fs if not f.endswith('.map') and f!='.DS_Store']; z.close()"
```

Обязательно проверь оглавление архива (что в корне сразу `package.bsg.json`, `cover.png`, `CHECKLIST.md`, `game/game.json`, `game/index.html`, и нет `node_modules/`):
- PowerShell: `Add-Type -AssemblyName System.IO.Compression.FileSystem; [IO.Compression.ZipFile]::OpenRead("my-game-bsg-package.zip").Entries.FullName`
- bash: `unzip -l my-game-bsg-package.zip`

В финальном ответе пользователю укажи:
1. Путь к готовому `<slug>-bsg-package.zip` и его размер.
2. Что было проверено (запуск из `/games/<slug>/`, `embedded=1`, `393×852` и ПК, события `bsg-bridge`, отсутствие `404` и ошибок в консоли).
3. Список предложенных жетонов (`tokens`) и открытых ассетов/лицензий.
4. Любые ограничения или что требует живой проверки на смартфоне.

---

## 7. Импорт архива в `Bald-Shoes-Games-Hub` (для владельца / Режим B)

### Импорт готового `<slug>-bsg-package.zip`

1. Распакуй `game/` в `games/<slug>/` (должны появиться `games/<slug>/game.json` и `games/<slug>/index.html`).
2. Скопируй `cover.png` в `app/src/assets/art/<slug>.png`.
3. Добавь запись в `app/src/catalog.ts` из `package.bsg.json` (`id`, `status: "playable"`, `pixelArt`, `art`, `entry: "./games/<slug>/index.html"`, `totalLevels`, `title`, `genre`, `pitch`).
4. Если в `package.bsg.json` есть `tokens`, добавь их в `STUDIO_TOKENS` (`app/src/profile.ts`) и иконки в `TOKEN_ICONS` (`app/src/main.ts`).
5. При необходимости добавь Playwright-тест `tests/<slug>.spec.ts` (автономный запуск, встроенный запуск через каталог, скриншоты).
6. Выполни `npm run app:build && npm run handoff`, проверь сборку `dist/app/games/<slug>/` и обнови `docs/CURRENT.md`.

### Если игра разрабатывается прямо внутри `Bald-Shoes-Games-Hub`

В `games/<slug>/game.json` доступны 3 типа сборки для `tools/build-games.mjs`:
- `"type": "vite"` – исходники на TS/JS/React/Phaser/PixiJS/Three.js (`vite build` с `--base ./`).
- `"type": "static"` – готовый статический экспорт (при необходимости укажи `"distDir": "build"`).
- `"type": "command"` – собственная сборка (`"buildCommand": "npm run build"`, `"outDir": "dist"`).

Добавь dev-скрипт `"game:<slug>"` в корневой `package.json`, затем прогони `node tools/workspace.mjs check`, `npm run format && npm run lint && npm run typecheck`, `npm run app:build` и `npm run handoff`.

---

## 8. Частые грабли

- **Лишняя папка-обёртка в архиве:** архивируй *содержимое* `bsg-package/`, чтобы `package.bsg.json` и `game/` лежали прямо в корне `.zip`.
- **`node_modules/`, исходники или `*.map` внутри `game/`:** для внешнего архива клади только готовую статическую сборку (`type: "static"`).
- **Абсолютные пути `/assets/...` или забытый `base: "./"`:** игра сломается внутри `/games/<slug>/` и на GitHub Pages.
- **Runtime-загрузка с чужих CDN:** модели, текстуры, звуки и шрифты должны лежать внутри `game/`.
- **Текст на `cover.png`:** обложка должна быть чистой (название поверх рисует платформа).
- **Копирование стиля платформы (`#141415` / `#ff612f` / `Rubik`) или старт сразу в геймплей без главного экрана.**
- **Перекрытие с кнопкой «Назад» (`104×52 px` в левом верхнем углу) на ширине `393px`.**
- **Запись `saveGame()` в `requestAnimationFrame`:** перегрузит `CloudStorage` – сохраняй только на контрольных точках.
- **Символ `U+2014`:** заменяй на `–` или `-`.
