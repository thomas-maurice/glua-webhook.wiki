# Annotations Reference

Complete reference for glua-webhook annotations and labels.

## Resource Annotations

Annotations on Kubernetes resources control which scripts execute.

### `glua.maurice.fr/scripts`

**Purpose**: Specify which Lua scripts to execute on this resource

**Format**: Comma-separated list of `namespace/configmap-name` references

**Example:**
```yaml
metadata:
  annotations:
    glua.maurice.fr/scripts: "default/add-labels,security/enforce-policies"
```

**Multiple Scripts:**
Scripts execute in alphabetical order by full reference name.

**Disable Scripts:**
Use empty value to disable all scripts (including namespace defaults):
```yaml
metadata:
  annotations:
    glua.maurice.fr/scripts: ""
```

## Namespace Labels

Labels on namespaces control webhook behavior.

### `glua.maurice.fr/enabled`

**Purpose**: Enable mutation webhook for namespace

**Values**: `"true"` or `"false"`

**Example:**
```bash
kubectl label namespace prod glua.maurice.fr/enabled=true
```

### `glua.maurice.fr/validation-enabled`

**Purpose**: Enable validation webhook for namespace

**Values**: `"true"` or `"false"`

**Example:**
```bash
kubectl label namespace prod glua.maurice.fr/validation-enabled=true
```

### `glua.maurice.fr/default-scripts`

**Purpose**: Apply scripts to ALL resources in namespace (unless resource has own annotation)

**Format**: Comma-separated ConfigMap references

**Example:**
```bash
kubectl label namespace prod glua.maurice.fr/default-scripts=prod/defaults,prod/security
```

**Behavior:**
- If resource has `glua.maurice.fr/scripts` annotation: ONLY those scripts run
- If resource has NO annotation: default-scripts run
- If resource has EMPTY annotation (`""`): NO scripts run

## See Also

- [Configuration](Configuration)
- [Quick Start](Quick-Start)
- [Writing Lua Scripts](Writing-Lua-Scripts)
