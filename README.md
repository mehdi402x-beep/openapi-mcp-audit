# OpenAPI & MCP Breaking-Change Audit API (x402 Paid Service)

Stateless, pay-per-request HTTP API that audits two OpenAPI (`3.0` / `3.1` / `3.2`) specifications for breaking changes, validates optional MCP tool schemas, and returns a concise AI-generated migration patch in a single JSON response.

- **REST Endpoint:** `POST https://openapi-mcp-audit-429662279306.europe-west1.run.app/v1/openapi-mcp-audit`
- **MCP Endpoint (Streamable HTTP):** `POST https://openapi-mcp-audit-429662279306.europe-west1.run.app/mcp`
- **Price:** **`$0.015` USDC** per call (`15000` atomic units)
- **Payment Protocol:** x402 v2 (`exact` scheme, `@x402/extensions/bazaar` enabled)
- **Network / Asset:** Base Mainnet (`eip155:8453`) · USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Facilitator:** PayAI (`https://facilitator.payai.network`)
- **Seller Wallet:** `0x46A5b4Bb2BC476CB5eE886a4AB8DbCD18a45a71F`
- **Contact:** `mehdi402x@gmail.com`

---

## Remote MCP Server (`POST /mcp`)

Stateless Streamable HTTP MCP endpoint (`initialize` and `tools/list` are free):

| Tool | Price | Description |
| --- | --- | --- |
| `lint_mcp_tools` | **Free (`$0`)** | Deterministic MCP tool-schema linter (missing descriptions, invalid fields/types, broken `required` refs, external `$ref`s). No LLM. |
| `audit_openapi_and_mcp` | **`$0.015` USDC** (x402 v2) | Full OpenAPI 3.0/3.1/3.2 breaking-change diff (`oasdiff`) + MCP linter + filtered `gemini-3.5-flash-lite` migration patch. |

### MCP Client Config (Cursor / Claude / Windsurf)

```json
{
  "mcpServers": {
    "openapi-mcp-audit": {
      "url": "https://openapi-mcp-audit-429662279306.europe-west1.run.app/mcp"
    }
  }
}
```

### Quick `tools/list` Check (Free)

```bash
curl -s -X POST "https://openapi-mcp-audit-429662279306.europe-west1.run.app/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

*(Standard IDEs can run `lint_mcp_tools` immediately for free; `audit_openapi_and_mcp` uses x402 v2 `_meta["x402/payment"]` via `@x402/mcp`-compatible clients.)*

---

## Discovery & Health Endpoints (Free)

| Method | URL | Description |
| --- | --- | --- |
| `GET` | `https://openapi-mcp-audit-429662279306.europe-west1.run.app/openapi.json` | OpenAPI 3.1.0 spec with `x-payment-info` & `x-guidance` |
| `GET` | `https://openapi-mcp-audit-429662279306.europe-west1.run.app/.well-known/x402` | x402 resource manifest |
| `GET` | `https://openapi-mcp-audit-429662279306.europe-west1.run.app/.well-known/api-catalog` | RFC 9727 API catalog |
| `GET` | `https://openapi-mcp-audit-429662279306.europe-west1.run.app/health` | Service health probe |

Listed on **x402scan.com** and **PayAI Bazaar** (`https://facilitator.payai.network/discovery/resources`).

---

## Features & Security

- **Hard 512 KB payload cap (`413`):** Streaming byte-counter rejects oversized requests before payment settlement or parsing.
- **SSRF protection (`400`):** Blocks all external `$ref` / `$dynamicRef` pointers (only local `#/` JSON pointers allowed) and runs `oasdiff` with `--allow-external-refs=false`.
- **MCP tool-schema validation:** Flags missing tool/property descriptions, unknown top-level fields, invalid JSON Schema types, broken `required` references, `array` missing `items`, and empty `enum`.
- **Minimal LLM exposure:** Sends **only** the target `openApiVersion` and filtered error lists to `gemini-3.5-flash-lite` (never raw specs or tool payloads), and skips the LLM call when zero issues are found.
- **Safe settlement:** Unpaid calls return `402 Payment Required` before running compute; `5xx` errors never settle on-chain.

---

## Request Format

`POST https://openapi-mcp-audit-429662279306.europe-west1.run.app/v1/openapi-mcp-audit`
`Content-Type: application/json`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `baseSpec` | `string` or `object` | **Yes** | Baseline OpenAPI 3.0 / 3.1 / 3.2 spec (YAML or JSON) |
| `revisionSpec` | `string` or `object` | **Yes** | Updated OpenAPI 3.0 / 3.1 / 3.2 spec to compare against `baseSpec` |
| `mcpTools` | `array` | No | Optional array of MCP tool definitions to validate |

### Quick Unpaid `402` Check

```bash
curl -i -X POST "https://openapi-mcp-audit-429662279306.europe-west1.run.app/v1/openapi-mcp-audit" \
  -H "Content-Type: application/json" \
  -d '{"baseSpec":{"openapi":"3.1.0","info":{"title":"A","version":"1.0"},"paths":{}},"revisionSpec":{"openapi":"3.1.0","info":{"title":"A","version":"1.0"},"paths":{}}}'
```

---

## Verified Live Production Output (`HTTP 200 OK`)

Live `$0.015` USDC settlement on Base Mainnet via PayAI:
- **BaseScan Tx:** https://basescan.org/tx/0x56a38f02b58130d14b62b85c65fd944c3053ccd69b0fc3f0d5d49cc1cede0c15

```json
{
  "ok": true,
  "audit": {
    "openApi": {
      "baseVersion": "3.1.0",
      "revisionVersion": "3.1.0",
      "breakingChangeCount": 1,
      "breakingChanges": [
        {
          "id": "response-required-property-removed",
          "level": "ERR",
          "operation": "GET",
          "path": "/weather/{zip}",
          "text": "removed the required property `city` from the response with the `200` status"
        }
      ]
    },
    "mcp": {
      "toolsChecked": 1,
      "issueCount": 2,
      "issues": [
        {
          "tool": "get_weather",
          "path": "get_weather.description",
          "code": "MISSING_TOOL_DESCRIPTION",
          "severity": "ERR",
          "message": "MCP tool is missing a non-empty 'description'."
        },
        {
          "tool": "get_weather",
          "path": "get_weather.inputSchema.properties.zip.description",
          "code": "MISSING_PROPERTY_DESCRIPTION",
          "severity": "WARN",
          "message": "Schema property is missing a non-empty description."
        }
      ]
    },
    "migrationPatch": {
      "model": "gemini-3.5-flash-lite",
      "skipped": false,
      "summary": "Fix OpenAPI response schema by restoring the required property 'city' and add missing MCP tool and property descriptions for get_weather.",
      "steps": [
        {
          "target": "/weather/{zip} 200 response schema",
          "action": "Re-add 'city' to the required properties array."
        },
        {
          "target": "get_weather.description",
          "action": "Add a non-empty description to the MCP tool."
        },
        {
          "target": "get_weather.inputSchema.properties.zip.description",
          "action": "Add a non-empty description to the zip input property."
        }
      ],
      "patchSnippet": "openapi: 3.1.0\npaths:\n  /weather/{zip}:\n    get:\n      responses:\n        '200':\n          content:\n            application/json:\n              schema:\n                type: object\n                required:\n                  - city\n                  - temperature\n                properties:\n                  city:\n                    type: string\n\nmcpTools:\n  - name: get_weather\n    description: \"Retrieves current weather details for a given zip code.\"\n    inputSchema:\n      type: object\n      properties:\n        zip:\n          type: string\n          description: \"The 5-digit postal zip code.\""
    }
  },
  "meta": {
    "durationMs": 1624
  }
}
```
