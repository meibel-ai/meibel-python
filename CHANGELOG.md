# Changelog

## 2.1.0

Generated from Meibel API 0.6.23. Compared with 2.0.7. Existing code keeps compiling: everything that changed shape keeps its published signature, and everything deprecated keeps working.

### New endpoints

| Endpoint | Method |
|---|---|
| `GET /v2/datasources/{id}/uploads` | `datasources.file_uploads.list_uploads` |
| `GET /v2/datasources/{id}/uploads/{upload_id}` | `datasources.file_uploads.get_upload` |
| `GET /v2/datasources/{id}/ingest-runs` | `datasources.ingest.list_runs` |
| `GET /v2/datasources/{id}/ingest-runs/{run_id}/files` | `datasources.ingest.list_run_files` |
| `GET /v2/agents/id/{agent_id}` | `agents.get_by_id` |
| `PUT /v2/agents/id/{agent_id}` | `agents.save_by_id` |
| `DELETE /v2/agents/id/{agent_id}` | `agents.delete_by_id` |
| `POST /v2/agents/id/{agent_id}/sessions` | `agents.sessions.create_by_id` |
| `GET /v2/agents/id/{agent_id}/sessions` | `agents.sessions.list_agent_by_id` |
| `GET /v2/agents/id/{agent_id}/versions, /versions/history, /versions/{version}; POST .../restore` | `agents.versions.list_agent_by_id, get_agent_history, get_agent, restore_agent` |
| `GET/POST /v2/agents/id/{agent_id}/deployments; GET/PATCH/DELETE .../deployments/{name}, .../history; PUT .../system-deployment` | `agents.deployments.list_agent, create_agent, get_agent, update_agent, delete_agent, get_agent_history, set_agent_system` |
| `GET /v2/sessions/{session_id}/outputs` | `sessions.get_outputs` |
| `POST /v2/sessions/{id}/run, /run/stream` | `agents.sessions.send_run, send_run_stream` |
| `DELETE /v2/datasources/{id}/data-elements/{data_element_id}` | `datasources.data_elements.delete` |
| `GET /v2/batch-executions/id/{execution_id}/items` | `batches.executions.list_items` |

`include=outputs` on `run` and `run/stream` adds the turn's answer with its citations and confidence-score state to the response: `agents.sessions.send_run(session_id, files=..., include=["outputs"])`.

### New fields

- Data elements: `stage`, `stage_status`, `stage_reason`, `is_stale`, `path`, `size`. Data element list and search accept `stage` and `stage_status` filters, so every file that failed a stage is one call.
- Ingest status: `outcome` (`succeeded`, `completed_with_errors`, `failed`), `failure` (stage, code, message), `summary` (processed, succeeded, failed) and `queued`. `errors` now reports the number of failed files; it was always 0 before.
- The synchronous upload response adds `upload_id` and `failed_files`. Ingest runs are listed with the new ingest-runs endpoints.
- Datasource list: optional `page_size` / `page_cursor`, and `next_cursor`. Without them the list returns every datasource, as before.
- Agents: permanent `agent_id` and `system_deployment_id`. Sessions: permanent `agent_id`, `deployment_id`, `owner`. Session execution details: `permanent_agent_id` (`agent_id` there stays the version id), `deployment_id`, `owner`.
- Citations: sources carry `datasource_id`, `original_filename`, `page_number`, `chunk_id`, `regions`, `tables`, `section_headings`, `tool_name`.
- Execution policies: `mcp_servers` with per-tool `require_approval`.
- Batches (since 2.0.7): per-item states, timestamps and issues; `issue_counts`, `item_buckets`, `items_paged`; definition timeouts and failure policies.

### Deprecated

Every deprecated endpoint keeps working. The gateway answers with a `Deprecation` header and a `Link` to the migration guide, https://docs.meibel.ai/api-reference/guides/migrate-agents-permanent-id. No sunset date is set.

| Method | Endpoint | Replacement |
|---|---|---|
| `agents.sessions.create` | `POST /v2/agents/{agent_id}/sessions` | `POST /v2/agents/id/{agent_id}/sessions` with `version` |
| `agents.sessions.create_by_name` | `POST /v2/agents/name/{name}/sessions` | `POST /v2/agents/id/{agent_id}/sessions` |
| `agents.sessions.list` | `GET /v2/agents/{agent_id}/sessions` | `GET /v2/agents/id/{agent_id}/sessions` |
| `agents.update, agents.delete` | `PUT, DELETE /v2/agents/{agent_id}` | `PUT, DELETE /v2/agents/id/{agent_id}` |
| `agents.publish` | `POST /v2/agents/{agent_id}/publish` | `PUT /v2/agents/id/{agent_id}/system-deployment` |
| `agents.list_versions` | `GET /v2/agents/{agent_id}/versions` | `GET /v2/agents/id/{agent_id}/versions` |
| `agents.sessions.send_chat_message, send_chat_message_stream` | `POST /v2/sessions/{id}/chat, /chat/stream` | `/run, /run/stream` |

Removed fields are kept so existing code compiles: `recurrence_cron` on batch definitions (scheduled definitions were removed) and `tools` on execution policies (moved to `mcp_servers.<server>.tools`). They are never sent.

### Behaviour changes

- Calling a deprecated method emits a `DeprecationWarning`. Setting a removed field warns and the field is not sent.
- Attachments on `send_run`, `send_run_stream` and `send_chat_message_stream` upload. Pass the file as `files` (and its name as `files_name`). Before, the file was sent under a field the API ignored and the message arrived without it. The keyword-only `file` / `file_name` arguments still work, map to `files` and warn.
- `executions.update_by_id()` is kept as a deprecated stub. The API removed `PUT /batch-executions/id/{id}`; the method warns and raises `ApiError` without making a request.
