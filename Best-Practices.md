# Best Practices

Patterns and anti-patterns for writing effective glua-webhook scripts.

## Script Design

### DO: Check Resource Types Early

Return early to avoid processing wrong resource types:

```lua
-- GOOD
if object.kind ~= "Pod" then return end

-- Rest of script only processes Pods
object.spec.containers[1].image = "nginx:latest"
```

```lua
-- BAD - crashes if not a Pod
if object.kind == "Pod" then
    object.spec.containers[1].image = "nginx:latest"
end
```

###DO: Use Safe Nil Checking

Always initialize nested tables before accessing:

```lua
-- GOOD
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["key"] = "value"
```

```lua
-- BAD - crashes if metadata is nil
object.metadata.labels["key"] = "value"
```

### DO: Make Scripts Idempotent

Scripts should be safe to run multiple times:

```lua
-- GOOD - check before adding
local has_sidecar = false
for i = 1, #object.spec.containers do
    if object.spec.containers[i].name == "sidecar" then
        has_sidecar = true
        break
    end
end

if not has_sidecar then
    table.insert(object.spec.containers, {name = "sidecar", image = "sidecar:latest"})
end
```

```lua
-- BAD - adds duplicate sidecars
table.insert(object.spec.containers, {name = "sidecar", image = "sidecar:latest"})
```

### DO: Use Logging

Log important decisions for debugging:

```lua
local log = require("log")

if object.kind ~= "Pod" then
    log.debug("Skipping non-Pod resource", "kind", object.kind)
    return
end

log.info("Adding sidecar", "pod", object.metadata.name)
table.insert(object.spec.containers, {...})
```

### DO: Handle Errors Gracefully

Check for errors from module functions:

```lua
local json = require("json")

local data, err = json.parse(object.metadata.annotations["config"])
if err then
    log.warn("Invalid config annotation", "error", err)
    -- Use defaults
    data = {feature_enabled = false}
end
```

### DON'T: Use Expensive Operations

Avoid operations that slow down admission:

```lua
-- BAD - slow HTTP call on every pod
local http = require("http")
for i = 1, 100 do
    local resp, _ = http.get("https://slow-api.com/data")
end

-- GOOD - single HTTP call, cache results
local resp, err = http.get("https://fast-api.com/config")
if not err then
    -- Use cached config
end
```

### DON'T: Modify Unrelated Fields

Only modify what's necessary:

```lua
-- GOOD - targeted change
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["env"] = "production"
```

```lua
-- BAD - unnecessary modifications
object.apiVersion = "v1"  -- Don't modify core fields
object.kind = "Pod"       -- Don't modify core fields
```

## Error Handling

### Validation Scripts

Use `error()` to reject resources:

```lua
-- Enforce required labels
if not object.metadata or not object.metadata.labels or
   not object.metadata.labels["owner"] then
    error("All Pods must have an owner label")
end

if not object.metadata.labels["cost-center"] then
    error("All Pods must have a cost-center label")
end
```

### Mutation Scripts

Don't use `error()` unless you want to block the resource:

```lua
-- GOOD - graceful fallback
local json = require("json")
local config, err = json.parse(object.metadata.annotations["config"])
if err then
    log.warn("Invalid config, using defaults")
    config = {replicas = 1}
end

-- BAD - blocks resource creation
local json = require("json")
local config, err = json.parse(object.metadata.annotations["config"])
if err then
    error("Invalid config: " .. err)  -- Resource rejected!
end
```

## Performance

### Keep Scripts Fast

Webhooks timeout after 10 seconds by default:

```lua
-- GOOD - fast operations
object.metadata.labels["env"] = "production"
object.metadata.annotations["processed"] = "true"
```

```lua
-- BAD - slow operations
for i = 1, 1000000 do
    -- expensive loop
end
time.sleep(5)  -- DON'T sleep in webhooks!
```

### Minimize HTTP Calls

```lua
-- GOOD - single call
local http = require("http")
local resp, err = http.get("https://config-server.internal/all-config")
if not err then
    local json = require("json")
    local config, _ = json.parse(resp.body)
    -- Use all config at once
end
```

```lua
-- BAD - multiple calls
local config1 = http.get("https://server.com/config1")
local config2 = http.get("https://server.com/config2")
local config3 = http.get("https://server.com/config3")
```

## Security

### DON'T Trust User Input

Validate annotations before using:

```lua
-- GOOD - validate first
local replicas = tonumber(object.metadata.annotations["replicas"])
if replicas and replicas > 0 and replicas <= 10 then
    object.spec.replicas = replicas
else
    log.warn("Invalid replicas annotation", "value", object.metadata.annotations["replicas"])
end
```

```lua
-- BAD - no validation
object.spec.replicas = tonumber(object.metadata.annotations["replicas"])
```

### DON'T Log Sensitive Data

Avoid logging secrets:

```lua
-- BAD
log.info("Processing pod", "env", object.spec.containers[1].env)  -- might contain secrets!

-- GOOD
log.info("Processing pod", "name", object.metadata.name)
```

### Use RBAC for ConfigMaps

Restrict who can create/edit script ConfigMaps:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind:Role
metadata:
  name: script-editor
  namespace: default
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["allowed-script1", "allowed-script2"]
  verbs: ["get", "update", "patch"]
```

## Testing

### Test Locally First

Always test with `glua-webhook exec` before deploying:

```bash
# Test on existing resource
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua

# Test on file
./glua-webhook exec --script myscript.lua --input pod.json --output result.json

# View diff
diff <(cat pod.json | jq -S .) <(cat result.json | jq -S .)
```

### Test Edge Cases

Test with minimal and maximal resources:

```lua
-- Test with Pod that has:
-- - No labels/annotations
-- - Empty containers array
-- - No resource limits
-- - Multiple containers
-- - Init containers
```

### Use Dry-Run

Test in cluster without actually creating resources:

```bash
kubectl apply --dry-run=server -f pod.yaml
```

## Organization

### One Responsibility Per Script

```lua
-- GOOD - add-labels.lua
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["env"] = "production"
object.metadata.labels["team"] = "platform"
```

```lua
-- BAD - do-everything.lua (too complex)
object.metadata.labels["env"] = "production"
table.insert(object.spec.containers, {...})
object.spec.resources = {...}
-- ... 100 more lines
```

### Chain Scripts for Complex Policies

```yaml
annotations:
  glua.maurice.fr/scripts: "common/labels,security/policies,monitoring/sidecars"
```

### Use Meaningful ConfigMap Names

```bash
# GOOD
kubectl create configmap inject-logging-sidecar --from-literal=script.lua='...'
kubectl create configmap enforce-resource-limits --from-literal=script.lua='...'
kubectl create configmap add-team-labels --from-literal=script.lua='...'

# BAD
kubectl create configmap script1 --from-literal=script.lua='...'
kubectl create configmap test --from-literal=script.lua='...'
```

## Common Patterns

### Label Propagation

```lua
-- Copy label from one key to another
if object.metadata.labels and object.metadata.labels["app"] then
    object.metadata.labels["app.kubernetes.io/name"] = object.metadata.labels["app"]
end
```

### Conditional Sidecar Injection

```lua
-- Only inject if label present
if object.metadata.labels and object.metadata.labels["inject-logging"] == "true" then
    table.insert(object.spec.containers, {
        name = "fluent-bit",
        image = "fluent/fluent-bit:latest"
    })
end
```

### Resource Defaults

```lua
-- Set defaults only if not specified
for i = 1, #object.spec.containers do
    local c = object.spec.containers[i]
    c.resources = c.resources or {}
    c.resources.requests = c.resources.requests or {}

    if not c.resources.requests.cpu then
        c.resources.requests.cpu = "100m"
    end
    if not c.resources.requests.memory then
        c.resources.requests.memory = "128Mi"
    end
end
```

### Validation with Detailed Errors

```lua
-- Check required labels
local required_labels = {"owner", "cost-center", "environment"}
for _, label in ipairs(required_labels) do
    if not object.metadata.labels or not object.metadata.labels[label] then
        error(string.format("Missing required label: %s", label))
    end
end

-- Validate format
if object.metadata.labels["cost-center"] then
    if not string.match(object.metadata.labels["cost-center"], "^CC%-%d+$") then
        error("cost-center must match format CC-NNNN (e.g., CC-1234)")
    end
end
```

## Anti-Patterns to Avoid

### Modifying Object Kind/APIVersion

```lua
-- NEVER do this
object.kind = "Deployment"  -- BAD
object.apiVersion = "apps/v1"  -- BAD
```

### Removing Required Fields

```lua
-- NEVER do this
object.metadata.name = nil  -- BAD
object.metadata.namespace = nil  -- BAD
```

### Infinite Loops

```lua
-- BAD - infinite loop
while true do
    -- ...
end

-- BAD - unbounded loop
for i = 1, tonumber(object.metadata.annotations["count"]) do
    -- What if count is 999999999?
end

-- GOOD - bounded loop with validation
local count = tonumber(object.metadata.annotations["count"]) or 0
if count > 0 and count <= 100 then
    for i = 1, count do
        -- safe
    end
end
```

### Using Global Variables

```lua
-- BAD - global variables can leak between scripts
MY_CONFIG = {...}

-- GOOD - local variables
local my_config = {...}
```

## Debugging

### Use log module

```lua
local log = require("log")
local spew = require("spew")

log.debug("Container count", "count", #object.spec.containers)
log.debug("Full object", "object", object)  -- JSON encoded

-- Or use spew for detailed structure
log.debug("Object dump", "dump", spew.sdump(object))
```

### Test with --verbose

```bash
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua --verbose
```

### Check Webhook Logs

```bash
kubectl logs -n glua-webhook deployment/glua-webhook -f | grep ERROR
```

## Summary

**DO:**
- Check resource types early
- Use safe nil checking (`or {}`)
- Make scripts idempotent
- Log important actions
- Handle errors gracefully
- Test locally first
- Keep scripts fast and focused

**DON'T:**
- Modify core fields (kind, apiVersion)
- Trust user input without validation
- Use expensive operations
- Log sensitive data
- Create infinite loops
- Use global variables

## See Also

- [Writing Lua Scripts](Writing-Lua-Scripts) - Complete scripting guide
- [Script Examples](Script-Examples) - Real, tested examples
- [Available Modules](Available-Modules) - Module documentation
- [Troubleshooting](Troubleshooting) - Common issues and solutions
