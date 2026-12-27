# veltra-sdk

[![npm version](https://img.shields.io/npm/v/@veltradata/sdk.svg)](https://www.npmjs.com/package/@veltradata/sdk)
[![license](https://img.shields.io/npm/l/@veltradata/sdk.svg)](./LICENSE)

The official TypeScript client for the [Veltra](https://veltradata.io) wallet trade-history
API. Give it a wallet, get that wallet's complete buy/sell history: typed, streaming, and
multichain, without hand-rolling HTTP, NDJSON parsing, pagination, or error handling. Zero
runtime dependencies.

```ts
import { Veltra } from '@veltradata/sdk'

const client = new Veltra({ apiKey: process.env.VELTRA_API_KEY! })

const { trades, tradeCount } = await client.getHistory({ address })
console.log(`${tradeCount} trades`)
```

## Install

```bash
npm install @veltradata/sdk
```

Requires Node.js 18+ (uses the built-in `fetch`). Get an API key at
[veltradata.io](https://veltradata.io).

This package is ESM-only. Use `import` as shown above. From a CommonJS project, reach it with a
dynamic import instead:

```js
const { Veltra } = await import('@veltradata/sdk')
```

## Usage

### Get a wallet's full history

```ts
const history = await client.getHistory({ address, chain: 'sol' })
// history: { wallet, complete, tradeCount, firstTrade, trades: Trade[] }
```

If `complete` is `false`, the wallet is large and still indexing. Call again shortly for the rest.

### Stream it (process trades as they arrive)

```ts
for await (const trade of client.streamHistory({ address })) {
  console.log(trade.signature, trade.side, trade.amountSol)
}
```

`streamHistory` is an async generator: it yields each `Trade` and returns the final summary.

### Paginate

```ts
let cursor: string | undefined
do {
  const page = await client.getPage({ address, limit: 1000, cursor })
  handle(page.trades)
  cursor = page.cursor // absent once complete
} while (cursor)
```

### Multichain

Pass `chain` to any history call, using the API's chain ids: `sol` (default), `eth`, `base`, `bsc`, `tron`, `hyperevm`, `monad`, `robinhood`, `arc`, `xlayer` or `megaeth`:

```ts
await client.getHistory({ address: '0x...', chain: 'eth' })
```

## Each trade

```ts
interface Trade {
  signature: string
  side: 'buy' | 'sell'
  token: string
  tokenMint: string | null // stable per-token key (symbols collide)
  amountSol: number | null // value in the chain's native token (SOL, ETH, BNB...)
  amount: number | null // token quantity
  dex: string
  blockTime: string | null
}
```

## Errors

Non-2xx responses throw a typed `VeltraError`:

```ts
import { VeltraError } from '@veltradata/sdk'

try {
  await client.getHistory({ address })
} catch (err) {
  if (err instanceof VeltraError) {
    console.error(err.status, err.code, err.message) // e.g. 401 INVALID_SESSION
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Bad request (e.g. malformed address) |
| 401 | Missing or invalid API key |
| 402 | Plan quota exhausted |
| 429 | Rate limited |

## Configuration

```ts
new Veltra({
  apiKey: '...',
  baseUrl: 'https://veltradata.io', // override if needed
  fetch: customFetch, // inject a proxy or a mock (defaults to global fetch)
})
```

## More

- [API documentation](https://veltradata.io/docs)
- [Pricing](https://veltradata.io/docs/pricing) (100,000 trades free, no card)
- [@veltradata/cli](https://github.com/QuirkyTurtle11/veltra-cli) for the same API from a terminal
- [@veltradata/mcp](https://github.com/QuirkyTurtle11/veltra-mcp) to give an AI assistant the same access
- [veltra-examples](https://github.com/QuirkyTurtle11/veltra-examples) for runnable projects built on this SDK

## Contributing

```bash
git clone https://github.com/QuirkyTurtle11/veltra-sdk
cd veltra-sdk
npm install
npm run typecheck
npm test
npm run build
```

To try local changes against a real project without publishing, `npm link` here and then
`npm link @veltradata/sdk` in the consuming project.

## License

MIT
