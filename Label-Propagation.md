# Label Propagation

Copy and transform labels between resources or within resources.

## Use Case

Automatically standardize labels, copy labels from Deployments to Pods, or transform legacy labels to new formats.

## Example: Standardize Labels

```lua
-- propagate-labels.lua
if object.kind ~= "Pod" then return end

object.metadata.labels = object.metadata.labels or {}

-- Copy app label to standard Kubernetes label
if object.metadata.labels["app"] then
    object.metadata.labels["app.kubernetes.io/name"] = object.metadata.labels["app"]
end

-- Copy version
if object.metadata.labels["version"] then
    object.metadata.labels["app.kubernetes.io/version"] = object.metadata.labels["version"]
end

-- Copy team to owner
if object.metadata.labels["team"] then
    object.metadata.labels["owner"] = object.metadata.labels["team"]
end
```

## See [Script-Examples#propagate-deployment-labels](Script-Examples) for full example.

## See Also

- [Script Examples](Script-Examples)
- [Best Practices](Best-Practices)
