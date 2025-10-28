# Security

Security considerations and best practices for glua-webhook.

## Threat Model

### What Attackers Can Do

If an attacker can create/edit ConfigMaps in a namespace with glua-webhook scripts:

1. **Modify resources**: Inject malicious containers, change images, steal secrets
2. **Exfiltrate data**: HTTP calls to external servers
3. **Denial of service**: Slow/crash webhook with expensive operations

### What Attackers Cannot Do

- Access other namespaces (limited by K8s RBAC)
- Access files outside container
- Execute arbitrary code outside Lua VM

## Security Best Practices

### 1. Restrict ConfigMap RBAC

Only allow trusted users to create/edit script ConfigMaps:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: script-editor
  namespace: prod
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["approved-script1", "approved-script2"]
  verbs: ["get", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: script-editors
  namespace: prod
subjects:
- kind: Group
  name: platform-team
roleRef:
  kind: Role
  name: script-editor
```

### 2. Use Separate Namespaces for Scripts

Store scripts in protected namespace:

```bash
kubectl create namespace glua-scripts
kubectl label namespace glua-scripts protected=true

# Grant webhook access
# Grant limited users edit access to specific ConfigMaps
```

### 3. Audit Script Changes

Enable audit logging for ConfigMap changes:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: RequestResponse
  resources:
  - group: ""
    resources: ["configmaps"]
    namespaces: ["glua-scripts"]
```

### 4. Network Policies

Restrict webhook's network access:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: glua-webhook
  namespace: glua-webhook
spec:
  podSelector:
    matchLabels:
      app: glua-webhook
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 443  # K8s API only
```

### 5. Review Scripts Before Production

Test all scripts locally:

```bash
glua-webhook exec --script new-script.lua --input test-pod.json
```

### 6. Monitor for Suspicious Activity

```bash
# Watch for unexpected HTTP calls
kubectl logs -n glua-webhook deployment/glua-webhook | grep "http"

# Watch for errors
kubectl logs -n glua-webhook deployment/glua-webhook | grep ERROR
```

## Security Checklist

- [ ] ConfigMap RBAC restricts script editing
- [ ] Scripts stored in protected namespace
- [ ] Audit logging enabled for script changes
- [ ] Network policies limit webhook egress
- [ ] Scripts reviewed before production
- [ ] Monitoring alerts configured
- [ ] failurePolicy set appropriately (Ignore for mutation, Fail for validation)

## See Also

- [Configuration](Configuration)
- [Best Practices](Best-Practices)
- [Troubleshooting](Troubleshooting)
