# Configuration Reference

Complete guide to configuring glua-webhook through annotations, labels, and flags.

## Resource Annotations

Annotations control which scripts execute on individual Kubernetes resources.

### `glua.maurice.fr/scripts`

**Purpose**: Specify which Lua scripts to execute on this resource
**Value**: Comma-separated list of ConfigMap references in format `namespace/configmap-name`
**Applies to**: Any Kubernetes resource (Pod, Deployment, Service, etc.)

**Examples:**

```yaml
# Single script
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  annotations:
    glua.maurice.fr/scripts: "default/add-labels"
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

```yaml
# Multiple scripts (executed in alphabetical order)
apiVersion: v1
kind: Pod
metadata:
  name: app
  annotations:
    glua.maurice.fr/scripts: "default/inject-sidecar,kube-system/add-monitoring,default/set-defaults"
spec:
  containers:
  - name: app
    image: myapp:latest
```

```yaml
# Cross-namespace scripts
apiVersion: v1
kind: Service
metadata:
  name: frontend
  annotations:
    glua.maurice.fr/scripts: "platform/service-defaults,monitoring/add-metrics-port"
spec:
  selector:
    app: frontend
  ports:
  - port: 80
```

**Script Execution Order:**
Scripts execute in **alphabetical order** by full reference name:
```
default/add-monitoring
default/inject-sidecar
kube-system/set-defaults
platform/add-labels
```

## Namespace Labels

Labels on namespaces control whether glua-webhook processes resources in that namespace.

### `glua.maurice.fr/enabled`

**Purpose**: Enable mutation webhook for this namespace
**Value**: `"true"` or `"false"`
**Default**: `false` (disabled)

**Enable mutation webhook:**
```bash
kubectl label namespace production glua.maurice.fr/enabled=true
```

**Disable mutation webhook:**
```bash
kubectl label namespace production glua.maurice.fr/enabled=false
# or
kubectl label namespace production glua.maurice.fr/enabled-
```

### `glua.maurice.fr/validation-enabled`

**Purpose**: Enable validation webhook for this namespace
**Value**: `"true"` or `"false"`
**Default**: `false` (disabled)

**Enable validation webhook:**
```bash
kubectl label namespace production glua.maurice.fr/validation-enabled=true
```

**Both mutation and validation:**
```bash
kubectl label namespace production \
  glua.maurice.fr/enabled=true \
  glua.maurice.fr/validation-enabled=true
```

### `glua.maurice.fr/default-scripts`

**Purpose**: Apply scripts to ALL resources in namespace (unless resource has own annotation)
**Value**: Comma-separated ConfigMap references
**Default**: none

**Apply scripts to all resources in namespace:**
```bash
kubectl label namespace production \
  glua.maurice.fr/enabled=true \
  glua.maurice.fr/default-scripts=default/add-labels,default/set-defaults
```

**Behavior:**
- If resource has `glua.maurice.fr/scripts` annotation, ONLY those scripts run (default ignored)
- If resource has NO annotation, default-scripts run
- Empty annotation (`glua.maurice.fr/scripts: ""`) disables all scripts for that resource

**Example:**

```bash
# Set default scripts for namespace
kubectl label namespace prod glua.maurice.fr/default-scripts=prod/defaults

# This Pod gets prod/defaults (no annotation)
kubectl run app1 --image=nginx

# This Pod gets only prod/custom (overrides default)
kubectl run app2 --image=nginx --annotations='glua.maurice.fr/scripts=prod/custom'

# This Pod gets NO scripts (empty annotation disables)
kubectl run app3 --image=nginx --annotations='glua.maurice.fr/scripts='
```

## Webhook Server Flags

Command-line flags for the `glua-webhook webhook` command.

### `--port`

**Purpose**: HTTPS server port
**Default**: `8443`
**Type**: `int`

```bash
glua-webhook webhook --port 9443
```

### `--cert`

**Purpose**: Path to TLS certificate file
**Default**: `/etc/webhook/certs/tls.crt`
**Type**: `string`

```bash
glua-webhook webhook --cert /path/to/tls.crt
```

### `--key`

**Purpose**: Path to TLS private key file
**Default**: `/etc/webhook/certs/tls.key`
**Type**: `string`

```bash
glua-webhook webhook --key /path/to/tls.key
```

### `--kubeconfig`

**Purpose**: Path to kubeconfig file for accessing Kubernetes API
**Default**: `""` (empty = in-cluster config)
**Type**: `string`

```bash
# Use in-cluster config (inside Pod)
glua-webhook webhook

# Use local kubeconfig (development)
glua-webhook webhook --kubeconfig ~/.kube/config
```

### `--mutating-path`

**Purpose**: HTTP path for mutating webhook endpoint
**Default**: `/mutate`
**Type**: `string`

```bash
glua-webhook webhook --mutating-path /api/mutate
```

### `--validating-path`

**Purpose**: HTTP path for validating webhook endpoint
**Default**: `/validate`
**Type**: `string`

```bash
glua-webhook webhook --validating-path /api/validate
```

### Complete Example

```bash
glua-webhook webhook \
  --port 9443 \
  --cert /certs/tls.crt \
  --key /certs/tls.key \
  --kubeconfig ~/.kube/config \
  --mutating-path /mutate \
  --validating-path /validate
```

## ConfigMap Format

Scripts are stored in ConfigMaps with key `script.lua`.

### Basic ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: add-labels
  namespace: default
data:
  script.lua: |
    object.metadata = object.metadata or {}
    object.metadata.labels = object.metadata.labels or {}
    object.metadata.labels["env"] = "production"
```

### Multiple Scripts in One ConfigMap (NOT SUPPORTED)

glua-webhook only reads `script.lua` key. For multiple scripts, create multiple ConfigMaps:

```bash
# WRONG - only script.lua is read
kubectl create configmap scripts \
  --from-literal=script1.lua='...' \
  --from-literal=script2.lua='...'

# CORRECT - separate ConfigMaps
kubectl create configmap script1 --from-literal=script.lua='...'
kubectl create configmap script2 --from-literal=script.lua='...'
```

### Creating ConfigMaps

**From literal:**
```bash
kubectl create configmap my-script \
  --from-literal=script.lua='
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["foo"] = "bar"
'
```

**From file:**
```bash
kubectl create configmap my-script --from-file=script.lua=myscript.lua
```

**From YAML:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-script
  namespace: default
data:
  script.lua: |
    local log = require("log")

    if object.kind ~= "Pod" then return end

    log.info("Processing " .. object.metadata.name)

    object.metadata.labels = object.metadata.labels or {}
    object.metadata.labels["processed"] = "true"
```

## Webhook Configuration

The MutatingWebhookConfiguration and ValidatingWebhookConfiguration define webhook behavior.

### MutatingWebhookConfiguration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: glua-webhook-mutating
webhooks:
- name: mutate.glua.maurice.fr
  clientConfig:
    service:
      name: glua-webhook
      namespace: glua-webhook
      path: /mutate
    caBundle: LS0tLS... # base64-encoded CA cert
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["*"]
    apiVersions: ["*"]
    resources: ["*"]
  namespaceSelector:
    matchLabels:
      glua.maurice.fr/enabled: "true"
  failurePolicy: Ignore  # Or "Fail" for critical webhooks
  admissionReviewVersions: ["v1"]
  sideEffects: None
  timeoutSeconds: 10
```

### ValidatingWebhookConfiguration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: glua-webhook-validating
webhooks:
- name: validate.glua.maurice.fr
  clientConfig:
    service:
      name: glua-webhook
      namespace: glua-webhook
      path: /validate
    caBundle: LS0tLS...
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["*"]
    apiVersions: ["*"]
    resources: ["*"]
  namespaceSelector:
    matchLabels:
      glua.maurice.fr/validation-enabled: "true"
  failurePolicy: Fail  # Validation typically fails closed
  admissionReviewVersions: ["v1"]
  sideEffects: None
  timeoutSeconds: 10
```

### Key Fields

**`failurePolicy`:**
- `Ignore`: If webhook fails/times out, allow the request anyway (default for mutation)
- `Fail`: If webhook fails/times out, reject the request (recommended for validation)

**`timeoutSeconds`:**
- Default: `10` seconds
- Maximum: `30` seconds
- If script takes longer, webhook times out

**`namespaceSelector`:**
- `matchLabels`: Only process namespaces with these labels
- Controls which namespaces webhook applies to

**`rules`:**
- `operations`: Which operations to intercept (CREATE, UPDATE, DELETE)
- `apiGroups`: Which API groups (`["*"]` = all)
- `apiVersions`: Which API versions (`["*"]` = all)
- `resources`: Which resource types (`["*"]` = all)

## Environment Variables

glua-webhook reads these environment variables:

### `KUBECONFIG`

Path to kubeconfig file (overridden by `--kubeconfig` flag).

```bash
export KUBECONFIG=/path/to/kubeconfig
glua-webhook webhook
```

### Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: glua-webhook
  namespace: glua-webhook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: glua-webhook
  template:
    metadata:
      labels:
        app: glua-webhook
    spec:
      serviceAccountName: glua-webhook
      containers:
      - name: webhook
        image: ghcr.io/thomas-maurice/glua-webhook:latest
        command:
        - /glua-webhook
        - webhook
        - --port=8443
        - --cert=/etc/webhook/certs/tls.crt
        - --key=/etc/webhook/certs/tls.key
        ports:
        - containerPort: 8443
          name: webhook
        volumeMounts:
        - name: certs
          mountPath: /etc/webhook/certs
          readOnly: true
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8443
            scheme: HTTPS
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8443
            scheme: HTTPS
          initialDelaySeconds: 5
          periodSeconds: 5
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
      volumes:
      - name: certs
        secret:
          secretName: glua-webhook-certs
```

## Configuration Best Practices

1. **Use namespace labels for broad policies**
   - `default-scripts` for org-wide defaults
   - Resource annotations for specific overrides

2. **Set appropriate failurePolicy**
   - Mutation: `Ignore` (fail open)
   - Validation: `Fail` (fail closed)

3. **Keep timeoutSeconds reasonable**
   - 10s usually sufficient
   - Avoid expensive operations in scripts

4. **Use RBAC to restrict ConfigMap access**
   - Only allow trusted users to create/edit script ConfigMaps
   - Scripts run with webhook's service account permissions

5. **Test scripts locally first**
   - Use `glua-webhook exec` before deploying
   - Verify behavior on sample resources

## See Also

- [Quick Start](Quick-Start) - Get up and running
- [Annotations Reference](Annotations-Reference) - Complete annotation docs
- [Security](Security) - Security considerations
- [Troubleshooting](Troubleshooting) - Common issues
