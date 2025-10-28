# CLI Reference

Complete command-line reference for glua-webhook.

## Commands

### `glua-webhook exec`

Test Lua scripts locally before deploying to Kubernetes.

**Usage:**
```bash
glua-webhook exec --script SCRIPT [--input FILE] [--output FILE] [--verbose]
```

**Flags:**
- `--script, -s`: Path to Lua script file (required)
- `--input, -i`: Path to input JSON file (default: stdin)
- `--output, -o`: Path to output JSON file (default: stdout)
- `--verbose, -v`: Enable verbose logging

**Examples:**

```bash
# Test on existing Pod
kubectl get pod nginx -o json | glua-webhook exec --script myscript.lua

# Test on file
glua-webhook exec --script myscript.lua --input pod.json --output result.json

# Chain scripts
kubectl get pod nginx -o json | \
  glua-webhook exec --script add-labels.lua | \
  glua-webhook exec --script inject-sidecar.lua

# Verbose output
kubectl get pod nginx -o json | glua-webhook exec --script myscript.lua --verbose
```

### `glua-webhook webhook`

Run as Kubernetes admission webhook server.

**Usage:**
```bash
glua-webhook webhook [flags]
```

**Flags:**
- `--port`: HTTPS server port (default: 8443)
- `--cert`: TLS certificate file path (default: /etc/webhook/certs/tls.crt)
- `--key`: TLS private key file path (default: /etc/webhook/certs/tls.key)
- `--kubeconfig`: Path to kubeconfig file (default: "" for in-cluster config)
- `--mutating-path`: Mutating webhook endpoint path (default: /mutate)
- `--validating-path`: Validating webhook endpoint path (default: /validate)

**Examples:**

```bash
# Run with defaults (in-cluster)
glua-webhook webhook

# Run with custom port
glua-webhook webhook --port 9443

# Run locally with kubeconfig
glua-webhook webhook --kubeconfig ~/.kube/config

# Custom TLS certs
glua-webhook webhook --cert /certs/tls.crt --key /certs/tls.key
```

## See Also

- [Quick Start](Quick-Start)
- [Configuration](Configuration)
- [Development Setup](Development-Setup)
