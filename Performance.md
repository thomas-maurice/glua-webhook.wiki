# Performance

Optimization tips and performance characteristics of glua-webhook.

## Webhook Performance

- **Script Execution**: <1ms for simple scripts (adding labels)
- **ConfigMap Loading**: Cached, <1ms after first load
- **HTTP Overhead**: ~2-5ms roundtrip
- **Timeout**: Default 10 seconds (configurable in WebhookConfiguration)

## Optimization Tips

### 1. Keep Scripts Simple

```lua
-- FAST - direct assignment
object.metadata.labels["env"] = "production"

-- SLOW - unnecessary loops
for k, v in pairs({env = "production"}) do
    object.metadata.labels[k] = v
end
```

### 2. Cache HTTP Calls

Don't make the same HTTP call for every resource:

```lua
-- Consider caching externally or using namespace-level defaults
```

### 3. Early Returns

```lua
-- Return early to skip unnecessary work
if object.kind ~= "Pod" then return end
if object.metadata.namespace == "kube-system" then return end
```

### 4. Minimize Module Loading

Only require modules you actually use:

```lua
-- GOOD - only load what's needed
if needs_json then
    local json = require("json")
    -- use json
end

-- BAD - load everything
local json = require("json")
local yaml = require("yaml")
local http = require("http")
-- ... but only use json
```

## Monitoring

Monitor webhook performance:

```bash
kubectl logs -n glua-webhook deployment/glua-webhook | grep "duration"
```

## See Also

- [Best Practices](Best-Practices)
- [Troubleshooting](Troubleshooting)
