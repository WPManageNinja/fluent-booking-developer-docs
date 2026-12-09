---
title: Get payments
description: List booking orders with their totals and status, or return one order in full with its transactions by order_id. Amounts are decimals in major units beside currency. One order als…
outline: false
---

# `fluent-booking/get-payments`

List booking orders with their totals and status, or return one order in full with its transactions by order_id. Amounts are decimals in major units beside currency. One order also returns its booking and up to 50 transactions. Read only: no refunds here.

## Ability

- **Kind:** Tool
- **Toolset:** `payments`
- **Edition:** <span class="pro-badge">PRO</span>
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `PaymentTools::getPayments()`
- **Source:** `fluent-booking-pro/app/Modules/MCP/PaymentTools.php:59`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `order_id` | `integer` | No | Return this one order in full instead of the list. |
| `booking_id` | `integer` | No | Orders belonging to one booking. |
| `status` | `array<string>` | No | Filter by order status, e.g. paid, draft, refunded. |
| `payment_method` | `string` | No | e.g. stripe, paypal, offline. |
| `from` | `string` | No | Orders created on or after this day, YYYY-MM-DD, a day in timezone. |
| `to` | `string` | No | Orders created on or before this day, YYYY-MM-DD. |
| `timezone` | `string` | No | IANA timezone for from, to and the times in the result. Default: site timezone. |
| `page` | `integer` | No |  |
| `per_page` | `integer` | No |  |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/get-payments",
    "arguments": {}
  }
}
```
