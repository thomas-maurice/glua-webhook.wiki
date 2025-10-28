# Default Values

Automatically set sensible defaults for Kubernetes resources.

## Use Case

Ensure all Pods have minimum resource requests/limits, default labels, or standard configurations without modifying every deployment manually.

## Example: Resource Defaults

```lua
-- set-resource-defaults.lua
if object.kind ~= "Pod" then return end

for i = 1, #object.spec.containers do
    local c = object.spec.containers[i]

    c.resources = c.resources or {}
    c.resources.requests = c.resources.requests or {}
    c.resources.limits = c.resources.limits or {}

    -- Set defaults only if not specified
    if not c.resources.requests.cpu then
        c.resources.requests.cpu = "100m"
    end
    if not c.resources.requests.memory then
        c.resources.requests.memory = "128Mi"
    end
    if not c.resources.limits.cpu then
        c.resources.limits.cpu = "1000m"
    end
    if not c.resources.limits.memory then
        c.resources.limits.memory = "512Mi"
    end
end
```

## Apply Namespace-Wide

```bash
kubectl create configmap resource-defaults --from-file=script.lua=set-defaults.lua
kubectl label namespace prod glua.maurice.fr/default-scripts=prod/resource-defaults
```

Now all Pods in `prod` namespace get defaults automatically.

## See Also

- [Script Examples](Script-Examples)
- [Configuration](Configuration)
