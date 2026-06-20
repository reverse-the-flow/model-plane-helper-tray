# Model Plane Helper Tray

Localhost companion service for Model Plane handoff on an end-user machine.

The helper is one small FastAPI app with optional modules. By default it exposes
only status and module discovery; capsule handoff and harness surfaces are
enabled explicitly.

## Install

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Run

Status-only:

```powershell
.\scripts\run_model_plane_helper.ps1
```

Enable modules:

```powershell
.\scripts\run_model_plane_helper.ps1 -Modules capsule_handoff
.\scripts\run_model_plane_helper.ps1 -Modules opencode_harness,openwebui_harness
.\scripts\run_model_plane_helper.ps1 -Modules hermes_harness,openclaw_harness
.\scripts\run_model_plane_helper.ps1 -Modules opencode_harness,openwebui_harness,hermes_harness,openclaw_harness,t3code_harness
```

Status:

```text
http://127.0.0.1:19112/helper/status
http://127.0.0.1:19112/helper/modules
```

## Modules

| Module | Purpose |
| --- | --- |
| `status` | Local helper status and module discovery. |
| `capsule_handoff` | Receive, verify, stage, and hand off capsule bundles. |
| `opencode_harness` | Stable OpenAI-compatible endpoint for OpenCode: `model-plane/active`. |
| `openwebui_harness` | Stable OpenAI-compatible endpoint and env snippets for Open WebUI. |
| `hermes_harness` | Hermes config snippet import, selection, and drop-in file export. |
| `openclaw_harness` | OpenClaw route snippet import, selection, and drop-in file export. |
| `t3code_harness` | T3 Code settings patch for its OpenCode provider. |

The helper binds to `127.0.0.1` by default. It does not transfer model weights,
transport live KV tensors, install harnesses, or send prompt traffic during
bundle import/config generation.

## Harness Flow

Model Plane exports a Harness Integration Bundle for a healthy runtime. Import
that bundle into the helper, select it, and point the local tool at the stable
helper endpoint or generated config.

OpenCode:

```text
POST /helper/opencode/targets/import
POST /helper/opencode/targets/{target_id}/select
GET  /helper/opencode/config

baseURL: http://127.0.0.1:19112/harness/opencode/v1
model: active
```

Open WebUI:

```text
POST /helper/openwebui/targets/import
POST /helper/openwebui/targets/{target_id}/select
GET  /helper/openwebui/config?context=docker

OPENAI_API_BASE_URLS=http://host.docker.internal:19112/harness/openwebui/v1
OPENAI_API_KEYS=local
DEFAULT_MODELS=active
```

Hermes/OpenClaw:

```text
POST /helper/hermes/targets/import
GET  /helper/hermes/config?format=yaml
POST /helper/hermes/config/apply

POST /helper/openclaw/targets/import
GET  /helper/openclaw/config?format=yaml
POST /helper/openclaw/config/apply
```

The Hermes/OpenClaw apply endpoints write only the selected snippet to an
explicit path with backup. They do not silently edit unknown global config
layouts.

T3 Code:

```text
GET  /helper/t3code/config
POST /helper/t3code/config/apply
```

T3 Code is wired through its OpenCode provider:

```text
T3 Code -> OpenCode server/CLI -> OpenCode provider model-plane/active -> helper -> selected local /v1 target
```

## Startup Task

Install a current-user startup task:

```powershell
.\scripts\install_model_plane_helper_startup.ps1 -Modules opencode_harness,openwebui_harness
```

Remove it:

```powershell
.\scripts\uninstall_model_plane_helper_startup.ps1
```

Legacy Capsule Handoff Tray wrappers are included:

```powershell
.\scripts\install_capsule_tray_startup.ps1
.\scripts\uninstall_capsule_tray_startup.ps1
```

## Test

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests
```
