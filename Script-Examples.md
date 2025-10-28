# Script Examples

Real, tested Lua scripts demonstrating glua-webhook capabilities.

## Quick Reference

| Script | Purpose | Type | Lines | Key Features |
|--------|---------|------|-------|--------------|
| [add-label.lua](#add-label) | Add processing metadata | Mutation | 7 | Basic metadata modification |
| [inject-sidecar.lua](#inject-sidecar) | Inject logging sidecar | Mutation | 27 | Container manipulation, idempotent |
| [add-annotations.lua](#add-annotations) | Add JSON metadata | Mutation | 18 | Uses `json` and `time` modules |
| [validate-labels.lua](#validate-labels) | Enforce required labels | Validation | 15 | Error handling, validation logic |
| [propagate-deployment-labels.lua](#propagate-labels) | Modify label values | Mutation | 24 | Pattern matching, logging |

All scripts are tested and production-ready. View source: [examples/scripts/](https://github.com/thomas-maurice/glua-webhook/tree/master/examples/scripts)

## Testing Scripts Locally

Before deploying to Kubernetes, test scripts locally:

```bash
# Download CLI
wget https://github.com/thomas-maurice/glua-webhook/releases/latest/download/glua-webhook-linux-amd64
chmod +x glua-webhook-linux-amd64
mv glua-webhook-linux-amd64 glua-webhook

# Test on stdin
kubectl get pod nginx -o json | ./glua-webhook exec --script add-label.lua

# Test with files
./glua-webhook exec --script inject-sidecar.lua --input pod.json --output result.json

# View diff
diff <(cat pod.json | jq -S .) <(cat result.json | jq -S .)

# Chain multiple scripts
kubectl get pod nginx -o json | \
  ./glua-webhook exec --script add-label.lua | \
  ./glua-webhook exec --script inject-sidecar.lua
```

---

## add-label

**Purpose:** Add processing timestamp and processed flag to any resource.

**Type:** Mutation

**Code:**
```lua
-- add-label.lua: Adds processing labels to any resource

object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}

object.metadata.labels["glua.maurice.fr/processed"] = "true"
object.metadata.labels["glua.maurice.fr/timestamp"] = os.date("%Y-%m-%dT%H:%M:%SZ")
```

**How it works:**
1. Safely initializes `metadata.labels` using Lua's `or` operator
2. Adds `glua.maurice.fr/processed="true"` label
3. Adds timestamp in ISO 8601 format using `os.date()`

**Use cases:**
- Track which resources have been processed
- Add audit timestamps
- Basic mutation demonstration

**Test:**
```bash
$ kubectl get pod nginx -o json | ./glua-webhook exec --script add-label.lua
{
  "metadata": {
    "labels": {
      "glua.maurice.fr/processed": "true",
      "glua.maurice.fr/timestamp": "2025-10-28T22:00:00Z"
    }
  }
}
```

**Deploy:**
```bash
kubectl create configmap add-label-script \
  --from-file=script.lua=examples/scripts/add-label.lua \
  -n default

kubectl run nginx --image=nginx \
  --annotations='glua.maurice.fr/scripts=default/add-label-script'
```

---

## inject-sidecar

**Purpose:** Inject Fluent Bit logging sidecar container into Pods.

**Type:** Mutation (idempotent)

**Code:**
```lua
-- inject-sidecar.lua: Injects a logging sidecar into Pods

if object.kind ~= "Pod" then return end

object.spec = object.spec or {}
object.spec.containers = object.spec.containers or {}
object.spec.volumes = object.spec.volumes or {}

-- Check if sidecar already exists
for i = 1, #object.spec.containers do
  if object.spec.containers[i].name == "log-collector" then
    return
  end
end

-- Add sidecar container
table.insert(object.spec.containers, {
  name = "log-collector",
  image = "fluent/fluent-bit:latest",
  volumeMounts = {{name = "varlog", mountPath = "/var/log", readOnly = true}}
})

-- Add volume
table.insert(object.spec.volumes, {
  name = "varlog",
  hostPath = {path = "/var/log"}
})
```

**How it works:**
1. Returns early if not a Pod resource
2. Checks if `log-collector` container already exists (idempotent)
3. Adds Fluent Bit sidecar with volume mount
4. Adds hostPath volume for log access

**Use cases:**
- Automatic log collection for all Pods
- Adding monitoring/security sidecars
- Container array manipulation

**Test:**
```bash
$ kubectl get pod nginx -o json | ./glua-webhook exec --script inject-sidecar.lua
{
  "spec": {
    "containers": [
      {"name": "nginx", "image": "nginx:latest"},
      {
        "name": "log-collector",
        "image": "fluent/fluent-bit:latest",
        "volumeMounts": [{"name": "varlog", "mountPath": "/var/log", "readOnly": true}]
      }
    ],
    "volumes": [
      {"name": "varlog", "hostPath": {"path": "/var/log"}}
    ]
  }
}
```

**Key feature:** Idempotent - running multiple times won't add duplicate sidecars.

---

## add-annotations

**Purpose:** Add structured mutation metadata as JSON annotation.

**Type:** Mutation

**Code:**
```lua
-- add-annotations.lua: Adds mutation metadata using glua modules

local json = require("json")
local time = require("time")

object.metadata = object.metadata or {}
object.metadata.annotations = object.metadata.annotations or {}

local mutation_info = {
  mutated_by = "glua-webhook",
  mutation_time = time.now(),
  script = "add-annotations.lua"
}

local encoded, err = json.stringify(mutation_info)
if not err then
  object.metadata.annotations["glua.maurice.fr/mutation-info"] = encoded
end
```

**How it works:**
1. Requires `json` module for encoding
2. Requires `time` module for Unix timestamp
3. Creates metadata object with webhook info
4. Encodes as JSON and stores in annotation

**Use cases:**
- Audit trail of mutations
- Storing structured metadata
- Demonstrating glua module usage

**Modules used:**
- `json.stringify()` - Encode Lua table to JSON
- `time.now()` - Get Unix timestamp

**Test:**
```bash
$ kubectl get pod nginx -o json | ./glua-webhook exec --script add-annotations.lua
{
  "metadata": {
    "annotations": {
      "glua.maurice.fr/mutation-info": "{\"mutated_by\":\"glua-webhook\",\"mutation_time\":1761688528,\"script\":\"add-annotations.lua\"}"
    }
  }
}
```

---

## validate-labels

**Purpose:** Validate that required labels exist and are non-empty.

**Type:** Validation

**Code:**
```lua
-- validate-labels.lua: Validates required labels are present

local required_labels = {"app", "env"}

if not object.metadata or not object.metadata.labels then
  error("Resource must have labels")
end

for _, label in ipairs(required_labels) do
  if not object.metadata.labels[label] or object.metadata.labels[label] == "" then
    error("Required label '" .. label .. "' is missing")
  end
end

print("All required labels present")
```

**How it works:**
1. Defines list of required label keys
2. Checks metadata and labels exist
3. Iterates through required labels
4. Calls `error()` if any label missing or empty
5. Prints success message if validation passes

**Use cases:**
- Enforce labeling policies
- Prevent misconfigured resources
- Demonstrate validation webhooks

**Test success:**
```bash
$ echo '{"kind":"Pod","metadata":{"labels":{"app":"nginx","env":"prod"}}}' | \
  ./glua-webhook exec --script validate-labels.lua
All required labels present
{"kind":"Pod","metadata":{"labels":{"app":"nginx","env":"prod"}}}
```

**Test failure:**
```bash
$ echo '{"kind":"Pod","metadata":{"labels":{"app":"nginx"}}}' | \
  ./glua-webhook exec --script validate-labels.lua
Error executing script: Required label 'env' is missing
```

**Note:** Use in ValidatingAdmissionWebhook, not MutatingAdmissionWebhook.

---

## propagate-labels

**Purpose:** Find labels matching pattern and append `-pod` suffix to values.

**Type:** Mutation

**Code:**
```lua
-- propagate-deployment-labels.lua: Propagates labels with -pod suffix
-- Example: foo.bar/baz="hello=true" -> foo.bar/baz="hello=true-pod"

local log = require("log")

if object.kind ~= "Pod" then return end

object.metadata.labels = object.metadata.labels or {}

local count = 0
for key, value in pairs(object.metadata.labels) do
  if string.match(key, "^foo%.bar/baz") then
    local new_value = value .. "-pod"
    if object.metadata.labels[key] ~= new_value then
      log.info("Propagating label " .. key .. ": " .. value .. " -> " .. new_value)
      object.metadata.labels[key] = new_value
      count = count + 1
    end
  end
end

if count > 0 then
  log.info("Propagated " .. count .. " labels with -pod suffix")
end
```

**How it works:**
1. Only processes Pod resources
2. Iterates through all labels
3. Matches labels with key pattern `foo.bar/baz*`
4. Appends `-pod` to the value
5. Logs each modification using `log` module

**Use cases:**
- Propagate Deployment labels to Pods with modifications
- Transform label values during admission
- Demonstrate pattern matching and logging

**Module used:**
- `log.info()` - Log informational messages

**Test:**
```bash
$ echo '{"kind":"Pod","metadata":{"labels":{"foo.bar/baz":"hello=true","app":"nginx"}}}' | \
  ./glua-webhook exec --script propagate-deployment-labels.lua
INFO: Propagating label foo.bar/baz: hello=true -> hello=true-pod
INFO: Propagated 1 labels with -pod suffix
{"kind":"Pod","metadata":{"labels":{"foo.bar/baz":"hello=true-pod","app":"nginx"}}}
```

**Pattern matching:**
- `^foo%.bar/baz` matches labels starting with `foo.bar/baz`
- `.` is escaped as `%.` in Lua patterns

---

## More Complex Examples

### Example: Resource Limits Enforcement

Set default CPU/memory limits for all containers:

```lua
-- set-resource-limits.lua
if object.kind ~= "Pod" then return end

for i = 1, #object.spec.containers do
  local c = object.spec.containers[i]

  c.resources = c.resources or {}
  c.resources.requests = c.resources.requests or {}
  c.resources.limits = c.resources.limits or {}

  -- Set defaults if not specified
  c.resources.requests.cpu = c.resources.requests.cpu or "100m"
  c.resources.requests.memory = c.resources.requests.memory or "128Mi"
  c.resources.limits.cpu = c.resources.limits.cpu or "1000m"
  c.resources.limits.memory = c.resources.limits.memory or "512Mi"
end
```

### Example: Dynamic Configuration from API

Fetch approved image tag from internal registry:

```lua
-- fetch-approved-tag.lua
local http = require("http")
local json = require("json")
local log = require("log")

if object.kind ~= "Pod" then return end

local resp, err = http.get("https://registry.internal/api/approved-tags/myapp")
if err then
  log.warn("Failed to fetch approved tag: " .. err)
  return
end

local data, err = json.parse(resp.body)
if err then
  log.warn("Failed to parse response: " .. err)
  return
end

if data.tag and object.spec.containers[1] then
  object.spec.containers[1].image = "registry.internal/myapp:" .. data.tag
  log.info("Updated image to approved tag: " .. data.tag)
end
```

### Example: Compliance Labeling

Add compliance and security labels:

```lua
-- compliance-labels.lua
local json = require("json")
local hash = require("hash")

-- Create audit metadata
local audit = {
  mutated_at = os.date("%Y-%m-%dT%H:%M:%SZ"),
  mutated_by = "glua-webhook",
  original_hash = hash.sha256(json.stringify(object) or ""):sub(1, 16)
}

-- Add to annotations
object.metadata.annotations = object.metadata.annotations or {}
object.metadata.annotations["audit/mutation-log"] = json.stringify(audit)

-- Add compliance labels
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["compliance/pci-dss"] = "validated"
object.metadata.labels["compliance/hipaa"] = "compliant"
object.metadata.labels["security/scanned"] = "true"
```

## Deploying Scripts

### Create ConfigMap

```bash
kubectl create configmap my-script \
  --from-file=script.lua=path/to/script.lua \
  -n default
```

### Reference in Resource

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  annotations:
    glua.maurice.fr/scripts: "default/my-script"
spec:
  containers:
  - name: nginx
    image: nginx
```

### Apply to All Resources in Namespace

Label the namespace to apply scripts automatically:

```bash
kubectl label namespace production \
  glua.maurice.fr/enabled=true \
  glua.maurice.fr/default-scripts=default/my-script
```

## Best Practices

1. **Keep scripts small** - One script, one responsibility
2. **Test locally first** - Use `glua-webhook exec` before deploying
3. **Make scripts idempotent** - Check if already processed
4. **Use early returns** - Filter resource types at the start
5. **Log important actions** - Use `log` module for visibility
6. **Handle errors gracefully** - Use `error()` for validation failures
7. **Document scripts** - Add comments explaining purpose

## Next Steps

- [Writing Lua Scripts](Writing-Lua-Scripts) - Complete scripting guide
- [Available Modules](Available-Modules) - Module reference
- [Best Practices](Best-Practices) - Advanced patterns
