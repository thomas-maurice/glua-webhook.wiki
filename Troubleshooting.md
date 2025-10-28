# Troubleshooting

Common issues and solutions for glua-webhook.

## Table of Contents

- [Webhook Not Receiving Requests](#webhook-not-receiving-requests)
- [Script Execution Errors](#script-execution-errors)
- [TLS Certificate Issues](#tls-certificate-issues)
- [ConfigMap Not Found](#configmap-not-found)
- [Performance Issues](#performance-issues)
- [Debugging Tips](#debugging-tips)

## Webhook Not Receiving Requests

### Check Webhook Configuration

```bash
# Check mutating webhook
kubectl get mutatingwebhookconfiguration glua-mutating-webhook -o yaml

# Check validating webhook
kubectl get validatingwebhookconfiguration glua-validating-webhook -o yaml
```

**Look for:**
- `clientConfig.service` points to correct service
- `namespaceSelector` includes your namespace
- `failurePolicy` is set appropriately

### Verify Namespace Labels

```bash
# Check namespace has required label
kubectl get namespace default -o jsonpath='{.metadata.labels}'
```

**Expected labels:**
- `glua.maurice.fr/enabled=true` for mutation
- `glua.maurice.fr/validation-enabled=true` for validation

**Fix:**
```bash
kubectl label namespace default glua.maurice.fr/enabled=true
```

### Check Webhook Pods

```bash
# Check pods are running
kubectl get pods -n glua-webhook

# View logs
kubectl logs -n glua-webhook deployment/glua-webhook -f

# Describe pod for events
kubectl describe pod -n glua-webhook
```

### Verify Service and Endpoints

```bash
# Check service exists
kubectl get svc -n glua-webhook

# Check endpoints (should list pod IPs)
kubectl get endpoints -n glua-webhook
```

## Script Execution Errors

### View Webhook Logs

```bash
# View recent logs
kubectl logs -n glua-webhook deployment/glua-webhook --tail=100

# Follow logs
kubectl logs -n glua-webhook deployment/glua-webhook -f

# Search for errors
kubectl logs -n glua-webhook deployment/glua-webhook | grep ERROR
```

### Test Script Locally

Before debugging in Kubernetes, test locally:

```bash
# Test on existing resource
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua

# Test with verbose logging
kubectl get pod nginx -o json | ./glua-webhook exec --script myscript.lua --verbose
```

### Common Script Errors

**Error: `attempt to index a nil value`**
```lua
-- WRONG - crashes if metadata is nil
object.metadata.labels["key"] = "value"

-- CORRECT
object.metadata = object.metadata or {}
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["key"] = "value"
```

**Error: `bad argument #1 to 'insert'`**
```lua
-- WRONG - containers might be nil
table.insert(object.spec.containers, {name = "sidecar"})

-- CORRECT
object.spec.containers = object.spec.containers or {}
table.insert(object.spec.containers, {name = "sidecar"})
```

**Error: `attempt to call a nil value`**
```lua
-- Module not loaded
local json = require("json")  -- Add this line
local str = json.stringify({foo = "bar"})
```

## TLS Certificate Issues

### Check Certificate Secret

```bash
# Verify secret exists
kubectl get secret glua-webhook-certs -n glua-webhook

# View certificate details
kubectl get secret glua-webhook-certs -n glua-webhook \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout
```

### Verify Certificate SANs

```bash
# Check Subject Alternative Names
kubectl get secret glua-webhook-certs -n glua-webhook \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout | grep DNS
```

**Expected SANs:**
- `DNS:glua-webhook.glua-webhook.svc`
- `DNS:glua-webhook.glua-webhook.svc.cluster.local`

### Regenerate Certificates

If certificates are invalid:

```bash
# Delete old secret
kubectl delete secret glua-webhook-certs -n glua-webhook

# Regenerate
./scripts/generate-certs.sh

# Create new secret
kubectl create secret tls glua-webhook-certs \
  --cert=certs/tls.crt \
  --key=certs/tls.key \
  -n glua-webhook

# Restart webhook
kubectl rollout restart deployment/glua-webhook -n glua-webhook
```

## ConfigMap Not Found

### Verify ConfigMap Exists

```bash
# Check ConfigMap in correct namespace
kubectl get configmap my-script -n default

# View contents
kubectl get configmap my-script -n default -o yaml
```

### Check Annotation Format

```bash
# Get resource annotation
kubectl get pod mypod -o jsonpath='{.metadata.annotations}'
```

**Common mistakes:**
```yaml
# WRONG - missing namespace
annotations:
  glua.maurice.fr/scripts: "my-script"

# CORRECT - includes namespace
annotations:
  glua.maurice.fr/scripts: "default/my-script"
```

### Verify RBAC Permissions

```bash
# Check webhook can access ConfigMaps
kubectl auth can-i get configmaps \
  --as=system:serviceaccount:glua-webhook:glua-webhook \
  -n default
```

**If "no":**
```bash
# Check ClusterRole
kubectl get clusterrole glua-webhook -o yaml

# Check ClusterRoleBinding
kubectl get clusterrolebinding glua-webhook -o yaml
```

## Performance Issues

### Check Webhook Latency

```bash
# View logs with timing
kubectl logs -n glua-webhook deployment/glua-webhook | grep "completed in"

# Find slow scripts
kubectl logs -n glua-webhook deployment/glua-webhook | grep "ms$" | sort -t':' -k5 -n
```

### Identify Slow Scripts

```bash
# Extract script execution times
kubectl logs -n glua-webhook deployment/glua-webhook | \
  grep "completed successfully" | \
  awk '{print $NF, $(NF-2)}' | \
  sort -n
```

### Optimize Scripts

**Avoid:**
- HTTP requests in every script run
- Complex loops over large arrays
- Loading large data in scripts

**Prefer:**
- Early returns for filtered resources
- Simple, focused scripts
- Caching external data

### Monitor Resource Usage

```bash
# Check pod resource usage
kubectl top pod -n glua-webhook

# Check limits and requests
kubectl get deployment glua-webhook -n glua-webhook -o yaml | grep -A5 resources
```

## Debugging Tips

### Enable Verbose Logging

Add `--verbose` flag to webhook deployment:

```yaml
spec:
  containers:
  - name: webhook
    args:
    - webhook
    - --verbose
```

### Use `kubectl apply --dry-run`

Test webhook without creating resources:

```bash
# Server-side dry run (runs through webhooks)
kubectl apply -f pod.yaml --dry-run=server -o yaml

# Shows final result after mutations
```

### Test Webhook Manually

Send test AdmissionReview:

```bash
# Create test request
cat > test-request.json <<EOF
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "request": {
    "uid": "test-uid",
    "kind": {"group": "", "version": "v1", "kind": "Pod"},
    "resource": {"group": "", "version": "v1", "resource": "pods"},
    "namespace": "default",
    "operation": "CREATE",
    "object": {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "name": "test",
        "annotations": {"glua.maurice.fr/scripts": "default/test-script"}
      },
      "spec": {
        "containers": [{"name": "nginx", "image": "nginx"}]
      }
    }
  }
}
EOF

# Send to webhook
kubectl run curl --image=curlimages/curl --rm -it --restart=Never -- \
  curl -k -X POST \
  https://glua-webhook.glua-webhook.svc:8443/mutate \
  -H "Content-Type: application/json" \
  -d @test-request.json
```

### Check API Server Logs

If webhook not being called:

```bash
# On control plane node
sudo journalctl -u kube-apiserver | grep webhook
```

### Decode AdmissionReview

If testing with raw AdmissionReview:

```bash
# Extract object from AdmissionReview
cat admission-review.json | jq '.request.object'
```

## Common Error Messages

### "connection refused"

**Cause:** Webhook service not reachable

**Fix:**
```bash
kubectl get svc -n glua-webhook
kubectl get endpoints -n glua-webhook
kubectl logs -n glua-webhook deployment/glua-webhook
```

### "tls: bad certificate"

**Cause:** Certificate doesn't match service name

**Fix:** Regenerate certificates with correct SANs

### "admission webhook denied the request"

**Cause:** Validation script called `error()`

**Fix:** Check script logic or webhook logs for reason

### "timeout waiting for webhook"

**Cause:** Webhook taking too long to respond

**Fix:**
- Check script performance
- Increase webhook timeout in configuration
- Check pod resources (CPU/memory)

## Getting Help

If issues persist:

1. **Check logs:**
   ```bash
   kubectl logs -n glua-webhook deployment/glua-webhook --tail=200 > webhook-logs.txt
   ```

2. **Gather configuration:**
   ```bash
   kubectl get mutatingwebhookconfiguration glua-mutating-webhook -o yaml > webhook-config.yaml
   kubectl get deployment glua-webhook -n glua-webhook -o yaml > deployment.yaml
   ```

3. **Open an issue:**
   - [GitHub Issues](https://github.com/thomas-maurice/glua-webhook/issues)
   - Include logs and configuration
   - Describe expected vs actual behavior

## Next Steps

- [Installation](Installation) - Reinstall if needed
- [Writing Lua Scripts](Writing-Lua-Scripts) - Script debugging
- [Best Practices](Best-Practices) - Avoid common issues
