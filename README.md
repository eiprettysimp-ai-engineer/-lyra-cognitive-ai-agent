# Lyra 2.0 — Multimodal Cognitive AI Agent with Multi-Layered Memory & Self-Reflection

**Lyra 2.0** is an autonomous, stateful, multimodal AI agent built on **n8n**, **MongoDB**, and **LLMs (Groq / Gemini)**. Unlike standard stateless chatbots, Lyra perceives both text and images, maintains human-like multi-layered memory, dynamically evolves her own personality traits and belief weights over time, creates rollback snapshots before self-editing, and proactively initiates conversations.

## 🧠 Core Architecture & Features

* **Multimodal Vision & Model Routing:**
  * Dynamically detects incoming images via Telegram (`message.photo`), downloads the highest-resolution file, and routes it through a dedicated **Groq Vision Model** before passing the visual context + user caption to the core persona agent.
  * Optimizes latency (~4s end-to-end) and token usage by separating visual perception from deep personality reasoning, while storing image insights in long-term memory.
* **Multi-Layered Cognitive Memory (MongoDB):**
  * **Short-Term Memory (`short_term_memory`):** Sliding context window of the last 15 messages with exact ISO timestamps and multi-tenant `chatId` isolation.
  * **Long-Term Episodic Memory (`long_term_memory`):** Automatically extracts key facts and episodes from conversations, assigning semantic tags and importance scores (`0.0–1.0`).
  * **Dynamic Personality State (`personality_state`):** Stores evolving beliefs, desires, and weighted behavioral tags (e.g., `curiosity`, `restlessness`, `caution`).
* **Autonomous Self-Reflection & State Versioning (`changelog`):**
  * Every 15 user messages per chat, a dedicated **Reflector Agent** analyzes recent interactions, extracts long-term memories, and smoothly updates the agent's belief weights.
  * Before every state mutation, the system saves a timestamped snapshot into `changelog` for full auditability and rollback capability.
* **Proactive Initiative Loop (Event-Driven Triggers):**
  * A scheduled background workflow evaluates user inactivity windows (3–48 hours), prevents consecutive spam (`proactive: true` flag), checks current personality weights, and decides whether to initiate a context-aware follow-up message.
  * Includes a **Manual Override / Debug Endpoint** for instant testing of proactive triggers.
* **Production Safeguards:**
  * Multi-tenant data isolation via `chatId` aggregation pipelines.
  * Automatic message chunking (`Split Long Reply`) to respect Telegram's 4096-character limit.
  * Fault-tolerant memory persistence independent of delivery status.

## 🛠 Tech Stack
* **Orchestration:** n8n (38-node dual-pipeline multimodal workflow)
* **Database:** MongoDB Atlas (Aggregation pipelines, multi-collection state management)
* **LLMs & Vision:** Groq (`openai/gpt-oss-120b`, `llama-4-scout` Vision), Google Gemini API
* **Interface:** Telegram Bot API

## 🚀 Quick Setup
1. Import `Lyra 2.0.json` into your **n8n** instance.
2. Connect your **Telegram Bot API**, **MongoDB Atlas**, and **Groq / Gemini** credentials.
3. Create a MongoDB database named `lyra_memory` (collections `short_term_memory`, `long_term_memory`, `personality_state`, and `changelog` are populated automatically).
4. Activate (Publish) the workflow.

## 📸 Visual Proof & Architecture
![n8n Cognitive Workflow](architecture-workflow-lyra.png)
![MongoDB Memory & Reflection State](mongodb-memory-state.png)

---

## 🇷🇺 Lyra 2.0 — Мультимодальный когнитивный ИИ-агент с многоуровневой памятью и саморефлексией

**Lyra 2.0** — это автономный мультимодальный ИИ-агент с сохранением состояния (stateful), построенный на стеке **n8n**, **MongoDB** и **LLM (Groq / Gemini)**. В отличие от обычных чат-ботов, Лира воспринимает не только текст, но и фотографии, обладает многоуровневой человекоподобной памятью, со временем самостоятельно меняет черты своей личности и веса убеждений, создаёт точки отката перед саморедактированием и способна сама инициировать диалог.

### 🧠 Архитектура и ключевые возможности

* **Мультимодальное зрение и маршрутизация моделей (Vision & Model Routing):**
  * Автоматически определяет входящие фотографии в Telegram (`message.photo`), загружает файл в максимальном разрешении и пропускает его через специализированную **Vision-модель (Groq Vision)**, передавая визуальное описание вместе с подписью пользователя основному агенту.
  * Обеспечивает высокую скорость ответа (~4 секунды на весь цикл) и экономию токенов за счёт разделения ролей: одна модель отвечает за распознавание изображений, а другая — за характер и глубокий контекст, сохраняя увиденное в долговременную память.
* **Многоуровневая когнитивная память (MongoDB):**
  * **Кратковременная память (`short_term_memory`):** скользящее контекстное окно из последних 15 сообщений с точными временными метками (ISO timestamps) и изоляцией пользователей по `chatId`.
  * **Долговременная эпизодическая память (`long_term_memory`):** автоматически извлекает ключевые факты и эпизоды из диалогов, присваивая им семантические теги и оценку важности (`0.0–1.0`).
  * **Динамическое состояние личности (`personality_state`):** хранит развивающиеся убеждения, желания и поведенческие теги с весами (например, `curiosity` — любопытство, `restlessness` — неусидчивость, `caution` — осторожность).
* **Автономная саморефлексия и версионирование состояний (`changelog`):**
  * Каждые 15 сообщений пользователя в каждом чате отдельный **Агент-рефлектор (Reflector Agent)** анализирует последние диалоги, выделяет долговременные воспоминания и плавно обновляет веса убеждений Лиры.
  * Перед каждым изменением состояния система сохраняет снимок с временной меткой в коллекцию `changelog` для полного аудита и возможности отката к предыдущей версии личности.
* **Цикл проактивной инициативы (событийные триггеры):**
  * Фоновый воркфлоу по расписанию проверяет окна неактивности пользователя (от 3 до 48 часов), предотвращает повторный спам (флаг `proactive: true`), сверяется с текущими весами личности и решает, стоит ли первым написать сообщение по контексту.
  * Включает **ручной отладочный триггер (Manual Override / Debug Endpoint)** для мгновенного тестирования проактивных сообщений без ожидания таймера.
* **Надёжность и защита в продакшене:**
  * Многопользовательская изоляция данных (Multi-tenant) через агрегирующие пайплайны по `chatId`.
  * Автоматическая разбивка длинных ответов (`Split Long Reply`) с учётом лимита Telegram в 4096 символов.
  * Отказоустойчивое сохранение ответов в память независимо от статуса доставки сообщения в мессенджер.

### 🛠 Технологический стек
* **Оркестрация:** n8n (двухпоточный мультимодальный воркфлоу из 38 узлов)
* **База данных:** MongoDB Atlas (агрегирующие пайплайны, управление состоянием в нескольких коллекциях)
* **Языковые модели и зрение (LLM & Vision):** Groq (`openai/gpt-oss-120b`, `llama-4-scout` Vision), Google Gemini API
* **Интерфейс:** Telegram Bot API

### 🚀 Быстрый запуск
1. Импортируйте файл `Lyra 2.0.json` в свой инстанс **n8n**.
2. Подключите свои учётные данные (Credentials) для **Telegram Bot API**, **MongoDB Atlas** и **Groq / Gemini**.
3. Создайте в MongoDB базу данных с именем `lyra_memory` (коллекции `short_term_memory`, `long_term_memory`, `personality_state` и `changelog` наполнятся автоматически).
4. Активируйте (Publish) воркфлоу.

## 📸 Визуальные доказательства и архитектура
![n8n Cognitive Workflow](architecture-workflow-lyra.png)
![MongoDB Memory & Reflection State](mongodb-memory-state.png)
