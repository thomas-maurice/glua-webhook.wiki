# Policy Enforcement

Validate and enforce organizational policies using validation webhooks.

## Validation vs Mutation

- **Mutation**: Transform resources (add sidecars, set defaults)
- **Validation**: Reject resources that don't meet policies

## Enabling Validation

```bash
kubectl label namespace prod glua.maurice.fr/validation-enabled=true
```

## Example: Enforce Required Labels

```lua
-- validate-labels.lua
if object.kind ~= "Pod" then return end

if not object.metadata or not object.metadata.labels then
    error("All Pods must have labels")
end

local required = {"owner", "cost-center", "environment"}
for _, label in ipairs(required) do
    if not object.metadata.labels[label] then
        error(string.format("Missing required label: %s", label))
    end
end
```

## Example: Enforce Resource Limits

```lua
-- validate-resources.lua
if object.kind ~= "Pod" then return end

for i = 1, #object.spec.containers do
    local c = object.spec.containers[i]
    if not c.resources or not c.resources.limits then
        error(string.format("Container %s must have resource limits", c.name))
    end
end
```

## See Also

- [Writing Lua Scripts](Writing-Lua-Scripts)
- [Script Examples](Script-Examples)
- [Configuration](Configuration)
