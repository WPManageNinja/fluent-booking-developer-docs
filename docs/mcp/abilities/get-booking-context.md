---
title: Get booking context
description: "Call this first: it returns who you are, your permissions, the site timezone and current time, calendar and event type ids, filter values and the server rules."
outline: false
---

# `fluent-booking/get-booking-context`

Call this first: it returns who you are, your permissions, the site timezone and current time, calendar and event type ids, filter values and the server rules.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only, idempotent
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `ContextTools::getContext()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/ContextTools.php:119`

## Input schema

This ability takes no parameters.

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/get-booking-context",
    "arguments": {}
  }
}
```
