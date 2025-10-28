# Sidecar Injection

Automatically inject sidecar containers into Pods using Lua scripts.

## What is Sidecar Injection?

A sidecar container runs alongside your main application container in the same Pod, providing auxiliary functionality like logging, monitoring, security, or service mesh proxies.

## Basic Sidecar Injection

```lua
-- inject-sidecar.lua
if object.kind ~= "Pod" then return end

object.spec = object.spec or {}
object.spec.containers = object.spec.containers or {}

-- Check if sidecar already exists (idempotent)
for i = 1, #object.spec.containers do
    if object.spec.containers[i].name == "sidecar" then
        return
    end
end

-- Add sidecar container
table.insert(object.spec.containers, {
    name = "sidecar",
    image = "sidecar:latest",
    ports = {{containerPort = 9090, name = "metrics"}}
})
```

## Complete Examples

See [Script-Examples#inject-sidecar](Script-Examples#inject-sidecar) for full working examples.

## Use Cases

- Logging sidecars (Fluent Bit, Filebeat)
- Monitoring sidecars (Prometheus exporters)
- Security sidecars (Vault agents, certificate managers)
- Service mesh proxies (Envoy, Linkerd)
- Configuration sync

## See Also

- [Script Examples](Script-Examples)
- [Writing Lua Scripts](Writing-Lua-Scripts)
- [Best Practices](Best-Practices)
