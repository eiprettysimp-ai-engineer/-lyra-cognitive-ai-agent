# Lyra 2.0 — Multimodal Cognitive AI Agent

[![n8n](https://img.shields.io/badge/automation-n8n-orange)](https://n8n.io/)
[![MongoDB Atlas](https://img.shields.io/badge/database-MongoDB%20Atlas-green)](https://www.mongodb.com/atlas)
[![Telegram Mini App](https://img.shields.io/badge/Telegram-Mini%20App-26A5E4)](https://core.telegram.org/bots/webapps)

**[Open the Live Mini App & Setup Wizard](https://eiprettysimp-ai-engineer.github.io/-lyra-cognitive-ai-agent/admin/)**

Lyra is a stateful, multimodal Telegram AI agent orchestrated by n8n. The project is made up of two workflows: the cognitive core and a separately protected Admin API. MongoDB Atlas stores conversation context, semantic memories, personality state, user portraits, configuration, and rollback history.

## Architecture

### `Lyra 2.0.json` — Cognitive Core

- **Multimodal vision:** incoming Telegram photos are described by Groq Vision; the visual context is combined with the user's message before the core agent responds.
- **Hybrid vector memory:** Google Gemini `gemini-embedding-001` creates 768-dimensional embeddings. MongoDB Atlas `$vectorSearch` retrieves semantically relevant `long_term_memory` entries, scoped by `chatId`; regular long-term memory retrieval provides a fallback when vector retrieval is unavailable or has no usable result.
- **Conversation memory and portraits:** `short_term_memory` keeps recent context, `long_term_memory` stores important facts, and `user_models` holds an evolving individual portrait of each conversation partner.
- **Self-reflection and versioning:** the reflector periodically updates personality beliefs and traits. Before state changes, snapshots are written to `changelog` for audit and rollback.
- **Proactive triggers:** a scheduled initiative loop checks inactivity and recent proactive messages, then can start a context-aware conversation.

### `Lyra Admin API.json` — Protected Admin Microservice

This separate n8n workflow exposes four webhook endpoints:

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/lyra-admin/dashboard` | `GET` | Read dashboard data for users, personality, memories, and settings |
| `/lyra-admin/rollback` | `POST` | Restore a personality snapshot from `changelog` |
| `/lyra-admin/memory-delete` | `POST` | Delete a selected long-term memory |
| `/lyra-admin/settings` | `POST` | Update the agent's runtime configuration |

Requests are authorized with the `x-admin-secret` header. The secret and dynamic bot configuration are stored in the `bot_settings` document with `_id: "global"`.

## Telegram Mini App & Admin Dashboard

`admin/index.html` provides the Telegram Mini App and browser-based admin dashboard. It supports user management, visual inspection of personality weights, one-click rollback to a `changelog` version, long-term memory search and deletion, and runtime settings management. Its embedded Setup Wizard uses the n8n REST API to create credentials and import the cognitive-core workflow. The Admin API workflow is a separate artifact and must also be imported and activated; the Wizard currently does not import it.

## Quick Setup

1. In MongoDB Atlas, create the `lyra_memory` database and the `memory_vector_index` Search index on `long_term_memory`, with this vector configuration:

   ```json
   {
     "fields": [
       { "type": "vector", "path": "embedding", "numDimensions": 768, "similarity": "cosine" },
       { "type": "filter", "path": "chatId" }
     ]
   }
   ```

2. Create the `bot_settings` collection and insert a global settings document. Replace the placeholder with a strong secret and use the same value in the Admin Dashboard:

   ```json
   { "_id": "global", "adminSecret": "replace-with-a-strong-secret" }
   ```

3. Import both `Lyra 2.0.json` and `Lyra Admin API.json` into n8n, or use the Setup Wizard to create credentials and deploy the cognitive core, then import the Admin API workflow separately.
4. Configure Telegram, Groq, Gemini, and MongoDB credentials. Use the `lyra_memory` database; collections such as `short_term_memory`, `long_term_memory`, `personality_state`, `user_models`, and `changelog` are populated by the workflows.
5. Set the Admin API webhook URLs and `x-admin-secret` in the dashboard connection, then test and activate both workflows in n8n.

---

# Lyra 2.0 — Мультимодальный когнитивный ИИ-агент

[![n8n](https://img.shields.io/badge/automation-n8n-orange)](https://n8n.io/)
[![MongoDB Atlas](https://img.shields.io/badge/database-MongoDB%20Atlas-green)](https://www.mongodb.com/atlas)
[![Telegram Mini App](https://img.shields.io/badge/Telegram-Mini%20App-26A5E4)](https://core.telegram.org/bots/webapps)

**[Открыть Live Mini App и Setup Wizard](https://eiprettysimp-ai-engineer.github.io/-lyra-cognitive-ai-agent/admin/)**

Лира — мультимодальный Telegram-агент с сохранением состояния, оркестрируемый через n8n. Проект состоит из двух воркфлоу: когнитивного ядра и отдельно защищённого Admin API. MongoDB Atlas хранит контекст диалогов, семантические воспоминания, состояние личности, портреты собеседников, конфигурацию и историю откатов.

## Архитектура

### `Lyra 2.0.json` — когнитивное ядро

- **Мультимодальное зрение:** входящие фотографии из Telegram описывает Groq Vision; визуальный контекст объединяется с сообщением пользователя перед ответом основного агента.
- **Гибридная векторная память:** Google Gemini `gemini-embedding-001` создаёт эмбеддинги размерности 768. MongoDB Atlas `$vectorSearch` ищет семантически связанные записи `long_term_memory` с фильтром по `chatId`; обычная загрузка долговременной памяти служит fallback, если векторный поиск недоступен или не дал подходящих результатов.
- **Память диалогов и портреты:** `short_term_memory` хранит недавний контекст, `long_term_memory` — важные факты, а `user_models` — индивидуальный развивающийся портрет каждого собеседника.
- **Саморефлексия и версионирование:** рефлектор периодически обновляет убеждения и черты личности. Перед изменениями состояния снимки записываются в `changelog` для аудита и отката.
- **Проактивные триггеры:** запланированный цикл инициативы проверяет неактивность и недавние проактивные сообщения, после чего может начать контекстный диалог.

### `Lyra Admin API.json` — защищённый микросервис администрирования

Отдельный n8n workflow предоставляет четыре webhook-эндпоинта:

| Эндпоинт | Метод | Назначение |
| --- | --- | --- |
| `/lyra-admin/dashboard` | `GET` | Получение данных панели: пользователи, личность, память и настройки |
| `/lyra-admin/rollback` | `POST` | Восстановление снимка личности из `changelog` |
| `/lyra-admin/memory-delete` | `POST` | Удаление выбранного воспоминания |
| `/lyra-admin/settings` | `POST` | Обновление динамической конфигурации агента |

Запросы авторизуются заголовком `x-admin-secret`. Секрет и динамические настройки бота хранятся в документе `bot_settings` с `_id: "global"`.

## Telegram Mini App и Admin Dashboard

`admin/index.html` — Telegram Mini App и браузерная панель администратора. Интерфейс позволяет управлять пользователями, визуально анализировать веса личности, откатываться к версии из `changelog` в один клик, искать и удалять долговременные воспоминания, а также менять runtime-настройки. Встроенный Setup Wizard обращается к n8n REST API, создаёт credentials и импортирует когнитивное ядро. Admin API — отдельный артефакт: его тоже нужно импортировать и активировать; текущая версия Wizard его не импортирует.

## Быстрый запуск

1. В MongoDB Atlas создайте базу `lyra_memory` и Search-индекс `memory_vector_index` для коллекции `long_term_memory` со следующей конфигурацией вектора:

   ```json
   {
     "fields": [
       { "type": "vector", "path": "embedding", "numDimensions": 768, "similarity": "cosine" },
       { "type": "filter", "path": "chatId" }
     ]
   }
   ```

2. Создайте коллекцию `bot_settings` и добавьте глобальный документ настроек. Замените значение-заглушку надёжным секретом и укажите его в Admin Dashboard:

   ```json
   { "_id": "global", "adminSecret": "replace-with-a-strong-secret" }
   ```

3. Импортируйте в n8n оба файла — `Lyra 2.0.json` и `Lyra Admin API.json` — либо воспользуйтесь Setup Wizard для создания credentials и установки когнитивного ядра, а Admin API импортируйте отдельно.
4. Настройте credentials Telegram, Groq, Gemini и MongoDB. Используйте базу `lyra_memory`; коллекции `short_term_memory`, `long_term_memory`, `personality_state`, `user_models` и `changelog` будут заполняться воркфлоу.
5. Укажите URL webhook Admin API и `x-admin-secret` при подключении панели, затем проверьте и активируйте оба воркфлоу в n8n.

## Visual Proof & Architecture

### n8n Workflows
![Lyra 2.0 Cognitive Core](assets/workflow-lyra.png)
![Lyra Admin API Microservice](assets/workflow-admin-api.png)

### Telegram Mini App & Admin Dashboard
![Users Overview](assets/admin-users.png)
![Personality Evolution & Rollback](assets/admin-personality.png)
![Long-Term Semantic Memory](assets/admin-memory.png)
![Runtime Settings](assets/admin-settings.png)
![One-Click Setup Wizard](assets/admin-wizard.png)
