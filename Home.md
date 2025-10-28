# glua-webhook Wiki

Welcome to the glua-webhook documentation wiki!

## 30-Second Quick Start

Want to automatically modify Pods? Here's how:

```bash
# 1. Create a Lua script in a ConfigMap
kubectl create configmap add-label --from-literal=script.lua='
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["my-label"] = "my-value"
'

# 2. Create a Pod that references it
kubectl run test --image=nginx --annotations='glua.maurice.fr/scripts=default/add-label'

# 3. Check it worked
kubectl get pod test -o jsonpath='{.metadata.labels.my-label}'
# Output: my-value
```

**That's it!** Change the ConfigMap to change the policy - no redeployment needed.

**Common modifications:**
- Add labels: `object.metadata.labels["key"] = "value"`
- Add annotations: `object.metadata.annotations["key"] = "value"`  
- Add sidecar: `table.insert(object.spec.containers, {name="sidecar", image="my-image"})`
- Set resources: `object.spec.containers[1].resources.requests.memory = "128Mi"`

---

## What is glua-webhook?

glua-webhook is a Kubernetes admission webhook that executes Lua scripts stored in ConfigMaps to mutate and validate Kubernetes resources. Change policies by editing ConfigMaps - no recompilation or redeployment needed.

## Quick Links

### Getting Started
- **[Installation](Installation)** - Deploy glua-webhook to your cluster
- **[Quick Start Guide](Quick-Start)** - Get running in 5 minutes
- **[Configuration](Configuration)** - Annotations, labels, and flags

### Writing Scripts
- **[Writing Lua Scripts](Writing-Lua-Scripts)** - Complete guide to manipulating Kubernetes resources
- **[Script Examples](Script-Examples)** - Real, tested examples with explanations
- **[Available Modules](Available-Modules)** - json, yaml, http, log, hash, time, and more
- **[Best Practices](Best-Practices)** - Patterns and anti-patterns

### Use Cases
- **[Sidecar Injection](Sidecar-Injection)** - Automatically inject logging, monitoring, or security containers
- **[Policy Enforcement](Policy-Enforcement)** - Validate resources meet organizational standards
- **[Default Values](Default-Values)** - Set sensible defaults for resource requests/limits
- **[Label Propagation](Label-Propagation)** - Copy and transform labels between resources

### Reference
- **[Annotations Reference](Annotations-Reference)** - Complete annotation documentation
- **[API Reference](API-Reference)** - Webhook API and object structure
- **[CLI Reference](CLI-Reference)** - glua-webhook command-line interface

### Operations
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Performance](Performance)** - Optimization tips and benchmarks
- **[Security](Security)** - Security considerations and best practices

### Development
- **[Contributing](Contributing)** - How to contribute to glua-webhook
- **[Development Setup](Development-Setup)** - Using Nix flake, direnv, and local testing
- **[Architecture](Architecture)** - How glua-webhook works internally

## Key Features

- **ConfigMap-Based Policies** - Scripts live in ConfigMaps, edit to update policies instantly
- **Sequential Execution** - Chain multiple scripts together
- **Mutation & Validation** - Both MutatingAdmissionWebhook and ValidatingAdmissionWebhook support
- **Full Lua Power** - Access to json, yaml, http, time, hash, log, and more modules
- **Local Testing** - Test scripts with `glua-webhook exec` before deploying
- **Isolated VMs** - Each script runs in its own gopher-lua VM

## Complete Example

**Create a policy:**
```bash
kubectl create configmap add-labels --from-literal=script.lua='
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["processed-by"] = "glua-webhook"
object.metadata.labels["processed-at"] = os.date("%Y-%m-%dT%H:%M:%SZ")
'
```

**Use it:**
```bash
kubectl run nginx --image=nginx \
  --annotations='glua.maurice.fr/scripts=default/add-labels'
```

**Result:** Pod automatically gets labels without modifying the deployment!

## Community

- **Issues:** [GitHub Issues](https://github.com/thomas-maurice/glua-webhook/issues)
- **Discussions:** [GitHub Discussions](https://github.com/thomas-maurice/glua-webhook/discussions)
- **Repository:** [GitHub Repository](https://github.com/thomas-maurice/glua-webhook)

## Related Projects

- [glua](https://github.com/thomas-maurice/glua) - Kubernetes-aware Lua library
- [gopher-lua](https://github.com/yuin/gopher-lua) - Pure Go Lua VM
