# API Reference

Technical reference for glua-webhook webhook API and object structure.

## Webhook Endpoints

### POST /mutate

Mutating admission webhook endpoint.

**Request**: AdmissionReview (apiVersion: admission.k8s.io/v1)

**Response**: AdmissionReview with AdmissionResponse

**Example Request:**
```json
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "request": {
    "uid": "abc123",
    "kind": {"group": "", "version": "v1", "kind": "Pod"},
    "resource": {"group": "", "version": "v1", "resource": "pods"},
    "operation": "CREATE",
    "object": { ... }
  }
}
```

### POST /validate

Validating admission webhook endpoint.

**Request**: AdmissionReview (apiVersion: admission.k8s.io/v1)

**Response**: AdmissionReview with allowed/denied status

## Object Structure in Lua

The global `object` variable in Lua scripts is a table representing the Kubernetes resource:

```lua
object = {
    apiVersion = "v1",
    kind = "Pod",
    metadata = {
        name = "nginx",
        namespace = "default",
        labels = {app = "nginx"},
        annotations = {},
        uid = "abc-123",
        creationTimestamp = "2024-10-28T23:00:00Z"
    },
    spec = {
        containers = {
            {
                name = "nginx",
                image = "nginx:latest",
                ports = {{containerPort = 80}}
            }
        }
    }
}
```

## See Also

- [Writing Lua Scripts](Writing-Lua-Scripts)
- [Configuration](Configuration)
