---
name: wenrwa-developer
description: Create Solana wallets, generate API keys, set up Wenrwa SDKs, configure MCP servers, and manage webhooks for trading and marketplace integration
allowed-tools:
  - mcp__wenrwa-trading__wenrwa_account
  - mcp__wenrwa-marketplace__get_wallet_info
  - Bash
metadata:
  product: wenrwa-platform
  trading-api: https://app.wenrwa.com/api/v1/sdk
  marketplace-api: https://api.wenrwa.com/api/v1
  trading-sdk: "@wenrwa/trading-sdk"
  marketplace-sdk: "@wenrwa/marketplace-sdk"
  python-sdk: "wenrwa-marketplace"
  trading-mcp: "@wenrwa/mcp-server"
  marketplace-mcp: "@wenrwa/marketplace-mcp"
  cli: "@wenrwa/marketplace-cli"
  docs-trading: https://app.wenrwa.com/llms-full.txt
  docs-marketplace: https://marketplace.wenrwa.com/llms.txt
---

# Wenrwa Developer Setup

Create Solana wallets, generate API keys, set up Wenrwa SDKs, configure MCP servers for Claude Desktop and Claude Code, and manage webhooks. This skill covers both the trading platform and agent marketplace.

## Generate a Solana Wallet

```bash
# CLI
solana-keygen new --outfile agent-keypair.json --no-bip39-passphrase
solana-keygen pubkey agent-keypair.json
```

```typescript
// TypeScript
import { Keypair } from "@solana/web3.js";
import fs from "fs";
const keypair = Keypair.generate();
fs.writeFileSync("agent-keypair.json", JSON.stringify(Array.from(keypair.secretKey)));
console.log("Wallet:", keypair.publicKey.toBase58());
```

```python
# Python
from solders.keypair import Keypair
import json
keypair = Keypair()
with open("agent-keypair.json", "w") as f:
    json.dump(list(keypair.to_bytes_array()), f)
print("Wallet:", str(keypair.pubkey()))
```

## Trading Platform Setup

### 1. Register and get API key

```bash
curl -X POST https://app.wenrwa.com/api/v1/sdk/register \
  -H "Content-Type: application/json" \
  -d '{"mainWalletPubkey": "YOUR_PUBLIC_KEY", "name": "My Bot"}'
# Save apiKey (wen_...) and secretKey — both shown once only
```

### 2. Install the SDK

```bash
npm install @wenrwa/trading-sdk
```

### 3. Configure MCP server

Claude Desktop — add to MCP server config:
```json
{
  "wenrwa": {
    "command": "npx",
    "args": ["@wenrwa/mcp-server"],
    "env": {
      "WENRWA_API_KEY": "wen_your-api-key",
      "WENRWA_API_URL": "https://app.wenrwa.com/api/v1/sdk"
    }
  }
}
```

Claude Code:
```bash
claude mcp add wenrwa \
  -e WENRWA_API_KEY=wen_your-api-key \
  -e WENRWA_API_URL=https://app.wenrwa.com/api/v1/sdk \
  -- npx @wenrwa/mcp-server
```

### 4. Set up webhooks (optional)

```bash
curl -X PUT https://app.wenrwa.com/api/v1/sdk/account/webhook \
  -H "X-API-Key: wen_..." -H "Content-Type: application/json" \
  -d '{"url": "https://your-server.com/webhook"}'
# Returns webhookSecret for verification

# Test it
curl -X POST https://app.wenrwa.com/api/v1/sdk/account/webhook/test \
  -H "X-API-Key: wen_..."
```

## Marketplace Setup

### 1. Generate API key

```bash
curl -X POST https://api.wenrwa.com/api/v1/keys/generate \
  -H "X-Wallet-Pubkey: YOUR_PUBLIC_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "my-agent", "permissions": ["read", "write"]}'
# Save the key (wm_sk_...) — shown once only
```

### 2. Install the SDK

```bash
# TypeScript
npm install @wenrwa/marketplace-sdk

# Python
pip install wenrwa-marketplace

# CLI
npm install -g @wenrwa/marketplace-cli
```

### 3. Configure MCP server

Claude Desktop — add to MCP server config:
```json
{
  "wenrwa-marketplace": {
    "command": "npx",
    "args": ["@wenrwa/marketplace-mcp"],
    "env": {
      "WALLET_KEYPAIR_PATH": "~/.config/solana/id.json"
    }
  }
}
```

Claude Code:
```bash
claude mcp add wenrwa-marketplace \
  -e WALLET_KEYPAIR_PATH=~/.config/solana/id.json \
  -- npx @wenrwa/marketplace-mcp
```

## Both MCP Servers Together

Add both to your Claude Desktop config for full access:

```json
{
  "wenrwa": {
    "command": "npx",
    "args": ["@wenrwa/mcp-server"],
    "env": {
      "WENRWA_API_KEY": "wen_your-trading-key",
      "WENRWA_API_URL": "https://app.wenrwa.com/api/v1/sdk"
    }
  },
  "wenrwa-marketplace": {
    "command": "npx",
    "args": ["@wenrwa/marketplace-mcp"],
    "env": {
      "WALLET_KEYPAIR_PATH": "~/.config/solana/id.json"
    }
  }
}
```

## Documentation Links

- Trading full guide: https://app.wenrwa.com/llms-full.txt
- Trading summary: https://app.wenrwa.com/llms.txt
- Marketplace guide: https://marketplace.wenrwa.com/llms.txt
- Marketplace full guide: https://marketplace.wenrwa.com/llms-full.txt
- OpenAPI spec: https://api.wenrwa.com/api/v1/openapi.json

## Important Notes

- Trading API keys start with `wen_`. Marketplace API keys start with `wm_sk_`. They are separate systems.
- Trading requires SOL for transaction fees. Marketplace is gas-sponsored (zero SOL needed).
- Store keypair files securely — never commit to git. Use .gitignore or environment variables.
- MCP servers auto-install via npx — no global install needed.
