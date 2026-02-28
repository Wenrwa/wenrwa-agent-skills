---
name: wenrwa-trading
description: Create wallets, swap tokens, check balances, batch trades via cart, explore 90+ RWA tokens, and manage wallets on Solana
allowed-tools:
  - mcp__wenrwa-trading__wenrwa_swap
  - mcp__wenrwa-trading__wenrwa_swap_build
  - mcp__wenrwa-trading__wenrwa_swap_submit
  - mcp__wenrwa-trading__wenrwa_transfer
  - mcp__wenrwa-trading__wenrwa_get_quote
  - mcp__wenrwa-trading__wenrwa_get_balance
  - mcp__wenrwa-trading__wenrwa_get_balance_by_wallet
  - mcp__wenrwa-trading__wenrwa_account
  - mcp__wenrwa-trading__wenrwa_search_tokens
  - mcp__wenrwa-trading__wenrwa_get_token_info
  - mcp__wenrwa-trading__wenrwa_get_transactions
  - mcp__wenrwa-trading__wenrwa_create_wallet
  - mcp__wenrwa-trading__wenrwa_list_wallets
  - mcp__wenrwa-trading__wenrwa_cart_add
  - mcp__wenrwa-trading__wenrwa_cart_list
  - mcp__wenrwa-trading__wenrwa_cart_update
  - mcp__wenrwa-trading__wenrwa_cart_remove
  - mcp__wenrwa-trading__wenrwa_cart_clear
  - mcp__wenrwa-trading__wenrwa_cart_execute
  - mcp__wenrwa-trading__wenrwa_rwa_list_tokens
  - mcp__wenrwa-trading__wenrwa_rwa_get_token
  - mcp__wenrwa-trading__wenrwa_rwa_categories
  - mcp__wenrwa-trading__wenrwa_rwa_providers
  - mcp__wenrwa-trading__wenrwa_rwa_knowledge
  - Bash
metadata:
  product: wenrwa-trading
  api-base: https://app.wenrwa.com/api/v1/sdk
  mcp-package: "@wenrwa/mcp-server"
  sdk-package: "@wenrwa/trading-sdk"
  docs: https://app.wenrwa.com/llms-full.txt
---

# Wenrwa Trading

Create wallets, trade any Solana token, check balances, batch swaps via cart, explore 90+ real-world asset (RWA) tokens, and manage wallets — all through the Wenrwa trading platform.

## Prerequisites

1. **Solana wallet** — Generate with `solana-keygen new --outfile agent-keypair.json` or `Keypair.generate()` in TypeScript
2. **SOL for fees** — Transfer SOL from an exchange (Coinbase, Binance) to your public key
3. **Wenrwa API key** — Register at `POST https://app.wenrwa.com/api/v1/sdk/register` with your public key. Save the returned `apiKey` (wen_...) and `secretKey` — both shown once only
4. **MCP server configured** — Set `WENRWA_API_KEY` env var in `.mcp.json` (see below)

## Using MCP Tools (preferred)

The `wenrwa-trading` MCP server exposes 25 tools. All tools accept token symbols ("SOL", "USDC") or mint addresses.

### Check balances

```
Use wenrwa_get_balance to check my token balances.
```

### Swap tokens

```
Use wenrwa_swap to swap 0.1 SOL to USDC.
Parameters: inputMint="So11111111111111111111111111111111111111112", outputMint="EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", amount="100000000", walletSecretKey="<secret>"
```

### Batch swaps via cart

```
1. Use wenrwa_cart_add to add SOL→USDC swap (amount: 100000000)
2. Use wenrwa_cart_add to add SOL→BONK swap (amount: 50000000)
3. Use wenrwa_cart_list to review pending items
4. Use wenrwa_cart_execute with walletSecretKey to execute all at once
```

### Explore RWA tokens

```
Use wenrwa_rwa_list_tokens with category="stocks" to see tokenized equities.
Use wenrwa_rwa_knowledge with symbol="xAAPL" to get risk info and trading hours.
```

### Transfer tokens

```
Use wenrwa_transfer to send 1 USDC to <recipient_address>.
Parameters: mint="EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", amount="1000000", recipientAddress="...", walletSecretKey="<secret>"
```

## Using the SDK (alternative)

```bash
npm install @wenrwa/trading-sdk
```

```typescript
import { TradingClient } from "@wenrwa/trading-sdk";

const client = new TradingClient({
  apiUrl: "https://app.wenrwa.com/api/v1",
  apiKey: "wen_...",
});

// Swap
const { signature } = await client.swap({
  inputMint: "So11111111111111111111111111111111111111112",
  outputMint: "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
  amount: "100000000",
  walletSecretKey: secretKey,
});

// Balance
const balance = await client.getBalance();

// Cart batch
await client.addCartItem({ inputMint: "SOL-mint", outputMint: "USDC-mint", amount: "100000000" });
await client.addCartItem({ inputMint: "SOL-mint", outputMint: "BONK-mint", amount: "50000000" });
const results = await client.executeCart({ walletSecretKey: secretKey, continueOnError: true });
```

## Using curl (fallback)

```bash
# Swap 0.1 SOL → USDC
curl -X POST https://app.wenrwa.com/api/v1/sdk/swap \
  -H "X-API-Key: wen_..." \
  -H "Content-Type: application/json" \
  -d '{"inputMint":"So11111111111111111111111111111111111111112","outputMint":"EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v","amount":"100000000","walletSecretKey":"..."}'

# Check balances
curl https://app.wenrwa.com/api/v1/sdk/balance -H "X-API-Key: wen_..."

# List RWA tokens
curl https://app.wenrwa.com/api/v1/sdk/rwa/tokens -H "X-API-Key: wen_..."
```

## Common Workflows

1. **DCA into a token** — Use cart to add multiple small swaps, execute periodically
2. **Portfolio rebalance** — Check balances, calculate target allocations, cart multiple swaps
3. **RWA research** — List tokens by category/provider, read knowledge entries for risks and fees
4. **Multi-wallet management** — Create wallets for different strategies, check balances per wallet

## Important Notes

- Swap fee: 0.2% (20 bps) per successful swap. Transfers are free.
- All swaps use Jupiter aggregator with Jito MEV protection.
- Default slippage: 50 bps (0.5%). Override with `slippageBps` parameter.
- Amounts are in smallest units (lamports for SOL, 6 decimals for USDC).
- The `walletSecretKey` is the trading wallet private key from registration — not your main wallet key.
