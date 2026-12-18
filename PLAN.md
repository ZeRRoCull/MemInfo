# Plan — План разработки MemInfo

## Обзор проекта
Локальное веб-приложение для семантического поиска по личным документам (RAG в браузере).
- 100% локально, ничего не уходит в сеть
- Поддержка русского и английского языков интерфейса
- PWA — установка как приложение, офлайн-работа

---

## Архитектура (MVP)

```
┌─────────────────────────────────────────────────────────────┐
│                      Main Thread (UI)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ Folder Picker│  │ Search Input │  │ Results List     │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                   │            │
│         ▼                 ▼                   ▼            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              App State (React/Vue/Svelte)            │  │
│  │  - selectedFolderHandle  - searchQuery               │  │
│  │  - indexingProgress      - results                   │  │
│  │  - currentLanguage       - settings                  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
         ┌──────────────────┐  ┌──────────────────┐
         │  IndexedDB       │  │  Web Worker      │
         │  (Dexie)         │  │  (Indexing)      │
         │                  │  │                  │
         │ - chunks[]       │  │ - File reading   │
         │ - embeddings[]   │  │ - Chunking       │
         │ - files[]        │  │ - Embeddings     │
         │ - settings       │  │ - DB writes      │
         └──────────────────┘  └──────────────────┘
```

---

## Технологический стек

| Слой | Выбор | Причина |
|------|-------|---------|
| Сборка | Vite + TypeScript | Быстрый, современный, отличная DX |
| UI | React 18 + TypeScript | Экосистема, типы, компоненты |
| Стили | CSS Modules / Tailwind | Простота, без рантайма |
| PWA | vite-plugin-pwa | Workbox, манифест, автообновление |
| Файлы | File System Access API | Нативный доступ к папке |
| Текст | remark (md), mammoth (docx), pdf.js (PDF) | Стандарты де-факто |
| Эмбеддинги | Transformers.js (ONNX) | WebGPU/WASM, офлайн, мультиязычные модели |
| Векторный поиск | IndexedDB (Dexie) + Float32Array | Простота, до 10к чанков — быстро |
| Worker | Comlink | Удобная RPC к воркеру |
| i18n | react-i18next | Стандарт для React |

---

## Модели эмбеддингов (приоритет)

1. **multilingual-e5-small** — 33 МБ, 384 dim, хорошее качество на русском
2. **bge-m3** — ~600 МБ, 1024 dim, лучшее качество, но тяжелая
3. **paraphrase-multilingual-MiniLM** — 90 МБ, 384 dim, среднее

**Решение для MVP:** `multilingual-e5-small` — баланс размера и качества.

---

## Фаза 1: MVP (2-3 недели)

### 1.1 Настройка проекта (День 1)
- [ ] `npm create vite@latest meminfo -- --template react-ts`
- [ ] Установить зависимости: `dexie`, `transformers.js`, `comlink`, `react-i18next`, `i18next`, `remark`, `remark-parse`, `remark-rehype`, `rehype-stringify`, `mammoth`, `pdfjs-dist`, `vite-plugin-pwa`, `workbox-window`
- [ ] Настроить TypeScript strict mode
- [ ] Настроить ESLint + Prettier
- [ ] Настроить PWA плагин (manifest, SW)

### 1.2 i18n инфраструктура (День 1-2)
- [ ] Настроить `react-i18next` с детекцией языка
- [ ] Создать `locales/ru.json` и `locales/en.json`
- [ ] Добавить переключатель языка в UI (сохранение в localStorage)
- [ ] Ключи: UI labels, сообщения прогресса, ошибки, настройки

### 1.3 UI: Выбор папки (День 2)
- [ ] Кнопка "Выбрать папку" → `showDirectoryPicker()`
- [ ] Сохранить `FileSystemDirectoryHandle` в IndexedDB (через Dexie)
- [ ] При повторном открытии — восстановить доступ (запросить разрешение)
- [ ] Индикатор выбранной папки

### 1.4 Чтение файлов (День 3-4)
- [ ] Рекурсивный обход папки
- [ ] Фильтр по расширениям: `.md`, `.txt` (MVP), позже `.pdf`, `.docx`
- [ ] Извлечение текста:
  - `.md` → `remark` + `rehype-stringify` → plain text
  - `.txt` → `File.text()`
- [ ] Хранение в IndexedDB: `files` таблица (id, path, name, hash, mtime, content)

### 1.5 Чанкинг (День 4-5)
- [ ] Стратегия: разбиение по заголовкам (`#`, `##`, `###`) и абзацам
- [ ] Целевой размер: 300-500 слов, перекрытие 50 слов
- [ ] Метаданные чанка: fileId, chunkIndex, startChar, endChar, headingPath
- [ ] Таблица `chunks` в IndexedDB

### 1.6 Web Worker для индексации (День 5-7)
- [ ] Создать worker entry point (`worker/index.ts`)
- [ ] Comlink для RPC: `startIndexing(folderHandle)`, `getProgress()`, `cancel()`
- [ ] В воркере:
  - Инициализация Transformers.js + загрузка модели
  - Потоковая обработка файлов: чтение → чанкинг → эмбеддинг → запись в DB
  - Прогресс: `filesProcessed`, `chunksCreated`, `currentFile`, `stage`
- [ ] Главный поток: UI прогресс-бар, отмена, ошибки

### 1.7 Эмбеддинги (День 6-7)
- [ ] `Xenova/multilingual-e5-small` через `@xenova/transformers`
- [ ] WebGPU если доступен, иначе WASM
- [ ] Кэширование модели в IndexedDB (Transformers.js делает сам)
- [ ] Батчинг эмбеддингов (по 8-16 чанков) для скорости
- [ ] Нормализация векторов (для косинусного сходства = dot product)

### 1.8 Поиск (День 7-8)
- [ ] В главном потоке (не в воркере):
  - Эмбеддинг запроса (transformers.js, та же модель)
  - Косинусный поиск: перебор всех векторов из IndexedDB
  - Топ-K результатов (K=10-20)
- [ ] Оптимизация: загрузка всех векторов в `Float32Array` один раз при старте поиска
- [ ] Ранжирование: score + boost за точное совпадение терминов (простой BM25 позже)

### 1.9 UI поиска (День 8-9)
- [ ] Поле ввода с debounce (300ms)
- [ ] Список результатов: название файла, путь, фрагмент текста (snippet), score
- [ ] Клик → открыть файл (или показать контекст)
- [ ] Подсветка совпадений в сниппете
- [ ] Состояние: пустой запрос, загрузка, нет результатов, ошибка

### 1.10 Настройки и полировка (День 9-10)
- [ ] Страница настроек: модель эмбеддингов, размер чанка, язык UI
- [ ] Переиндексация (кнопка "Обновить индекс")
- [ ] Очистка индекса
- [ ] Обработка ошибок: нет доступа к папке, модель не загрузилась, память
- [ ] Тестирование на ~1000 файлов

---

## Фаза 2: PDF, DOCX, OCR (1-2 недели)

### 2.1 PDF (pdf.js)
- [ ] `pdfjs-dist` + worker
- [ ] Извлечение текста по страницам
- [ ] Сохранение номеров страниц в метаданных чанка

### 2.2 DOCX (mammoth)
- [ ] `mammoth.extractRawText({ arrayBuffer })`

### 2.3 OCR (опционально, tesseract.js)
- [ ] Для изображений и скан-PDF
- [ ] Тяжелое, делаем по требованию

---

## Фаза 3: Гибридный поиск и инкрементальность (1-2 недели)

### 3.1 BM25 / полнотекстовый поиск
- [ ] Orama или собственный inverted index в IndexedDB
- [ ] Комбинация: `0.7 * semantic_score + 0.3 * bm25_score`
- [ ] Бустинг точных совпадений (фамилии, коды, названия)

### 3.2 Инкрементальная индексация
- [ ] Хранение хеша (SHA-256) или mtime+size для каждого файла
- [ ] При переиндексации: сравнить → обновить только изменённые
- [ ] Удаление чанков удалённых файлов

### 3.3 Прогресс и UX
- [ ] Детальные стадии: "Чтение файлов", "Чанкинг", "Эмбеддинги", "Сохранение"
- [ ] Оценка времени осталось
- [ ] Пауза/продолжение

---

## Фаза 4: Генерация ответов — RAG (2-3 недели)

### 4.1 Вариант А: WebLLM (браузер)
- [ ] `@mlc-ai/web-llm` — Llama/Qwen/Gemma на WebGPU
- [ ] Модель ~2-4 ГБ, требует WebGPU

### 4.2 Вариант Б: Ollama / LM Studio (localhost)
- [ ] API на `http://localhost:11434`
- [ ] Браузер = тонкий клиент, тяжёлая модель снаружи
- [ ] Проще для пользователя с GPU

### 4.3 Реализация
- [ ] Контекст: топ-5 чанков → промпт с инструкцией цитировать источники
- [ ] Стриминг ответа (WebLLM или fetch stream)
- [ ] UI: чат-подобный интерфейс, ссылки на источники
- [ ] Настройка: выбор провайдера, модель, температура

---

## Фаза 5: Нативное приложение (по необходимости)

### 5.1 Tauri v2
- [ ] Rust бэкенд для фоновой индексации, файловых системных событий
- [ ] WebView фронтенд (тот же React код)
- [ ] Автозапуск, системный трей, глобальные хоткеи

---

## Структура папок (предлагаемая)

```
meminfo/
├── public/
│   └── vite.svg
├── src/
│   ├── main.tsx                 # Entry point
│   ├── App.tsx                  # Root component
│   ├── i18n/
│   │   ├── index.ts             # i18n init
│   │   ├── locales/
│   │   │   ├── ru.json
│   │   │   └── en.json
│   ├── components/
│   │   ├── FolderPicker.tsx
│   │   ├── SearchBox.tsx
│   │   ├── ResultsList.tsx
│   │   ├── ResultItem.tsx
│   │   ├── ProgressBar.tsx
│   │   ├── LanguageSwitcher.tsx
│   │   └── SettingsPanel.tsx
│   ├── hooks/
│   │   ├── useIndexing.ts       # Worker interaction
│   │   ├── useSearch.ts         # Search logic
│   │   └── useFolder.ts         # File System Access API
│   ├── worker/
│   │   ├── index.ts             # Worker entry (Comlink)
│   │   ├── fileReader.ts        # File reading + text extraction
│   │   ├── chunker.ts           # Chunking logic
│   │   └── embedder.ts          # Transformers.js embeddings
│   ├── db/
│   │   ├── index.ts             # Dexie schema + instance
│   │   └── migrations.ts        # Schema versions
│   ├── services/
│   │   ├── embedding.ts         # Main-thread embedder for queries
│   │   └── search.ts            # Cosine similarity search
│   ├── types/
│   │   ├── file.ts
│   │   ├── chunk.ts
│   │   └── search.ts
│   ├── styles/
│   │   ├── globals.css
│   │   └── variables.css
│   └── utils/
│       ├── hash.ts              # SHA-256 for incremental indexing
│       └── format.ts            # Date, size formatting
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── MEMORY.md, PLAN.md
```

---

## Приоритеты и риски

| Риск | Митигация |
|------|-----------|
| Первая индексация медленная (минуты) | Прогресс-бар, инкрементальность, Web Worker |
| Модель эмбеддингов не грузится / память | Fallback на WASM, чёткие ошибки, требования к RAM |
| File System Access API — только Chrome/Edge | Документировать, позже Tauri для кроссплатформы |
| Качество на русском | Тест на своих данных, выбор модели, гибридный поиск |
| IndexedDB лимиты | Очистка старых индексов, предупреждение при >50к чанков |

---

## Критерии готовности MVP

1. Пользователь выбирает папку с `.md`/`.txt` файлами
2. Индексация проходит в фоне с прогресс-баром
3. Поиск по смыслу работает: запрос "налоговый вычет" находит релевантные заметки без точного совпадения
4. Результаты показывают файл, путь, сниппет, релевантность
5. Интерфейс переключается между русским и английским
6. При повторном открытии папка восстанавливается (запрос разрешения)
7. Всё работает офлайн после первой загрузки модели

---

## Следующие шаги (Immediate)

1. `npm create vite@latest meminfo -- --template react-ts`
2. Установить все зависимости
3. Настроить i18n с ru/en локалями
4. Создать базовый UI: FolderPicker + SearchBox + ResultsList
5. Настроить Dexie схему
6. Создать Web Worker заготовку с Comlink