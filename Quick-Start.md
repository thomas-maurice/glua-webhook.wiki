# Quick Start Guide

Get glua-webhook running in 5 minutes.

## Prerequisites

- Kubernetes cluster (1.16+)
- kubectl configured
- cluster-admin permissions (for webhook setup)

## Step 1: Deploy glua-webhook

```bash
# Create namespace
kubectl create namespace glua-webhook

# Deploy everything (RBAC, deployment, service, webhooks)
kubectl apply -f https://github.com/thomas-maurice/glua-webhook/releases/latest/download/install.yaml

# Verify deployment
kubectl get pods -n glua-webhook
```

Expected output:
```
NAME                             READY   STATUS    RESTARTS   AGE
glua-webhook-67d4c7b9f8-x5z2k   1/1     Running   0          30s
```

## Step 2: Enable for a Namespace

```bash
# Enable mutation webhook for default namespace
kubectl label namespace default glua.maurice.fr/enabled=true

# Optionally enable validation webhook
kubectl label namespace default glua.maurice.fr/validation-enabled=true
```

## Step 3: Create Your First Script

Create a simple script that adds labels:

```bash
kubectl create configmap my-first-script \
  --namespace default \
  --from-literal=script.lua='
-- Add processing labels
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["processed-by"] = "glua-webhook"
object.metadata.labels["processed-at"] = os.date("%Y-%m-%dT%H:%M:%SZ")
'
```

## Step 4: Use It

Create a Pod that references your script:

```bash
kubectl run test-pod --image=nginx \
  --annotations='glua.maurice.fr/scripts=default/my-first-script'
```

## Step 5: Verify It Worked

```bash
# Check labels
kubectl get pod test-pod -o jsonpath='{.metadata.labels}' | jq

# You should see:
# {
#   "processed-at": "2025-10-28T23:00:00Z",
#   "processed-by": "glua-webhook",
#   "run": "test-pod"
# }
```

## Step 6: Update the Script (No Redeployment!)

Edit the ConfigMap to change behavior:

```bash
kubectl edit configmap my-first-script
```

Change the script:
```lua
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["processed-by"] = "glua-webhook"
object.metadata.labels["environment"] = "production"
object.metadata.labels["team"] = "platform"
```

Delete and recreate the Pod to see new labels:

```bash
kubectl delete pod test-pod
kubectl run test-pod --image=nginx \
  --annotations='glua.maurice.fr/scripts=default/my-first-script'

kubectl get pod test-pod -o jsonpath='{.metadata.labels}' | jq
```

**Success!** You changed the policy by editing a ConfigMap - no recompilation or redeployment.

## Common Next Steps

### Add Sidecar Container

```bash
kubectl create configmap inject-sidecar --from-literal=script.lua='
if object.kind ~= "Pod" then return end

object.spec = object.spec or {}
object.spec.containers = object.spec.containers or {}

-- Check if sidecar already exists
for i = 1, #object.spec.containers do
  if object.spec.containers[i].name == "log-collector" then
    return
  end
end

-- Add fluent-bit sidecar
table.insert(object.spec.containers, {
  name = "log-collector",
  image = "fluent/fluent-bit:latest",
  volumeMounts = {{name = "varlog", mountPath = "/var/log", readOnly = true}}
})

-- Add volume
object.spec.volumes = object.spec.volumes or {}
table.insert(object.spec.volumes, {
  name = "varlog",
  hostPath = {path = "/var/log"}
})
'
```

Use it:
```bash
kubectl run app --image=myapp:latest \
  --annotations='glua.maurice.fr/scripts=default/inject-sidecar'

kubectl get pod app -o jsonpath='{.spec.containers[*].name}'
# Output: app log-collector
```

### Enforce Required Labels (Validation)

```bash
kubectl create configmap validate-labels --from-literal=script.lua='
if object.kind ~= "Pod" then return end

if not object.metadata or not object.metadata.labels or
   not object.metadata.labels["owner"] then
  error("All Pods must have an owner label")
end

if not object.metadata.labels["cost-center"] then
  error("All Pods must have a cost-center label")
end
'
```

Make sure validation webhook is enabled:
```bash
kubectl label namespace default glua.maurice.fr/validation-enabled=true
```

Test it:
```bash
# This fails
$ kubectl run test --image=nginx \
    --annotations='glua.maurice.fr/scripts=default/validate-labels'
Error: All Pods must have an owner label

# This succeeds
$ kubectl run test --image=nginx \
    --labels='owner=john,cost-center=CC-1234' \
    --annotations='glua.maurice.fr/scripts=default/validate-labels'
pod/test created
```

### Apply to All Pods in Namespace

Instead of annotating each resource, apply scripts to entire namespace:

```bash
kubectl label namespace default \
  glua.maurice.fr/default-scripts=default/my-first-script,default/inject-sidecar
```

Now all Pods in `default` namespace automatically get processed.

## Testing Scripts Locally

Before deploying, test scripts locally:

```bash
# Download CLI
wget https://github.com/thomas-maurice/glua-webhook/releases/latest/download/glua-webhook-linux-amd64
chmod +x glua-webhook-linux-amd64

# Test on existing Pod
kubectl get pod test-pod -o json | \
  ./glua-webhook-linux-amd64 exec --script myscript.lua | jq

# Test on file
./glua-webhook-linux-amd64 exec --script myscript.lua \
  --input pod.json --output result.json

# View diff
diff <(cat pod.json | jq -S .) <(cat result.json | jq -S .)
```

## Next Steps

- [Writing Lua Scripts](Writing-Lua-Scripts) - Complete guide to manipulating resources
- [Script Examples](Script-Examples) - Real examples with explanations
- [Configuration](Configuration) - Annotations, labels, and flags
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Troubleshooting Quick Start

### Webhook Not Processing

```bash
# Check namespace is labeled
kubectl get namespace default -o jsonpath='{.metadata.labels}'

# Should include: glua.maurice.fr/enabled=true
```

### Script Errors

```bash
# View webhook logs
kubectl logs -n glua-webhook deployment/glua-webhook -f

# Test script locally first
kubectl get pod test-pod -o json | ./glua-webhook exec --script myscript.lua
```

### TLS Issues

```bash
# Check certificate
kubectl get secret glua-webhook-certs -n glua-webhook

# View certificate details
kubectl get secret glua-webhook-certs -n glua-webhook \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout
```

See [Troubleshooting](Troubleshooting) for more solutions.
