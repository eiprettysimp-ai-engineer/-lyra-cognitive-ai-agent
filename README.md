# Lyra 2.0 — Cognitive AI Agent with Multi-Layered Memory & Self-Reflection

**Lyra 2.0** is an autonomous, stateful AI agent built on **n8n**, **MongoDB**, and **LLMs (Groq / Gemini)**. Unlike standard stateless chatbots, Lyra maintains human-like multi-layered memory, dynamically evolves her own personality traits and belief weights over time, creates rollback snapshots before self-editing, and proactively initiates conversations.

## 🧠 Core Architecture & Features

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
* **Orchestration:** n8n (35-node dual-pipeline workflow)
* **Database:** MongoDB Atlas (Aggregation pipelines, multi-collection state management)
* **LLMs:** Groq (`openai/gpt-oss-120b` / `llama-3.3-70b`), Google Gemini API
* **Interface:** Telegram Bot API

## 🚀 Quick Setup
1. Import `Lyra 2.0.json` into your **n8n** instance.
2. Connect your **Telegram Bot API**, **MongoDB Atlas**, and **Groq / Gemini** credentials.
3. Create a MongoDB database named `lyra_memory` (collections `short_term_memory`, `long_term_memory`, `personality_state`, and `changelog` are populated automatically).
4. Activate (Publish) the workflow.

---

### 🇷🇺 Описание проекта (Русский)
**Lyra 2.0** — автономный ИИ-агент с многоуровневой когнитивной памятью, саморефлексией и проактивной инициативой на стеке **n8n + MongoDB + LLM**.
* **Трёхуровневая память:** кратковременный буфер (15 сообщений), долговременная эпизодическая память с тегами и весами важности, а также динамический профиль личности.
* **Цикл саморедактирования и откаты:** каждые 15 сообщений отдельный агент-рефлектор обновляет убеждения и веса тегов бота, предварительно сохраняя точку отката (`changelog`) с временной меткой.
* **Проактивность:** фоновый триггер отслеживает время тишины в диалоге и позволяет агенту первым инициировать общение на основе контекста и воспоминаний.
