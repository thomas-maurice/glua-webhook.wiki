# Available Modules

glua-webhook scripts have access to powerful Lua modules provided by the [glua library](https://github.com/thomas-maurice/glua). These modules enable JSON/YAML parsing, HTTP requests, logging, hashing, time operations, and more.

## Quick Reference

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| [json](#json-module) | JSON parsing and serialization | `parse()`, `stringify()` |
| [yaml](#yaml-module) | YAML parsing and serialization | `parse()`, `stringify()` |
| [http](#http-module) | HTTP requests | `get()`, `post()`, `put()`, `delete()` |
| [log](#log-module) | Structured logging | `info()`, `warn()`, `error()`, `debug()` |
| [hash](#hash-module) | Cryptographic hashing | `sha256()`, `md5()`, `hmac_sha256()` |
| [time](#time-module) | Time operations | `now()`, `parse()`, `format()`, `add()` |
| [template](#template-module) | Go templates | `render()` |
| [base64](#base64-module) | Base64 encoding/decoding | `encode()`, `decode()` |
| [hex](#hex-module) | Hex encoding/decoding | `encode()`, `decode()` |
| [spew](#spew-module) | Pretty-printing for debugging | `dump()`, `sdump()` |

## json Module

Parse and stringify JSON data.

### Usage

```lua
local json = require("json")
```

### Functions

#### `json.parse(jsonstr)`

Parse JSON string into Lua table.

**Parameters:**
- `jsonstr` (string): JSON string to parse

**Returns:**
- `table`: Parsed data as Lua table, or `nil` on error
- `string|nil`: Error message if parsing failed

**Example:**

```lua
local json = require("json")

-- Parse JSON
local data, err = json.parse('{"name":"John","age":30}')
if err then
    error("JSON parse error: " .. err)
end

print(data.name)  -- "John"
print(data.age)   -- 30

-- Parse annotation JSON
if object.metadata.annotations then
    local config, err = json.parse(object.metadata.annotations["app.config"])
    if not err then
        object.metadata.labels["app-version"] = config.version
    end
end
```

#### `json.stringify(tbl)`

Convert Lua table to JSON string.

**Parameters:**
- `tbl` (table): Lua table to convert

**Returns:**
- `string`: JSON string, or `nil` on error
- `string|nil`: Error message if conversion failed

**Example:**

```lua
local json = require("json")

-- Stringify table
local str, err = json.stringify({name="Jane", age=25})
if err then
    error("JSON stringify error: " .. err)
end

print(str)  -- '{"age":25,"name":"Jane"}'

-- Store config in annotation
local config = {version = "1.2.3", feature_flags = {debug = true}}
local encoded, err = json.stringify(config)
if not err then
    object.metadata.annotations = object.metadata.annotations or {}
    object.metadata.annotations["app.config"] = encoded
end
```

## yaml Module

Parse and stringify YAML data.

### Usage

```lua
local yaml = require("yaml")
```

### Functions

#### `yaml.parse(yamlstr)`

Parse YAML string into Lua table.

**Parameters:**
- `yamlstr` (string): YAML string to parse

**Returns:**
- `table`: Parsed data as Lua table, or `nil` on error
- `string|nil`: Error message if parsing failed

**Example:**

```lua
local yaml = require("yaml")

local data, err = yaml.parse([[
name: John
age: 30
hobbies:
  - reading
  - coding
]])

if not err then
    print(data.name)  -- "John"
    print(data.hobbies[1])  -- "reading"
end
```

#### `yaml.stringify(tbl)`

Convert Lua table to YAML string.

**Parameters:**
- `tbl` (table): Lua table to convert

**Returns:**
- `string`: YAML string, or `nil` on error
- `string|nil`: Error message if conversion failed

**Example:**

```lua
local yaml = require("yaml")

local str, err = yaml.stringify({name="Jane", age=25})
print(str)
-- Output:
-- age: 25
-- name: Jane
```

## http Module

Make HTTP requests from Lua scripts.

### Usage

```lua
local http = require("http")
```

### Functions

#### `http.get(url, headers)`

Perform HTTP GET request.

**Parameters:**
- `url` (string): URL to request
- `headers` (table, optional): Headers table `{["Header-Name"] = "value"}`

**Returns:**
- `table`: Response table with `status`, `body`, `headers`, or `nil` on error
- `string|nil`: Error message if request failed

**Example:**

```lua
local http = require("http")

-- Simple GET
local resp, err = http.get("https://api.example.com/data")
if err then
    error("HTTP GET failed: " .. err)
end

print("Status:", resp.status)  -- 200
print("Body:", resp.body)      -- response body

-- GET with headers
local resp, err = http.get("https://api.example.com/data", {
    ["Authorization"] = "Bearer token123",
    ["Accept"] = "application/json"
})

-- Fetch approved image tag from registry
local resp, err = http.get("https://registry.internal/api/approved-tags")
if not err and resp.status == 200 then
    local json = require("json")
    local data, _ = json.parse(resp.body)
    if data then
        object.spec.containers[1].image = "myapp:" .. data.tag
    end
end
```

#### `http.post(url, body, headers)`

Perform HTTP POST request.

**Parameters:**
- `url` (string): URL to request
- `body` (string): Request body
- `headers` (table, optional): Headers table

**Returns:**
- `table`: Response table, or `nil` on error
- `string|nil`: Error message

**Example:**

```lua
local http = require("http")
local json = require("json")

-- POST JSON data
local payload = {key = "value", count = 42}
local body, _ = json.stringify(payload)

local resp, err = http.post(
    "https://api.example.com/data",
    body,
    {["Content-Type"] = "application/json"}
)

if not err then
    print("Created:", resp.status == 201)
end
```

#### `http.put(url, body, headers)`

Perform HTTP PUT request.

**Parameters:**
- `url` (string): URL to request
- `body` (string): Request body
- `headers` (table, optional): Headers table

**Returns:**
- `table`: Response table, or `nil` on error
- `string|nil`: Error message

#### `http.delete(url, headers)`

Perform HTTP DELETE request.

**Parameters:**
- `url` (string): URL to request
- `headers` (table, optional): Headers table

**Returns:**
- `table`: Response table, or `nil` on error
- `string|nil`: Error message

#### `http.request(method, url, body, headers)`

Generic HTTP request with custom method.

**Parameters:**
- `method` (string): HTTP method (GET, POST, PUT, DELETE, PATCH, etc.)
- `url` (string): URL to request
- `body` (string, optional): Request body
- `headers` (table, optional): Headers table

**Returns:**
- `table`: Response table, or `nil` on error
- `string|nil`: Error message

**Example:**

```lua
local resp, err = http.request("PATCH", "https://api.example.com/resource/123",
    '{"status":"active"}',
    {["Content-Type"] = "application/json"}
)
```

### Response Table Structure

```lua
{
    status = 200,            -- HTTP status code
    body = "response text",  -- Response body as string
    headers = {              -- Response headers
        ["Content-Type"] = "application/json",
        ["Content-Length"] = "1234"
    }
}
```

## log Module

Structured logging for debugging and monitoring.

### Usage

```lua
local log = require("log")
```

### Functions

#### `log.info(msg, ...)`

Log info-level message.

**Parameters:**
- `msg` (string): Log message
- `...` (any): Optional key-value pairs or table

**Example:**

```lua
local log = require("log")

log.info("Processing Pod", "name", object.metadata.name, "namespace", object.metadata.namespace)
log.info("Server started", "port", 8080, "mode", "production")

-- With table
log.info("User action", {user = "john", action = "login", ip = "1.2.3.4"})
```

#### `log.warn(msg, ...)`

Log warning-level message.

**Example:**

```lua
log.warn("Resource limit not set", "container", container.name)
```

#### `log.error(msg, ...)`

Log error-level message.

**Example:**

```lua
log.error("Failed to parse config", "error", err, "config_key", "app.config")
```

#### `log.debug(msg, ...)`

Log debug-level message.

**Example:**

```lua
log.debug("Field value", "spec.replicas", object.spec.replicas)
```

### Logging Patterns

```lua
local log = require("log")

-- String key-value pairs
log.info("Pod created", "name", object.metadata.name, "uid", object.metadata.uid)

-- Flatten table (top-level keys only)
log.info("Pod created", {name = object.metadata.name, uid = object.metadata.uid})

-- JSON-encode nested table
log.info("Pod created", "metadata", object.metadata)  -- nested table becomes JSON
```

## hash Module

Cryptographic hashing functions.

### Usage

```lua
local hash = require("hash")
```

### Functions

#### `hash.md5(str)`

Compute MD5 hash (hex-encoded).

**Parameters:**
- `str` (string): String to hash

**Returns:**
- `string`: Hex-encoded MD5 hash

**Example:**

```lua
local hash = require("hash")

local h = hash.md5("hello world")
print(h)  -- "5eb63bbbe01eeed093cb22bb8f5acdc3"

-- Generate pod hash for label
local pod_hash = hash.md5(object.metadata.name .. object.metadata.namespace)
object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["pod-hash"] = pod_hash:sub(1, 8)
```

#### `hash.sha1(str)`

Compute SHA1 hash (hex-encoded).

**Returns:**
- `string`: Hex-encoded SHA1 hash

#### `hash.sha256(str)`

Compute SHA256 hash (hex-encoded).

**Parameters:**
- `str` (string): String to hash

**Returns:**
- `string`: Hex-encoded SHA256 hash

**Example:**

```lua
local hash = require("hash")

local h = hash.sha256("hello world")
print(h)  -- "b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9"

-- Add content hash to annotation
local config_hash = hash.sha256(object.metadata.annotations["config"] or "")
object.metadata.annotations["config-hash"] = config_hash:sub(1, 16)
```

#### `hash.sha512(str)`

Compute SHA512 hash (hex-encoded).

**Returns:**
- `string`: Hex-encoded SHA512 hash

#### `hash.hmac_sha256(message, key)`

Compute HMAC-SHA256 (hex-encoded).

**Parameters:**
- `message` (string): Message to authenticate
- `key` (string): Secret key

**Returns:**
- `string`: Hex-encoded HMAC-SHA256

**Example:**

```lua
local hash = require("hash")

local hmac = hash.hmac_sha256("message", "secret_key")
print(hmac)

-- Sign configuration
local signature = hash.hmac_sha256(object.metadata.annotations["config"], "webhook-secret")
object.metadata.annotations["config-signature"] = signature
```

## time Module

Time parsing, formatting, and manipulation.

### Usage

```lua
local time = require("time")
```

### Functions

#### `time.now()`

Get current Unix timestamp.

**Returns:**
- `number`: Current Unix timestamp (seconds since epoch)

**Example:**

```lua
local time = require("time")

local now = time.now()
print(now)  -- 1710512400

object.metadata.annotations = object.metadata.annotations or {}
object.metadata.annotations["processed-at"] = tostring(now)
```

#### `time.parse(timestr, layout)`

Parse time string using Go time format layout.

**Parameters:**
- `timestr` (string): Time string to parse
- `layout` (string): Go time layout (e.g., `"2006-01-02 15:04:05"`)

**Returns:**
- `number`: Unix timestamp, or `nil` on error
- `string|nil`: Error message

**Go Time Layout Reference:**
- Year: `2006`
- Month: `01` (zero-padded), `1` (no padding), `Jan` (short name)
- Day: `02` (zero-padded), `2` (no padding)
- Hour: `15` (24-hour), `03` (12-hour)
- Minute: `04`
- Second: `05`
- Timezone: `MST`, `Z07:00`, `Z0700`

**Example:**

```lua
local time = require("time")

local ts, err = time.parse("2024-03-15 14:30:00", "2006-01-02 15:04:05")
if not err then
    print("Timestamp:", ts)
end

-- Parse custom format
local ts, err = time.parse("15/03/2024", "02/01/2006")
```

#### `time.parse_rfc3339(timestr)`

Parse RFC3339 time string (common in Kubernetes).

**Parameters:**
- `timestr` (string): RFC3339 time string (e.g., `"2024-03-15T14:30:00Z"`)

**Returns:**
- `number`: Unix timestamp, or `nil` on error
- `string|nil`: Error message

**Example:**

```lua
local time = require("time")

-- Parse Kubernetes timestamp
if object.metadata.creationTimestamp then
    local created, err = time.parse_rfc3339(object.metadata.creationTimestamp)
    if not err then
        local now = time.now()
        local age = now - created
        print("Pod is " .. age .. " seconds old")
    end
end
```

#### `time.format(timestamp, layout)`

Format Unix timestamp using Go time layout.

**Parameters:**
- `timestamp` (number): Unix timestamp
- `layout` (string): Go time layout

**Returns:**
- `string`: Formatted time string

**Example:**

```lua
local time = require("time")

local formatted = time.format(time.now(), "2006-01-02 15:04:05")
print(formatted)  -- "2024-10-28 23:00:00"

-- Add formatted timestamp label
local now = time.now()
local label = time.format(now, "2006-01-02")
object.metadata.labels["created-date"] = label
```

#### `time.add(timestamp, seconds)`

Add seconds to timestamp.

**Parameters:**
- `timestamp` (number): Unix timestamp
- `seconds` (number): Seconds to add (can be negative)

**Returns:**
- `number`: New Unix timestamp

**Example:**

```lua
local time = require("time")

local now = time.now()
local tomorrow = time.add(now, 86400)       -- +24 hours
local yesterday = time.add(now, -86400)     -- -24 hours
local next_week = time.add(now, 7 * 86400)  -- +7 days
```

#### `time.diff(time1, time2)`

Calculate difference between two timestamps.

**Parameters:**
- `time1` (number): First timestamp
- `time2` (number): Second timestamp

**Returns:**
- `number`: Difference in seconds (time1 - time2)

**Example:**

```lua
local time = require("time")

local created, _ = time.parse_rfc3339(object.metadata.creationTimestamp)
local now = time.now()
local age = time.diff(now, created)

if age > 3600 then
    object.metadata.labels["age"] = "old"
else
    object.metadata.labels["age"] = "new"
end
```

#### `time.sleep(seconds)`

Pause execution (use sparingly in webhooks!).

**Parameters:**
- `seconds` (number): Seconds to sleep

**Example:**

```lua
print("Waiting...")
time.sleep(2)
print("Done")
```

## base64 Module

Base64 encoding and decoding.

### Usage

```lua
local base64 = require("base64")
```

### Functions

#### `base64.encode(str)`

Encode string to base64.

**Example:**

```lua
local base64 = require("base64")

local encoded = base64.encode("hello world")
print(encoded)  -- "aGVsbG8gd29ybGQ="
```

#### `base64.decode(str)`

Decode base64 string.

**Example:**

```lua
local decoded, err = base64.decode("aGVsbG8gd29ybGQ=")
if not err then
    print(decoded)  -- "hello world"
end
```

## hex Module

Hexadecimal encoding and decoding.

### Usage

```lua
local hex = require("hex")
```

### Functions

#### `hex.encode(str)`

Encode string to hexadecimal.

#### `hex.decode(str)`

Decode hexadecimal string.

## template Module

Render Go templates with data.

### Usage

```lua
local template = require("template")
```

### Functions

#### `template.render(tmpl, data)`

Render Go template with data.

**Parameters:**
- `tmpl` (string): Go template string
- `data` (table): Data to render with

**Returns:**
- `string`: Rendered template, or `nil` on error
- `string|nil`: Error message

**Example:**

```lua
local template = require("template")

local tmpl = "Hello {{.Name}}, you are {{.Age}} years old"
local data = {Name = "John", Age = 30}
local result, err = template.render(tmpl, data)

if not err then
    print(result)  -- "Hello John, you are 30 years old"
end
```

## spew Module

Pretty-print Lua values for debugging.

### Usage

```lua
local spew = require("spew")
```

### Functions

#### `spew.dump(value)`

Print value to stdout with detailed formatting.

**Example:**

```lua
local spew = require("spew")

spew.dump(object.metadata)  -- Pretty-prints metadata table
spew.dump(object.spec.containers)  -- Pretty-prints containers array
```

#### `spew.sdump(value)`

Return formatted string representation.

**Example:**

```lua
local str = spew.sdump(object.metadata)
print(str)
```

## Complete Example

Here's a script using multiple modules:

```lua
local json = require("json")
local http = require("http")
local hash = require("hash")
local time = require("time")
local log = require("log")

-- Only process Pods
if object.kind ~= "Pod" then return end

log.info("Processing Pod", "name", object.metadata.name)

-- Add processing timestamp
local now = time.now()
local timestamp = time.format(now, "2006-01-02T15:04:05Z")

object.metadata.labels = object.metadata.labels or {}
object.metadata.labels["processed-at"] = timestamp

-- Add content hash
local content = json.stringify(object.spec)
if not content then
    log.error("Failed to stringify spec")
    return
end

local spec_hash = hash.sha256(content)
object.metadata.labels["spec-hash"] = spec_hash:sub(1, 8)

-- Fetch approved version from API
local resp, err = http.get("https://registry.internal/api/approved-tags", {
    ["Authorization"] = "Bearer webhook-token"
})

if not err and resp.status == 200 then
    local data, parse_err = json.parse(resp.body)
    if not parse_err and data.version then
        log.info("Using approved version", "version", data.version)
        object.spec.containers[1].image = "myapp:" .. data.version
    else
        log.warn("Failed to parse approved version")
    end
else
    log.error("Failed to fetch approved version", "error", err or "HTTP " .. tostring(resp.status))
end

log.info("Pod processing complete")
```

## Module Loading

Modules are automatically available to all scripts. No installation needed:

```lua
local json = require("json")
local yaml = require("yaml")
local http = require("http")
local log = require("log")
local hash = require("hash")
local time = require("time")
local template = require("template")
local base64 = require("base64")
local hex = require("hex")
local spew = require("spew")
```

## See Also

- [Writing Lua Scripts](Writing-Lua-Scripts) - Complete scripting guide
- [Script Examples](Script-Examples) - Real examples using these modules
- [Best Practices](Best-Practices) - Patterns and anti-patterns
- [glua library documentation](https://github.com/thomas-maurice/glua) - Upstream module docs
