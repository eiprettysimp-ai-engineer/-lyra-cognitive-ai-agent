# Lyra 2.0 — Canonical System Contracts & Extension Guide

Use this document as the single source of truth for exact workflow IDs, node names, MongoDB schemas, API contracts, and synchronization rules when adding new tools or modifying the Admin UI.

## 1. Core Infrastructure
- **n8n Cloud Workflows**:
  - `Lyra 2.0` (Cognitive Core): `lKRUg2YmAym6ri05`
  - `Lyra Admin API` (Control Plane): `fQfkwiZvyfB3wCCA`
- **MongoDB Atlas Database**: `lyra_memory`
- **Models**:
  - Dialogue / Reflector / Initiative: Groq `openai/gpt-oss-120b`
  - Vision: Groq `qwen/qwen3.8-27b` (`Groq Vision Model` node)
  - Embeddings: Google Gemini `gemini-embedding-001` (`768` dimensions)
- **Admin Frontend**: `admin/index.html` (GitHub Pages: `https://eiprettysimp-ai-engineer.github.io/-lyra-cognitive-ai-agent/admin/`)

## 2. MongoDB Collections (`lyra_memory`)

### `bot_settings` (`_id: "global"`)
- `adminSecret` (`string`, write-only): Verified via `x-admin-secret` header. Projected out in `Lyra 2.0` (`{"adminSecret": 0}`) and stripped from all `Lyra Admin API` responses.
- `systemPrompt` (`string`): Base system prompt for `Lyra Core Agent`.
- `reflectionInterval` (`number`, default `15`): Used in `Build Cognitive Prompt` and `Every 15th Message?`.
- `vectorThreshold` (`number`, `0.0–1.0`, default `0.76`): Cosine similarity cutoff in `Build Cognitive Prompt` (`Number(m.score) >= vectorThreshold`).
- `internetEnabled` (`boolean`, default `false`) + alias `internetAccess` (`boolean`): `Lyra 2.0` checks `s.internetEnabled === true`. `Lyra Admin API` and `admin/index.html` sync both keys.
- `maxToolIterations` (`number`, `1–5`, default `3`) + alias `maxIterations` (`number`): `Lyra 2.0` reads `s.maxToolIterations`. `Lyra Admin API` and `admin/index.html` sync both keys.
- `tavilyApiKey` (`string`, write-only): Read by `Prepare Tool Config` and `web_search`. Never returned in API responses (replaced by `hasTavilyKey: boolean`); cleared via `clearTavilyApiKey: true`.
- `updatedAt` (`string`, ISO-8601 timestamp).

### Other Collections
- `short_term_memory`: `chatId`, `role`, `text`, `timestamp`, `proactive` (stores only final `Split Long Reply` text—never raw tool outputs).
- `long_term_memory` (`memory_vector_index`: `768` dims, `cosine`, filter on `chatId`, `path: "embedding"`): `chatId`, `fact`, `tags`, `importance`, `timestamp`, `embedding`.
- `personality_state`: `chatId`, `beliefs`, `tags`, `dreams`, `timestamp`, `restoredFrom`.
- `user_models`: `chatId`, `preferredName`, `traits`, `interests`, `communicationStyle`, `relationship`, `bio` (`age`, `location`, `occupation`, `keyFacts`), `updatedAt`.
- `users`: `chatId`, `username`, `firstName`, `lastName`, `languageCode`, `lastSeen`.
- `changelog`: `chatId`, `snapshot`, `after`, `diffSummary`, `triggerMessageCount`, `timestamp`.

## 3. `Lyra 2.0` Agent & Tool Contracts
- **Settings Pipeline**: `Load Bot Settings` -> `Prepare Tool Config` -> `Lyra Core Agent` (`@n8n/n8n-nodes-langchain.agent`).
- **Connected `ai_tool` Nodes**:
  - `web_search` (`@n8n/n8n-nodes-langchain.toolCode` v1.3): `POST https://api.tavily.com/search` (`search_depth: 'basic'`, `max_results: 5`, `include_answer: true`), truncated to `4500` chars; requires `internetEnabled === true` and `tavilyApiKey`.
  - `read_web_page` (`@n8n/n8n-nodes-langchain.toolCode` v1.3): `GET https://r.jina.ai/{url}`, truncated to `4500` chars; requires `internetEnabled === true`.
  - `Calculator` (`@n8n/n8n-nodes-langchain.toolCalculator` v1).
- **Tool Guardrails**:
  - Gate new external/paid tools behind `bot_settings` flags read in `Prepare Tool Config`.
  - Truncate large text outputs (keep around `4500` chars) to stay within Groq TPM limits.
  - Keep `maxToolIterations` bounded (`1–5`).
  - Never persist raw tool payloads into `short_term_memory`.

## 4. `Lyra Admin API` Endpoints (`x-admin-secret` required)
- `GET /webhook/lyra-admin/dashboard` -> `{ ok, users, personality_state, long_term_memory, changelog, bot_settings }`
- `POST /webhook/lyra-admin/settings` -> updates `_id: "global"`, returns `{ ok, settings }`
- `POST /webhook/lyra-admin/rollback` -> `{ changelogId }` (24-hex `_id`)
- `POST /webhook/lyra-admin/memory-delete` -> `{ memoryId }` (24-hex `_id`)

## 5. Mandatory 4-Layer Sync Checklist (When Adding Any New Tool/Setting)
n8n's MongoDB `findOneAndUpdate` node (`Upsert Bot Settings`) silently drops any field not explicitly listed in its `fields` parameter. Always update all 4 layers together:
1. **`Lyra Admin API` (`fQfkwiZvyfB3wCCA`)**: Update `Build Dashboard Payload` (strip secrets, expose `has*Key` booleans), `Prepare Bot Settings`, `Upsert Bot Settings` (`fields` list), and `Respond Settings Success`.
2. **`Lyra 2.0` (`lKRUg2YmAym6ri05`)**: Update `Load Bot Settings`, `Prepare Tool Config`, and attach the new `ai_tool` node to `Lyra Core Agent`.
3. **`admin/index.html`**: Update `renderSettings()` inputs, form submit payload, and `has*Key` / `clear*Key` handling (never render secret values back into DOM inputs).
4. **MongoDB (`lyra_memory.bot_settings`)**: Ensure `_id: "global"` schema matches and re-export updated workflow JSONs to the repo.
