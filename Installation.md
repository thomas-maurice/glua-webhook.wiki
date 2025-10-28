# Installation

This guide walks through installing glua-webhook in your Kubernetes cluster.

## Prerequisites

- Kubernetes 1.20+
- kubectl configured
- Admin access to the cluster (for creating webhook configurations)

## Quick Install (Recommended)

The fastest way to get started:

```bash
# Create namespace
kubectl create namespace glua-webhook

# Apply installation manifest
kubectl apply -f https://github.com/thomas-maurice/glua-webhook/releases/latest/download/install.yaml

# Enable for your namespace
kubectl label namespace default glua.maurice.fr/enabled=true
```

This installs:
- Deployment in glua-webhook namespace
- Service for webhook
- RBAC (ServiceAccount, ClusterRole, ClusterRoleBinding)
- TLS certificates (if cert-manager is installed)
- MutatingWebhookConfiguration
- ValidatingWebhookConfiguration

## Manual Installation

For more control over the installation:

### 1. Clone Repository

```bash
git clone https://github.com/thomas-maurice/glua-webhook
cd glua-webhook
```

### 2. Apply Manifests

```bash
# Create namespace
kubectl apply -f examples/manifests/00-namespace.yaml

# Create example ConfigMaps (optional)
kubectl apply -f examples/manifests/01-configmaps.yaml

# Deploy webhook
kubectl apply -f examples/manifests/02-deployment.yaml

# Create service
kubectl apply -f examples/manifests/03-service.yaml

# Set up RBAC
kubectl apply -f examples/manifests/04-rbac.yaml

# Register webhooks
kubectl apply -f examples/manifests/05-webhooks.yaml
```

### 3. Verify Installation

```bash
# Check deployment
kubectl get deployment -n glua-webhook
kubectl get pods -n glua-webhook

# Check service
kubectl get svc -n glua-webhook

# View logs
kubectl logs -n glua-webhook deployment/glua-webhook -f
```

## TLS Certificates

Kubernetes requires TLS for admission webhooks. Two options:

### Option 1: cert-manager (Recommended)

If you have [cert-manager](https://cert-manager.io/) installed:

```bash
# Install cert-manager (if not already installed)
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Create certificate issuer
kubectl apply -f examples/manifests/cert-manager-issuer.yaml
```

The webhook will automatically get certificates via cert-manager annotations.

### Option 2: Manual Certificates

Generate and install certificates manually:

```bash
# Generate certificates (requires openssl)
./scripts/generate-certs.sh

# Create secret
kubectl create secret tls glua-webhook-certs \
  --cert=certs/tls.crt \
  --key=certs/tls.key \
  -n glua-webhook

# Verify secret
kubectl get secret glua-webhook-certs -n glua-webhook
```

## Enable Webhooks for Namespaces

Webhooks are opt-in per namespace using labels:

```bash
# Enable mutation webhook
kubectl label namespace default glua.maurice.fr/enabled=true

# Enable validation webhook
kubectl label namespace default glua.maurice.fr/validation-enabled=true

# Enable both
kubectl label namespace production \
  glua.maurice.fr/enabled=true \
  glua.maurice.fr/validation-enabled=true
```

## Test Installation

Create a simple test script and Pod:

```bash
# Create test script
kubectl create configmap test-script --from-literal=script.lua='
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["tested"] = "true"
object.metadata.labels["test-time"] = os.date("%Y-%m-%dT%H:%M:%SZ")
' -n default

# Create test Pod
kubectl run test-pod --image=nginx \
  --annotations='glua.maurice.fr/scripts=default/test-script'

# Check labels were added
kubectl get pod test-pod -o jsonpath='{.metadata.labels}' | jq

# Cleanup
kubectl delete pod test-pod
kubectl delete configmap test-script
```

Expected output shows labels `tested: "true"` and `test-time` with timestamp.

## Local Testing with Kind

For local development and testing:

```bash
# Clone repository
git clone https://github.com/thomas-maurice/glua-webhook
cd glua-webhook

# Create Kind cluster
make kind-create

# Build and deploy
make kind-deploy

# Enable for default namespace
kubectl label namespace default glua.maurice.fr/enabled=true

# Watch logs
kubectl logs -n glua-webhook deployment/glua-webhook -f

# Cleanup
make kind-delete
```

## Configuration Options

### Webhook Server Flags

Configure the webhook server with deployment args:

| Flag | Default | Description |
|------|---------|-------------|
| `--port` | `8443` | HTTPS server port |
| `--cert` | `/etc/webhook/certs/tls.crt` | TLS certificate path |
| `--key` | `/etc/webhook/certs/tls.key` | TLS key path |
| `--kubeconfig` | `""` | Kubeconfig path (empty = in-cluster) |
| `--mutating-path` | `/mutate` | Mutating webhook endpoint |
| `--validating-path` | `/validate` | Validating webhook endpoint |

Example deployment snippet:

```yaml
spec:
  containers:
  - name: webhook
    image: glua-webhook:latest
    args:
    - webhook
    - --port=8443
    - --cert=/certs/tls.crt
    - --key=/certs/tls.key
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `TLS_CERT_FILE` | Override TLS certificate path |
| `TLS_KEY_FILE` | Override TLS key path |

## Upgrading

To upgrade to a new version:

```bash
# Pull latest manifests
kubectl apply -f https://github.com/thomas-maurice/glua-webhook/releases/latest/download/install.yaml

# Or with local repository
git pull
kubectl apply -f examples/manifests/
```

**Note:** Existing ConfigMaps with scripts are not affected by upgrades.

## Uninstalling

To completely remove glua-webhook:

```bash
# Remove webhook configurations
kubectl delete mutatingwebhookconfiguration glua-mutating-webhook
kubectl delete validatingwebhookconfiguration glua-validating-webhook

# Remove namespace (includes deployment, service, RBAC)
kubectl delete namespace glua-webhook

# Remove namespace labels
kubectl label namespace default glua.maurice.fr/enabled-
kubectl label namespace default glua.maurice.fr/validation-enabled-
```

## Troubleshooting Installation

### Webhook Pods Not Starting

```bash
# Check pod status
kubectl get pods -n glua-webhook

# View pod logs
kubectl logs -n glua-webhook deployment/glua-webhook

# Describe pod for events
kubectl describe pod -n glua-webhook
```

Common issues:
- Image pull errors: Check image name and registry access
- TLS certificate missing: Ensure secret `glua-webhook-certs` exists
- RBAC issues: Verify ServiceAccount and ClusterRole are created

### Webhook Not Receiving Requests

```bash
# Check webhook configuration
kubectl get mutatingwebhookconfiguration glua-mutating-webhook -o yaml
kubectl get validatingwebhookconfiguration glua-validating-webhook -o yaml

# Verify service
kubectl get svc -n glua-webhook
kubectl get endpoints -n glua-webhook

# Check namespace labels
kubectl get namespace default -o jsonpath='{.metadata.labels}'
```

### TLS Certificate Issues

```bash
# Verify certificate secret exists
kubectl get secret glua-webhook-certs -n glua-webhook

# Check certificate validity
kubectl get secret glua-webhook-certs -n glua-webhook \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout

# Check certificate SANs match service
kubectl get secret glua-webhook-certs -n glua-webhook \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout | grep DNS
```

Expected SANs:
- `glua-webhook.glua-webhook.svc`
- `glua-webhook.glua-webhook.svc.cluster.local`

## Next Steps

- [Quick Start Guide](Quick-Start) - Create your first script
- [Writing Lua Scripts](Writing-Lua-Scripts) - Learn to manipulate Kubernetes resources
- [Script Examples](Script-Examples) - Real, tested examples
