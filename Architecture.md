# Architecture

How glua-webhook works internally.

## Components

### 1. Webhook Server (pkg/webhook/)

HTTP server handling admission requests from Kubernetes API server.

- Receives AdmissionReview requests
- Validates namespace labels
- Loads scripts from ConfigMaps
- Executes Lua scripts
- Returns AdmissionResponse with JSONPatch

### 2. Script Loader (pkg/scriptloader/)

Loads Lua scripts from ConfigMaps.

- Fetches ConfigMaps from Kubernetes API
- Caches loaded scripts
- Handles errors

### 3. Lua Runner (pkg/luarunner/)

Executes Lua scripts in isolated VMs.

- Creates gopher-lua VM per script
- Loads glua modules
- Converts K8s resources to Lua tables
- Executes scripts
- Generates JSONPatch from modifications

## Execution Flow

1. K8s API server sends AdmissionReview to webhook
2. Webhook checks namespace labels (enabled, validation-enabled)
3. Webhook reads scripts from resource annotation or namespace default
4. Script loader fetches ConfigMaps
5. Lua runner creates VM and loads modules
6. Lua runner converts resource to Lua table (`object`)
7. Lua runner executes script
8. Lua runner generates JSONPatch from modifications
9. Webhook returns AdmissionResponse

## Data Flow

```
Kubernetes Resource (JSON)
  ↓
AdmissionReview Request
  ↓
Webhook Handler
  ↓
Script Loader (fetch ConfigMaps)
  ↓
Lua Runner
  ├─ Convert JSON → Lua table
  ├─ Execute script
  └─ Generate JSONPatch from modified table
  ↓
AdmissionResponse (with JSONPatch)
  ↓
Kubernetes applies JSONPatch to resource
```

## See Also

- [Development Setup](Development-Setup)
- [Contributing](Contributing)
