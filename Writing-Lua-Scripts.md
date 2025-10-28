# Writing Lua Scripts

Complete guide to writing Lua scripts for glua-webhook.

## Table of Contents

- [How It Works](#how-it-works)
- [The `object` Variable](#the-object-variable)
- [Safe Nil Checking](#safe-nil-checking)
- [Manipulating Resources](#manipulating-resources)
- [Using Modules](#using-modules)
- [Testing Scripts](#testing-scripts)
- [Best Practices](#best-practices)

## How It Works

When a Kubernetes resource is admitted, glua-webhook:

1. **Receives AdmissionReview** from Kubernetes API server
2. **Extracts resource** from the request
3. **Converts to JSON** and parses into Lua table
4. **Sets global `object`** variable to this table
5. **Executes your script** in isolated Lua VM
6. **Converts back to JSON** after modifications
7. **Generates JSONPatch** with differences
8. **Returns AdmissionReview** response

**Key insight:** The `object` variable is a Lua table that exactly mirrors the Kubernetes resource structure.

## The `object` Variable

### Structure Mapping

Kubernetes YAML maps directly to Lua tables:

**Kubernetes YAML:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: default
  labels:
    app: nginx
    env: prod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

**Lua table (`object`):**
```lua
object = {
  apiVersion = "v1",
  kind = "Pod",
  metadata = {
    name = "nginx",
    namespace = "default",
    labels = {
      app = "nginx",
      env = "prod"
    }
  },
  spec = {
    containers = {
      {  -- Arrays in Lua are 1-indexed tables
        name = "nginx",
        image = "nginx:latest",
        ports = {
          {containerPort = 80}
        }
      }
    }
  }
}
```

### Accessing Fields

```lua
-- Read simple fields
local name = object.metadata.name                 -- "nginx"
local kind = object.kind                          -- "Pod"
local namespace = object.metadata.namespace       -- "default"

-- Read labels
local app = object.metadata.labels["app"]         -- "nginx"
local env = object.metadata.labels.env            -- "prod" (alternative syntax)

-- Read array elements (1-indexed!)
local first_container = object.spec.containers[1]
local container_name = object.spec.containers[1].name
local port = object.spec.containers[1].ports[1].containerPort

-- Check if field exists
if object.metadata.annotations then
  -- Annotations exist
end

if object.metadata.labels and object.metadata.labels["app"] then
  -- Label "app" exists
end
```

### Modifying Fields

```lua
-- Modify simple field
object.metadata.name = "new-name"

-- Add/modify label
object.metadata.labels["new-label"] = "value"

-- Modify array element
object.spec.containers[1].image = "nginx:1.21"

-- Add to array
table.insert(object.spec.containers, {
  name = "sidecar",
  image = "sidecar:latest"
})
```

## Safe Nil Checking

**CRITICAL:** Always check for nil before accessing nested fields.

### The Problem

```lua
-- WRONG - crashes if metadata is nil
object.metadata.labels["key"] = "value"

-- WRONG - crashes if labels is nil
if object.metadata.labels["app"] == "nginx" then
  -- ...
end
```

### The Solution

Use Lua's `or` operator for initialization:

```lua
-- CORRECT - safe initialization
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["key"] = "value"

-- CORRECT - safe checking
if object.metadata and object.metadata.labels and
   object.metadata.labels["app"] == "nginx" then
  -- ...
end

-- ALTERNATIVE - using not
if not object.metadata or not object.metadata.labels then
  object.metadata = object.metadata or {}
  object.metadata.labels = {}
end
```

### Common Pattern

```lua
-- Initialize all levels at once
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.annotations = object.metadata.annotations or {}

-- Now safe to use
object.metadata.labels["foo"] = "bar"
object.metadata.annotations["baz"] = "qux"
```

## Manipulating Resources

### Labels

```lua
-- Initialize
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}

-- Add label
object.metadata.labels["env"] = "production"
object.metadata.labels["team"] = "platform"

-- Copy label
if object.metadata.labels["app"] then
  object.metadata.labels["app.kubernetes.io/name"] = object.metadata.labels["app"]
end

-- Remove label (set to nil)
object.metadata.labels["old-label"] = nil

-- Iterate labels
for key, value in pairs(object.metadata.labels) do
  print("Label: " .. key .. " = " .. value)
end

-- Check label exists
if object.metadata.labels and object.metadata.labels["required-label"] then
  -- Label exists
else
  error("Missing required label")
end
```

### Annotations

```lua
-- Initialize
object.metadata.annotations = object.metadata.annotations or {}

-- Add annotation
object.metadata.annotations["description"] = "Managed by glua-webhook"

-- Store structured data (use JSON)
local json = require("json")
local data = {processed = true, timestamp = os.time()}
local encoded, err = json.stringify(data)
if not err then
  object.metadata.annotations["processing-info"] = encoded
end

-- Read structured data
if object.metadata.annotations["processing-info"] then
  local data, err = json.parse(object.metadata.annotations["processing-info"])
  if not err then
    print("Processed: " .. tostring(data.processed))
  end
end
```

### Containers

**Adding a container:**
```lua
if object.kind ~= "Pod" then return end

object.spec = object.spec or {}
object.spec.containers = object.spec.containers or {}

table.insert(object.spec.containers, {
  name = "sidecar",
  image = "my-sidecar:latest",
  env = {
    {name = "LOG_LEVEL", value = "info"},
    {name = "APP_NAME", value = object.metadata.name}
  },
  ports = {{containerPort = 9090, name = "metrics"}},
  volumeMounts = {
    {name = "config", mountPath = "/etc/config", readOnly = true}
  },
  resources = {
    requests = {cpu = "100m", memory = "128Mi"},
    limits = {cpu = "500m", memory = "512Mi"}
  }
})
```

**Modifying all containers:**
```lua
for i = 1, #object.spec.containers do
  local c = object.spec.containers[i]

  -- Add environment variable to all
  c.env = c.env or {}
  table.insert(c.env, {name = "CLUSTER", value = "prod"})

  -- Set resource requests if missing
  c.resources = c.resources or {}
  c.resources.requests = c.resources.requests or {}
  c.resources.requests.cpu = c.resources.requests.cpu or "100m"
  c.resources.requests.memory = c.resources.requests.memory or "128Mi"
end
```

**Finding specific container:**
```lua
for i = 1, #object.spec.containers do
  if object.spec.containers[i].name == "app" then
    -- Update this specific container
    object.spec.containers[i].image = "app:v2.0"
    object.spec.containers[i].command = {"/bin/sh", "-c", "exec /app/start"}
  end
end
```

**Checking if container exists:**
```lua
local has_sidecar = false
for i = 1, #object.spec.containers do
  if object.spec.containers[i].name == "sidecar" then
    has_sidecar = true
    break
  end
end

if not has_sidecar then
  -- Add sidecar
end
```

### Volumes

```lua
object.spec.volumes = object.spec.volumes or {}

-- ConfigMap volume
table.insert(object.spec.volumes, {
  name = "config",
  configMap = {
    name = "app-config",
    items = {{key = "app.conf", path = "app.conf"}}
  }
})

-- Secret volume
table.insert(object.spec.volumes, {
  name = "secrets",
  secret = {
    secretName = "app-secrets",
    defaultMode = 0400
  }
})

-- EmptyDir
table.insert(object.spec.volumes, {
  name = "cache",
  emptyDir = {sizeLimit = "1Gi"}
})

-- HostPath
table.insert(object.spec.volumes, {
  name = "host-data",
  hostPath = {path = "/var/data", type = "DirectoryOrCreate"}
})
```

### Init Containers

```lua
object.spec.initContainers = object.spec.initContainers or {}

-- Wait for database
table.insert(object.spec.initContainers, {
  name = "wait-for-db",
  image = "busybox:latest",
  command = {"sh", "-c", "until nc -z db 5432; do sleep 2; done"}
})

-- Copy configs
table.insert(object.spec.initContainers, {
  name = "copy-configs",
  image = "busybox:latest",
  command = {"cp", "/source/config", "/dest/config"},
  volumeMounts = {
    {name = "source", mountPath = "/source"},
    {name = "dest", mountPath = "/dest"}
  }
})
```

### Services

```lua
if object.kind ~= "Service" then return end

object.spec = object.spec or {}

-- Set type
object.spec.type = "LoadBalancer"

-- Add port
object.spec.ports = object.spec.ports or {}
table.insert(object.spec.ports, {
  name = "https",
  port = 443,
  targetPort = 8443,
  protocol = "TCP"
})

-- Set selector
object.spec.selector = object.spec.selector or {}
object.spec.selector["app"] = "myapp"

-- Cloud provider annotations
object.metadata.annotations = object.metadata.annotations or {}
object.metadata.annotations["service.beta.kubernetes.io/aws-load-balancer-type"] = "nlb"
```

## Using Modules

glua-webhook provides access to [glua modules](https://github.com/thomas-maurice/glua):

### JSON Module

```lua
local json = require("json")

-- Stringify (Lua table to JSON string)
local data = {name = "test", values = {1, 2, 3}}
local str, err = json.stringify(data)
if err then
  error("JSON stringify failed: " .. err)
end
-- str = '{"name":"test","values":[1,2,3]}'

-- Parse (JSON string to Lua table)
local obj, err = json.parse('{"key":"value"}')
if err then
  error("JSON parse failed: " .. err)
end
-- obj.key = "value"
```

### Log Module

```lua
local log = require("log")

-- Log levels
log.info("Processing resource: " .. object.metadata.name)
log.warn("Missing optional field")
log.error("Validation failed")
log.debug("Debug information")

-- Logs appear in webhook pod logs
```

### Hash Module

```lua
local hash = require("hash")

-- SHA256
local sha = hash.sha256("data to hash")

-- MD5
local md5 = hash.md5("data")

-- Use for generating unique IDs
local uid = hash.sha256(object.metadata.name .. object.metadata.namespace)
object.metadata.labels["uid"] = uid:sub(1, 8)
```

### Time Module

```lua
local time = require("time")

-- Current Unix timestamp
local now = time.now()

-- Format timestamp
local formatted = time.format(now, "%Y-%m-%d %H:%M:%S")

-- Parse timestamp
local ts, err = time.parse("2025-01-15", "%Y-%m-%d")

-- Use for timestamps
object.metadata.annotations["processed-at"] = tostring(time.now())
```

### HTTP Module

```lua
local http = require("http")
local json = require("json")

-- GET request
local resp, err = http.get("https://api.example.com/data")
if err then
  log.error("HTTP request failed: " .. err)
  return
end

-- Parse response
local data, err = json.parse(resp.body)
if not err then
  -- Use data
  object.metadata.labels["api-version"] = data.version
end

-- POST request
local resp, err = http.post("https://api.example.com/notify", {
  headers = {["Content-Type"] = "application/json"},
  body = json.stringify({event = "pod-created", name = object.metadata.name})
})
```

### YAML Module

```lua
local yaml = require("yaml")

-- Parse YAML
local data, err = yaml.parse([[
key: value
list:
  - item1
  - item2
]])

-- Stringify (Lua table to YAML)
local str, err = yaml.stringify({key = "value", nested = {foo = "bar"}})
```

## Testing Scripts

### Local Testing with `exec` Command

Test scripts before deploying:

```bash
# Test on existing resource
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua

# Test with verbose logging
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua --verbose

# Test on file
./glua-webhook exec --script myscript.lua --input pod.json --output result.json

# View diff
diff <(cat pod.json | jq -S .) <(cat result.json | jq -S .)

# Chain scripts
kubectl get pod nginx -o json | \
  ./glua-webhook exec --script script1.lua | \
  ./glua-webhook exec --script script2.lua
```

### Test Script Template

```lua
local log = require("log")

-- Enable logging for testing
log.info("Script started")

-- Filter by type
if object.kind ~= "Pod" then
  log.info("Skipping non-Pod: " .. object.kind)
  return
end

-- Log what you're doing
log.info("Processing Pod: " .. object.metadata.name)

-- Your logic here
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["test"] = "value"

log.info("Script completed successfully")
```

### Dry Run in Kubernetes

```bash
# Test without actually creating
kubectl apply --dry-run=server -f pod.yaml -o yaml

# This runs through admission webhooks and shows result
```

## Best Practices

### 1. Always Filter Resource Types

```lua
-- Early return for types you don't handle
if object.kind ~= "Pod" then return end

-- Or handle multiple types
if object.kind ~= "Pod" and object.kind ~= "Deployment" then
  return
end
```

### 2. Use Idempotent Scripts

Scripts may run multiple times. Make them idempotent:

```lua
-- Check if already processed
if object.metadata.labels and object.metadata.labels["processed"] == "true" then
  return  -- Already processed
end

-- Check if sidecar exists
for i = 1, #object.spec.containers do
  if object.spec.containers[i].name == "sidecar" then
    return  -- Already has sidecar
  end
end

-- Now safe to add
```

### 3. Handle Errors Gracefully

```lua
-- Use error() for validation failures
if not object.metadata.labels["required-label"] then
  error("Missing required label: required-label")
end

-- Log warnings for optional issues
local log = require("log")
if not object.metadata.annotations then
  log.warn("No annotations found, using defaults")
end
```

### 4. Keep Scripts Small

- One script = one responsibility
- Break complex logic into multiple scripts
- Chain scripts with `glua.maurice.fr/scripts: "ns/script1,ns/script2"`

### 5. Use Descriptive Names

```lua
-- Good
for i = 1, #object.spec.containers do
  local container = object.spec.containers[i]
  if container.name == "app" then
    -- ...
  end
end

-- Bad
for i = 1, #object.spec.containers do
  local c = object.spec.containers[i]
  if c.name == "app" then
    -- ...
  end
end
```

### 6. Document Your Scripts

```lua
-- add-monitoring-sidecar.lua
-- Injects Prometheus node-exporter sidecar into all Pods in production namespace
-- Adds volumes for /proc and /sys access
-- Sets Prometheus scrape annotations

local log = require("log")

if object.kind ~= "Pod" then return end
if object.metadata.namespace ~= "production" then return end

-- ... rest of script
```

## Common Patterns

### Pattern: Conditional Mutation

```lua
-- Only mutate if label present
if object.metadata.labels and object.metadata.labels["inject-sidecar"] == "true" then
  -- Add sidecar
end
```

### Pattern: Copy Metadata

```lua
-- Copy labels from one prefix to another
if object.metadata.labels then
  for key, value in pairs(object.metadata.labels) do
    if string.match(key, "^app%.kubernetes%.io/") then
      local new_key = "custom.io/" .. key:gsub("^app%.kubernetes%.io/", "")
      object.metadata.labels[new_key] = value
    end
  end
end
```

### Pattern: Set Defaults

```lua
-- Set defaults only if not specified
object.spec.containers[1].resources = object.spec.containers[1].resources or {}
object.spec.containers[1].resources.requests = object.spec.containers[1].resources.requests or {}

if not object.spec.containers[1].resources.requests.cpu then
  object.spec.containers[1].resources.requests.cpu = "100m"
end
```

## Next Steps

- [Script Examples](Script-Examples) - Real, tested examples
- [Available Modules](Available-Modules) - Complete module reference
- [Best Practices](Best-Practices) - Advanced patterns and anti-patterns
