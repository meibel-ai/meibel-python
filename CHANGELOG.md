# Changelog

## 2.2.0

Generated from Meibel API 0.6.38. Adds only: existing code keeps working.

- `client.me.get()` returns the organization and project the API key works in, with their names (`MeResponse`). Every request made with a key works in its project.
- `client.confidence_scoring.list_modules()` lists the confidence scoring modules available (`ConfidenceScoringModule`: `name`, `description`, `unified_batch_route`).
- Batch definitions and executions carry `confidence_configs`: the modules a unified batch definition scores with. Set it on create and update.
- `datasources.create(..., sync_schedule=...)` sets how often a datasource syncs (`manual`, `hourly`, `daily`, `weekly`, `monthly` or a cron expression); `DatasourceResponse` returns `sync_schedule` and `sync_schedule_label`.

## 2.1.1

Removes internal references (ticket numbers, internal service names) from docstrings. Also: `AgentExecutionDetailsResponse` gains an optional `source` field (where the session started: `new_session`, `builder_test`, `try`, `share` or `api`). The API already returns it.

## 2.1.0

Generated from Meibel API 0.6.25 (with integrations). Compared with 2.0.7. Existing code keeps compiling: everything that changed shape keeps its published signature, and everything deprecated keeps working. The one exception is the `database` and `web_crawl` datasource connectors, which never worked and are removed (see Datasource connectors).

### Agents by permanent id

Every agent has a permanent id, returned as `agent_id` on agent responses. The agent methods now accept it wherever they take an agent id. A version id (the `id` on agent responses) still works there and behaves exactly as before; that use is deprecated, and the API marks those responses with `Deprecation` and `Link` headers. Migration guide: https://docs.meibel.ai/api-ref-guides/migrate-agents-permanent-id

With a permanent id:

- `agents.get` returns the agent's current version, with the permanent `agent_id`.
- `agents.update` saves a new version from the agent's current version.
- `agents.delete` deletes the whole agent: every version, deployment and share. It is refused (409 `agent_has_enabled_deployments`) while any of its deployments is enabled. **With a version id it still deletes only that version.**
- `agents.list_versions` lists the agent's versions.
- `agents.sessions.create` requires a `deployment` (by name) or a `version` (an id, a number or `"latest"`) in the body. Naming neither is refused (422 `deployment_or_version_required`), and so is naming both. Use a named deployment for applications and `version="latest"` for testing. Session settings you leave out come from the deployment's own `session_defaults`, else 20 iterations per message and a 259200-second wait.
- `agents.sessions.list` gains optional `where`, `deployment` and `since`: the agent's sessions across all its versions, filtered by kind (`all`, `latest`, `tests`), deployment and start time.

Two new sub-resources take the permanent id only: `agents.versions` (`history`, `get` (by id or number), `restore`) and `agents.deployments` (`list`, `create`, `get`, `update`, `delete`, `history`). A deployment is a named pin on one version, with its own session defaults and policies; it can be repointed, enabled and disabled.

### Datasource connectors

Datasource connectors are documented for the first time. A datasource's `connector` (`ConnectorConfig`) takes one of two types:

- `integration`: the datasource reads from one of your integrations. Set `integration.integration_id`, optionally `integration.config_id` (a saved config; the integration's default config is used otherwise) and `integration.config` (a partial override). The integration decides the source, such as a database, a SaaS app or a web crawl. `integrations.list()` and `integrations.get(integration_id)` return your integrations, with `can_back_datasource`, `sync_status` and their configs.
- `cloud_storage`: the direct bucket connection, unchanged.

Datasource responses report the connector as `ConnectorSummary`, which gains `integration` and the types `integration` and `file_upload`.

**Removed:** the `database` and `web_crawl` connector types, the `DatabaseConnector` model, and `ConnectorConfig.database` / `ConnectorConfig.web_crawl`. They never worked: requests that used them were not processed, so no working integration is affected. Use an `integration` connector for databases and web crawls.

### New endpoints

| Endpoint | Method |
|---|---|
| `GET /v2/datasources/{id}/uploads` | `datasources.file_uploads.list_uploads` |
| `GET /v2/datasources/{id}/uploads/{upload_id}` | `datasources.file_uploads.get_upload` |
| `GET /v2/datasources/{id}/ingest-runs` | `datasources.ingest.list_runs` |
| `GET /v2/datasources/{id}/ingest-runs/{run_id}/files` | `datasources.ingest.list_run_files` |
| `GET /v2/agents/{agent_id}/versions/history` | `agents.versions.history` |
| `GET /v2/agents/{agent_id}/versions/{version}` | `agents.versions.get` |
| `POST /v2/agents/{agent_id}/versions/{version}/restore` | `agents.versions.restore` |
| `GET, POST /v2/agents/{agent_id}/deployments` | `agents.deployments.list, create` |
| `GET, PATCH, DELETE /v2/agents/{agent_id}/deployments/{name}` | `agents.deployments.get, update, delete` |
| `GET /v2/agents/{agent_id}/deployments/{name}/history` | `agents.deployments.history` |
| `GET /v2/integrations` | `integrations.list` |
| `GET /v2/integrations/{integration_id}` | `integrations.get` |
| `GET /v2/sessions/{session_id}/outputs` | `sessions.get_outputs` |
| `POST /v2/sessions/{id}/run, /run/stream` | `agents.sessions.send_run, send_run_stream` |
| `DELETE /v2/datasources/{id}/data-elements/{data_element_id}` | `datasources.data_elements.delete` |
| `GET /v2/batch-executions/id/{execution_id}/items` | `batches.executions.list_items` |

`include=outputs` on `run` and `run/stream` adds the turn's answer with its citations and confidence-score state to the response: `agents.sessions.send_run(session_id, files=..., include=["outputs"])`.

### New fields

- Session creation: `deployment` and `version`; one of them is required with a permanent id.
- Agents: permanent `agent_id`. Sessions: permanent `agent_id`, `deployment_id`, `owner`. Session execution details: `permanent_agent_id` (`agent_id` there stays the version id), `deployment_id`, `owner`.
- Data elements: `stage`, `stage_status`, `stage_reason`, `is_stale`, `path`, `size`. Data element list and search accept `stage` and `stage_status` filters, so every file that failed a stage is one call.
- Ingest status: `outcome` (`succeeded`, `completed_with_errors`, `failed`), `failure` (stage, code, message), `summary` (processed, succeeded, failed) and `queued`. `errors` now reports the number of failed files; it was always 0 before.
- The synchronous upload response adds `upload_id` and `failed_files`.
- Datasource list: optional `page_size` / `page_cursor`, and `next_cursor`. Without them the list returns every datasource, as before.
- Citations: sources carry `datasource_id`, `original_filename`, `page_number`, `chunk_id`, `regions`, `tables`, `section_headings`, `tool_name`.
- Execution policies: `mcp_servers` with per-tool `require_approval`.
- Batches (since 2.0.7): per-item states, timestamps and issues; `issue_counts`, `item_buckets`, `items_paged`; definition timeouts and failure policies.

### Deprecated

Everything deprecated keeps working. Responses carry a `Deprecation` header and a `Link` to the migration guide. No removal date is set.

- Passing a version id where an agent id is expected. Use the agent's permanent id (`agent_id`).

| Method | Endpoint | Replacement |
|---|---|---|
| `agents.publish` | `POST /v2/agents/{agent_id}/publish` | Create (`POST /v2/agents/{agent_id}/deployments`) or repoint (`PATCH /v2/agents/{agent_id}/deployments/{name}`) a named deployment, and start sessions on it |
| `agents.sessions.create_by_name` | `POST /v2/agents/name/{name}/sessions` | `POST /v2/agents/{agent_id}/sessions` with the permanent id and a `deployment` or `version` |
| `agents.sessions.send_chat_message` | `POST /v2/sessions/{id}/chat` | `POST /v2/sessions/{id}/run` |
| `agents.sessions.send_chat_message_stream` | `POST /v2/sessions/{id}/chat/stream` | `POST /v2/sessions/{id}/run/stream` |

Removed fields are kept so existing code compiles: `recurrence_cron` on batch definitions (scheduled definitions were removed) and `tools` on execution policies (moved to `mcp_servers.<server>.tools`). They are never sent.

### Behaviour changes

- Calling a deprecated method emits a `DeprecationWarning`. Setting a removed field warns and the field is not sent.
- Attachments on `send_run`, `send_run_stream` and `send_chat_message_stream` upload. Pass the file as `files` (and its name as `files_name`). Before, the file was sent under a field the API ignored and the message arrived without it. The keyword-only `file` / `file_name` arguments still work, map to `files` and warn.
- `executions.update_by_id()` is kept as a deprecated stub. The API removed `PUT /batch-executions/id/{id}`; the method warns and raises `ApiError` without making a request.
