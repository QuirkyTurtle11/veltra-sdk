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

const { trades, tradeCount } = await client.getHistory({ address: 'WALLET_ADDRESS' })
console.log(`${tradeCount} trades, newest:`, trades[0])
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

## Guides

- [Quickstart](./docs/quickstart.mdx)
- [Full history](./docs/full-history.mdx): fetch everything, or stream a large wallet
- [Pages](./docs/pages.mdx): newest trades, paging, polling for new ones
- [Chains and trade values](./docs/chains-and-values.mdx): the 11 chains and what each field means
- [Errors and retries](./docs/errors.mdx)
- [Reference](./docs/reference.mdx)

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
