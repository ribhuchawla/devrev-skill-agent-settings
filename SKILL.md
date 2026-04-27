---
name: agent-settings
version: 1.0.1
description: >
  Use this skill when the user wants to update, configure, or change settings on
  a DevRev AI agent — including enabling or disabling streaming, turning citations
  on or off, renaming the agent, updating the system prompt or guidance, publishing
  a draft, or any other agent configuration change. Trigger on phrases like "enable
  streaming", "turn on citations", "enable inline citations", "update my agent",
  "rename the agent", "publish the draft", "change the system prompt", "update agent
  settings", or when the user shares an Agent Studio URL and asks to modify anything.
---

# Agent settings manager

## When to Use

Use this skill when the user:
- Wants to **enable or disable streaming** on an agent
- Wants to **turn citations on or off**
- Wants to **rename** an agent
- Wants to **update the system prompt** (goal) or **guidance/instructions**
- Wants to **publish a draft** version of an agent
- Wants to **view current agent settings** (fetches and shows current state)
- Shares an **Agent Studio URL** and asks to change anything
- Says anything like: "update my agent", "configure my agent", "change agent settings", "make my agent stream", "enable citations on my CX agent", "deploy/publish my agent"

Do NOT use this skill for creating a brand new agent from scratch — use `agent-builder` for that.

---

## Path Resolution

This skill has no scripts. All operations are direct API calls via `curl` using `$DEVREV_TOKEN` from the environment. No `SKILL_DIR` needed.

---

## Run Instructions

No installation or script execution required. To use this skill:
1. Ensure `$DEVREV_TOKEN` is set in the environment (it is, by default).
2. Have the agent ID or Agent Studio URL ready (or the skill will ask for it).
3. Tell the AI what you want to change — it will call the appropriate API and share a draft link or confirmation.

---

## Description

Manages DevRev AI agent configuration via the internal API. Handles all mutable agent settings — streaming mode, citations, name, system prompt (goal), guidance, access level, and deployment state (draft → published). Works by calling DevRev internal REST endpoints using `$DEVREV_TOKEN` from the environment. No scripts required — all operations are direct API calls via `curl`.

---

## Examples

### Example 1: Enable streaming on an agent
User says: "Enable streaming on my CX agent" and shares a URL.
1. Extract agent DON from the URL.
2. Call `ai-agents.update` with `"response_options": {"streaming": "final_response"}`.
3. Confirm: "Streaming enabled on your agent. You can verify at [Agent Studio link]."

### Example 2: Turn on citations and update the system prompt
User says: "Turn on citations and update the system prompt for this agent: [Agent Studio URL]"
1. Extract agent DON and version DON from the URL.
2. Ask the user which citations mode: `inline` (shown in response) or `sources` (listed at end). Default to `inline` if unsure.
3. Call `ai-agents.update` with `"response_options": {"citations": "inline"}` — citations is agent-level, not version-level.
4. Call `ai-agents.versions.list` to confirm which version is draft, then call `ai-agents.versions.update` with `"goal": "<new prompt>"`.
5. Share draft link: "Done — here's your draft to review before publishing: [link]"
6. Ask: "Ready to publish, or would you like to review first?"

### Example 3: Publish a draft
User says: "Publish the draft version of my agent"
1. Call `ai-agents.versions.list` to find the draft version DON.
2. Confirm what's in the draft with the user.
3. On confirmation, call `ai-agents.versions.update-state` with `"state": "published"`.
4. Confirm: "Published ✅ — your agent is now live."

### Example 4: Rename an agent
User says: "Rename my agent from 'CX Bot' to 'Support Agent'"
1. Resolve the agent DON (ask for URL if not provided).
2. Call `ai-agents.update` with `"name": "Support Agent"`.
3. Confirm: "Done — agent renamed to 'Support Agent'."

---

## Authentication

- Always use `$DEVREV_TOKEN` from the environment. Never ask the user to share a PAT in chat.
- If the agent's org DON does not match the org in the user's PAT (e.g. agent is in `devo/35VBEvawHH` but token is for `devo/0`):
  - Check whether the **PAT Manager skill** is installed → retrieve the correct PAT from it.
  - If PAT Manager is not available, tell the user: "I need a PAT for that org. Please either install the PAT Manager skill, or place the PAT in a local file and tell me the path. **Do not share the PAT in chat** — it is not safe."

---

## Resolving the agent ID

Users may provide:

1. **A DON ID directly** — e.g. `don:core:dvrv-us-1:devo/0:ai_agent/625`. Use as-is.
2. **An Agent Studio URL** — extract agent DON and (optionally) version DON from the URL:
   - Pattern: `.../agent-studio/<agent_don>/build/<version_don>`
   - URL-decode: `%3A` → `:`, `%2F` → `/`
   - Example URL:
     `https://app.devrev.ai/devrev/settings/agent-studio/don%3Acore%3Advrv-us-1%3Adevo%2F0%3Aai_agent%2F625/build/don%3Acore%3Advrv-us-1%3Adevo%2F0%3Aai_agent%2F625%3Aai_agent_version%2F625.1`
   - Agent DON: `don:core:dvrv-us-1:devo/0:ai_agent/625`
   - Version DON: `don:core:dvrv-us-1:devo/0:ai_agent/625:ai_agent_version/625.1`
3. **Neither provided** — ask: "Could you share the Agent Studio URL or the agent ID? The URL looks like `https://app.devrev.ai/<org>/settings/agent-studio/...`"

---

## API reference

Base URL: `https://app.devrev.ai/api/gateway/internal/`
All calls: `POST`, `Authorization: Bearer $DEVREV_TOKEN`, `Content-Type: application/json`

### 1. List agent versions

```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.versions.list" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent": "<agent_don>"}'
```

Key response fields per version:
- `id` — version DON
- `state` — `draft` | `published`
- `goal` — system prompt / role
- `guidance` — extended instructions
- `skills[]` — attached tools
- `agent.default_version_id` — currently active version

### 2. Update agent-level settings (no draft required)

Use for: name, streaming, citations, access level.

```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.update" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<agent_don>",
    "name": "<new name>",
    "response_options": {
      "streaming": "final_response"
    },
    "access_level": "internal"
  }'
```

`streaming` values: `"final_response"` (recommended) | `"disabled"`

`citations` values: `"disabled"` | `"inline"` | `"sources"`

To update citations:
```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.update" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<agent_don>",
    "response_options": {
      "citations": "inline"
    }
  }'
```

### 3. Update a version (draft state only)

Use for: goal (system prompt), guidance. Version must be in `draft` state.

```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.versions.update" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<version_don>",
    "goal": "<updated system prompt>",
    "guidance": "<updated guidance>"
  }'
```

Error `"cant update ai agent version that is not in draft state"` → target the draft version, not published.

### 4. Publish a version

```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.versions.update-state" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<version_don>",
    "state": "published"
  }'
```

### 5. Create a new draft version (if no draft exists)

```bash
curl -s -X POST "https://app.devrev.ai/api/gateway/internal/ai-agents.versions.create" \
  -H "Authorization: Bearer $DEVREV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent": "<agent_don>"}'
```

---

## Workflow

1. **Resolve agent ID** (see above).
2. **Fetch current state** — call `ai-agents.versions.list` to identify draft and published versions.
3. **Apply changes**:
   - Agent-level (name, streaming, citations) → `ai-agents.update`
   - Content changes (goal, guidance) → `ai-agents.versions.update` on draft version
4. **Share draft link** for the user to review in Agent Studio.
5. **Ask before publishing** — never auto-publish.
6. **Publish on explicit confirmation** → `ai-agents.versions.update-state`

## Draft link format

```
https://app.devrev.ai/<org_slug>/settings/agent-studio/<url-encoded-agent-don>/build/<url-encoded-version-don>
```

URL-encode DONs: `:` → `%3A`, `/` → `%2F`

Example:
```
https://app.devrev.ai/devrev/settings/agent-studio/don%3Acore%3Advrv-us-1%3Adevo%2F0%3Aai_agent%2F625/build/don%3Acore%3Advrv-us-1%3Adevo%2F0%3Aai_agent%2F625%3Aai_agent_version%2F625.1
```

Determine `org_slug` from the devo segment of the agent DON, or from context. If unknown, ask the user.

---

## Common requests → payloads

| User wants | Endpoint | Key payload fields |
|---|---|---|
| Enable streaming | `ai-agents.update` | `"response_options": {"streaming": "final_response"}` |
| Disable streaming | `ai-agents.update` | `"response_options": {"streaming": "disabled"}` |
| Enable inline citations | `ai-agents.update` | `"response_options": {"citations": "inline"}` |
| Enable source citations | `ai-agents.update` | `"response_options": {"citations": "sources"}` |
| Disable citations | `ai-agents.update` | `"response_options": {"citations": "disabled"}` |
| Rename agent | `ai-agents.update` | `"name": "<new name>"` |
| Update system prompt | `ai-agents.versions.update` | `"goal": "<new prompt>"` |
| Update guidance | `ai-agents.versions.update` | `"guidance": "<new guidance>"` |
| Publish draft | `ai-agents.versions.update-state` | `"state": "published"` |

---

## Rules

- **Never auto-publish.** Always share the draft link and wait for explicit user confirmation.
- **Version edits require draft state.** If the only version is published, create a new draft first.
- **Batch changes** — agent-level and version-level updates use different endpoints but can be called in the same turn.
- **Always confirm before overwriting** a full system prompt — summarise what will change first.
- **Org mismatch** — follow the PAT resolution flow above; never hardcode or log credentials.

---

## Version history

- **1.0.1** — Fix citations: enum (`disabled` | `inline` | `sources`), agent-level via `response_options`, not a boolean on version endpoint.
- **1.0.0** — Initial release. Covers streaming, citations, name, goal, guidance, publish/draft flow.
