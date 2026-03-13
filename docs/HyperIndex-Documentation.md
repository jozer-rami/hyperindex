# HyperIndex Documentation

> Complete reference compiled from [docs.envio.dev/docs/HyperIndex](https://docs.envio.dev/docs/HyperIndex/).

## Overview

HyperIndex is a blazing-fast, developer-friendly multichain blockchain indexer. It transforms on-chain events into queryable databases with GraphQL APIs. It consists of two components:

- **HyperIndex** — Full indexing framework (config → codegen → sync → query)
- **HyperSync** — High-performance data engine (up to 2000x faster than RPC)

Supports **EVM** (200+ networks), **Fuel**, and **Solana** (experimental).

---

## Getting Started

### Prerequisites

- Node.js v22+ (v24 recommended)
- pnpm v8+
- Docker Desktop (local development only)
- WSL (Windows only)

### Initialize a Project

```bash
# Interactive setup (contract import or template selection)
pnpx envio init

# Solana project
pnpx envio@3.0.0-alpha.14 init svm
```

### Three Essential Files

| File | Purpose |
|------|---------|
| `config.yaml` | Blockchain endpoints, events to index, behavioral settings |
| `schema.graphql` | GraphQL schema defining data structure |
| `src/EventHandlers.ts` | Event processing logic (TS, JS, or ReScript) |

### Run Locally

```bash
cd your-indexer-directory
pnpm dev          # Start Docker containers + indexer + Hasura dashboard
pnpm envio stop   # Stop and remove all Docker containers
```

Hasura dashboard at `http://localhost:8080` (password: `testing`).

### Run Codegen

After modifying `config.yaml` or `schema.graphql`:

```bash
pnpm codegen
```

---

## Configuration File (`config.yaml`)

### Basic Structure

```yaml
name: Greeter
description: Greeter Indexer Example
contracts:
    - name: Greeter
      abi:
          - event: "NewGreeting(address user, string greeting)"
          - event: "ClearGreeting(address user)"
networks:
    - id: 1 # ethereum-mainnet
      start_block: 12345678
      contracts:
          - name: Greeter
            address: 0x9D02A17dE4E68545d3a58D3a20BbBE0399E05c9c
```

### Contract Addresses

```yaml
# Single address
address: 0xContractAddress

# Multiple addresses
address:
    - 0xAddress1
    - 0xAddress2
```

Accepts checksum and lowercase formats. Use proxy addresses for proxy contracts.

### Per-Contract Start Block Override (v2.27+)

```yaml
networks:
    - id: 1
      start_block: 18000000
      contracts:
          - name: ERC20Token
            address: 0x1111...
            start_block: 18500000  # Overrides network default
          - name: Greeter
            address: 0x9D02...
            # Uses network default (18000000)
```

### Events Selection

```yaml
events:
    - event: "NewGreeting(address user, string greeting)"
    - event: "ClearGreeting(address user)"
```

#### Custom Event Names (for events sharing signatures)

```yaml
events:
    - event: Assigned(address indexed recipientId, uint256 amount, address token)
    - event: Assigned(address indexed recipientId, uint256 amount, address token, address sender)
      name: AssignedWithSender
```

### Raw Events Storage

```yaml
raw_events: true  # Disabled by default for performance
```

Enables `raw_events` table in the database for debugging.

### Field Selection (v2.11.0+)

```yaml
# Per-event field selection
events:
    - event: "Assigned(address indexed user, uint256 amount)"
      field_selection:
          transaction_fields:
              - transactionIndex
          block_fields:
              - timestamp

# Global field selection
field_selection:
    transaction_fields:
        - hash
        - gasUsed
    block_fields:
        - parentHash
```

### Unordered Multichain Mode

```yaml
unordered_multichain_mode: true
```

Processes events from different networks in parallel. Use when cross-chain ordering doesn't matter.

### Rollback on Reorg

```yaml
rollback_on_reorg: true  # Default: true
```

### Preload Optimization

```yaml
preload_handlers: true  # Default: false
```

Runs handlers twice for efficient batching. Required for block handlers.

### Environment Variable Interpolation (v2.9.0+)

```yaml
networks:
    - id: ${ENVIO_CHAIN_ID:-ethereum-mainnet}
      contracts:
          - name: Greeter
            address: ${ENVIO_GREETER_ADDRESS}
```

Syntax: `${VAR}` or `${VAR:-default}`

### Schema & Output Paths

```yaml
schema: ./path/to/schema.graphql   # Default: schema.graphql
output: ./custom/generated/path     # Default: generated/
```

### Complete Multi-Network Example

```yaml
name: envio-indexer
unordered_multichain_mode: true
preload_handlers: true
contracts:
    - name: PoolManager
      handler: src/EventHandlers.ts
      events:
          - event: Swap(bytes32 indexed id, address indexed sender, int128 amount0, int128 amount1, uint160 sqrtPriceX96, uint128 liquidity, int24 tick, uint24 fee)
    - name: PositionManager
      handler: src/EventHandlers.ts
      events:
          - event: Transfer(address indexed from, address indexed to, uint256 indexed id)
networks:
    - id: 1
      start_block: 0
      contracts:
          - name: PositionManager
            address:
                - 0xbD216513d74C8cf14cf4747E6AaA6420FF64ee9e
            start_block: 18500000
          - name: PoolManager
            address:
                - "0x000000000004444c5dc75cB358380D2e3dE08A90"
    - id: 10
      start_block: 0
      contracts:
          - name: PositionManager
            address:
                - 0x3C3Ea4B57a46241e54610e5f022e5c45859A1017
          - name: PoolManager
            address:
                - 0x9a13F98Cb987694C9F086b1F5eB990EeA8264Ec3
    - id: 42161
      start_block: 0
      contracts:
          - name: PositionManager
            address:
                - 0xd88f38f930b7952f2db2432cb002e7abbf3dd869
          - name: PoolManager
            address:
                - 0x360e68faccca8ca495c1b759fd9eee466db9fb32
```

---

## Schema (`schema.graphql`)

### Scalar Types

| GraphQL Scalar | Purpose | JS/TS Type | ReScript Type |
|---|---|---|---|
| `ID` | Unique identifier | `string` | `string` |
| `String` | UTF-8 text | `string` | `string` |
| `Int` | 32-bit integer | `number` | `int` |
| `Float` | Floating-point | `number` | `float` |
| `Boolean` | True/false | `boolean` | `bool` |
| `Bytes` | Hex-prefixed data | `string` | `string` |
| `BigInt` | Large integers (int256) | `bigint` | `bigint` |
| `BigDecimal` | Arbitrary precision | `BigDecimal` | `BigDecimal.t` |
| `Timestamp` | Timezone-aware timestamp | `Date` | `Js.Date.t` |
| `Json` | JSON objects (v2.20+) | `Json` | `Js.Json.t` |

Every entity must have a unique `id` field of type `ID!`, `String!`, `Int!`, `Bytes!`, or `BigInt!`.

### BigDecimal Operations

Based on bignumber.js:

```typescript
// Creation
new BigDecimal("123.456789")  // From string (recommended)
new BigDecimal(123.45)         // From number

// Arithmetic (returns new instances)
price.plus(fee)
price.minus(discount)
price.times(quantity)
total.div(count)
value.pow(2)
value.sqrt()
value.abs()

// Comparison
a.eq(b), a.gt(b), a.gte(b), a.lt(b), a.lte(b)
value.isZero(), value.isPositive(), value.isNegative(), value.isFinite()

// Rounding
value.dp(places), value.toFixed(), value.toExponential(), value.toPrecision()
```

### Enums

```graphql
enum AccountType {
  ADMIN
  USER
}

type User {
  id: ID!
  accountType: AccountType!
}
```

In TypeScript, use string unions. In ReScript, use polymorphic variants like `#USER`.

### Relationships

```graphql
type Account {
  id: ID!
  tokens: [Token!]! @derivedFrom(field: "owner")
}

type Token {
  id: ID!
  owner: Account!
}
```

`@derivedFrom` creates virtual one-to-many reverse lookups. Set relationships via `<field>_id` in handlers.

### Field Decorators

```graphql
type User {
  id: ID!
  balance: Int!
  owner: Account! @index          # Optimize queries on this field
  amount: BigInt! @config(precision: 78, scale: 0)  # PostgreSQL storage precision
}
```

`@index` — Optimize queries and loader performance (id fields and @derivedFrom are auto-indexed).

`@config(precision: X, scale: Y)` — Control PostgreSQL storage for BigInt/BigDecimal.

---

## Event Handlers

### Basic Pattern

```typescript
import { ContractName } from "generated";

ContractName.EventName.handler(async ({ event, context }) => {
  // Processing logic
});
```

### Event Object

```typescript
event.params.sender      // Event parameters
event.params.amount
event.chainId             // Network chain ID
event.srcAddress          // Contract address (EIP-55 checksummed)
event.logIndex            // Log index within block
event.block.number        // Block info
event.block.timestamp
event.block.hash
event.transaction.hash    // Transaction details
event.transaction.gasUsed
```

### Context — Entity Operations

#### Retrieve

```typescript
// Get entity or undefined
const user = await context.User.get(userId);

// Get with error throw (v2.22.0+)
const pool = await context.Pool.getOrThrow(poolId);

// Get or create with defaults
const pool = await context.Pool.getOrCreate({
  id: poolId,
  totalValueLockedETH: 0n,
});
```

#### Query by Field (requires `@index` or `@derivedFrom`)

```typescript
const approvals = await context.Approval.getWhere.owner_id.eq(
  event.params.owner
);
```

#### Set (Create or Update)

```typescript
context.Entity.set({
  id: entityId,
  field1: value1,
  field2: value2,
});
```

#### Linked Entities

```typescript
context.A.set({
  id: aId,
  b_id: bId,  // Store ID of referenced entity
});
```

#### Delete (Experimental)

```typescript
context.Entity.deleteUnsafe(entityId);
```

### Context — Logging

```typescript
context.log.debug("Detailed info");
context.log.info("General flow");
context.log.warn("Potential issue");
context.log.error("Error occurred");
```

### Preload Phase Detection

```typescript
if (context.isPreload) {
  return; // Skip expensive operations during preload
}
```

### Effect API for External Calls

```typescript
import { createEffect, S } from "envio";

const getMetadata = createEffect(
  {
    name: "getMetadata",
    input: S.string,
    output: { description: S.string, value: S.bigint },
    rateLimit: { calls: 5, per: "second" },
    cache: true,
  },
  async ({ input }) => {
    const response = await fetch(`https://api.example.com/metadata/${input}`);
    return await response.json();
  }
);

ContractName.EventName.handler(async ({ event, context }) => {
  const data = await context.effect(getMetadata, event.params.id);
});
```

Effects support automatic batching, memoization, and caching.

### Accessing Configuration

```typescript
import { getGeneratedByChainId } from "generated/src/ConfigYAML.gen";

Handler.Event.handler(async ({ event, context }) => {
  const config = getGeneratedByChainId(event.chainId);
  // Exposes syncSource, startBlock, confirmedBlockThreshold, contract data
});
```

---

## Block Handlers (v2.29+)

Execute logic on every block or at intervals. Requires `preload_handlers: true` in config.

```typescript
import { onBlock } from "generated";

onBlock(
  {
    name: "MyBlockHandler",
    chain: 1,           // Required: chain ID
    interval: 300,      // Optional: every N blocks (default: 1)
    startBlock: 19783636,
    endBlock: 20000000, // Optional
  },
  async ({ block, context }) => {
    context.log.info(`Processing block ${block.number}`);
  }
);
```

**Block interval formula:** `blockInterval = timeIntervalInSeconds / secondsPerBlock`

### Multichain Block Handlers

```typescript
[
  { chain: 1 as const, startBlock: 19783636, interval: 300 },
  { chain: 10 as const, startBlock: 119534316, interval: 1800 }
].forEach(({ chain, startBlock, interval }) => {
  onBlock({ name: "HourlyPrice", chain, startBlock, interval },
    async ({ block, context }) => {
      context.log.info(`Processing block ${block.number}`);
    }
  );
});
```

### Limitations

- Requires Preload Optimization (handlers run twice)
- No Ordered Multichain mode support
- EVM chains only
- No test framework support
- Limited block object fields (number only)

---

## Dynamic Contracts / Factory Pattern

For indexing contracts created dynamically by factory contracts.

### Configuration

```yaml
contracts:
  - name: NftFactory
    abi_file_path: abis/NftFactory.json
    address: 0x4675a6B115329294e0518A2B7cC12B70987895C4
    handler: src/EventHandlers.ts
    events:
      - event: SimpleNftCreated(string name, string symbol, uint256 maxSupply, address contractAddress)
  - name: SimpleNft
    abi_file_path: abis/SimpleNft.json
    # No address — discovered dynamically
    handler: src/EventHandlers.ts
    events:
      - event: Transfer(address from, address to, uint256 tokenId)
```

### Contract Registration Handler

```typescript
NftFactory.SimpleNftCreated.contractRegister(({ event, context }) => {
  context.addSimpleNft(event.params.contractAddress);
});

SimpleNft.Transfer.handler(async ({ event, context }) => {
  context.log.info(`NFT Transfer at ${event.srcAddress}`);
});
```

### Async Registration (v2.21+)

```typescript
NftFactory.SimpleNftCreated.contractRegister(async ({ event, context }) => {
  const version = await getContractVersion(event.params.contractAddress);
  if (version === "v2") {
    context.addSimpleNftV2(event.params.contractAddress);
  } else {
    context.addSimpleNft(event.params.contractAddress);
  }
});
```

**Important:** When a dynamic contract is registered, all events from that contract in the same block are indexed, even those from earlier transactions.

---

## Multichain Indexing

### Event Ordering Modes

#### Unordered Mode (Recommended)

```yaml
unordered_multichain_mode: true
```

- Events process immediately per chain
- Cross-chain ordering not guaranteed
- Better performance, lower latency
- Use when entities from different networks don't interact

#### Ordered Mode (Default)

- Strict deterministic cross-chain ordering by block timestamp
- Increased latency (limited by slowest chain)
- Use for bridges, cross-chain governance, multi-chain financial systems

### Best Practices

- **Namespace entity IDs:** Append chain ID (e.g., `user-1` for Ethereum, `user-137` for Polygon)
- **Error handling:** Network-specific failures shouldn't block other chains
- **Performance:** Use unordered mode when possible

---

## Reorg Support

Enabled by default via `rollback_on_reorg: true`.

- **HyperSync:** Reorg detection guaranteed
- **RPC:** May miss reorgs in edge cases
- **Confirmation threshold:** 200 blocks (all networks), chain-specific customization planned
- **Rolled back:** All schema entities and DB reads/writes from handlers
- **NOT rolled back:** External API calls, custom caching, handler logs

---

## Testing

### Setup

```bash
pnpm i mocha @types/mocha    # Or use Vitest
pnpm codegen                  # Generate TestHelpers
```

### Core API

```typescript
// Create empty mock database
const mockDb = MockDb.createMockDb();

// Pre-populate entities
const mockDb = mockDb.entities.EntityName.set(entity);

// Create mock events
const mockEvent = ContractName.EventName.createMockEvent({
  param1: value1,
  param2: value2,
});

// Optional metadata
const mockEvent = ContractName.EventName.createMockEvent(
  { param1: value1 },
  { chainId: 1, srcAddress: "0x...", block: { number: 100, timestamp: 1234 } }
);

// Process events through handlers (v2.24.0+)
const updatedMockDb = await mockDb.processEvents([event1, event2]);

// Assert results
const entity = updatedMockDb.entities.EntityName.get(id);
assert.deepEqual(expectedEntity, entity);
```

### Full Example

```typescript
it("NewGreeting event creates User entity", async () => {
  const mockDb = MockDb.createMockDb();
  const userAddress = Addresses.defaultAddress;
  const greeting = "Hi there";

  const mockEvent = Greeter.NewGreeting.createMockEvent({
    greeting: greeting,
    user: userAddress,
  });

  const updatedMockDb = await mockDb.processEvents([mockEvent]);

  const expectedUser = {
    id: userAddress,
    latestGreeting: greeting,
    numberOfGreetings: 1,
    greetings: [greeting],
  };

  const actualUser = updatedMockDb.entities.User.get(userAddress);
  assert.deepEqual(expectedUser, actualUser);
});
```

### Generate a Working Test Template

```bash
pnpx envio init template -l typescript -d greeter -t greeter -n greeter
pnpm test
```

---

## Environment Variables

All variables must use the `ENVIO_` prefix.

### Core Variables

| Variable | Purpose |
|----------|---------|
| `ENVIO_API_TOKEN` | HyperSync authentication (required since Nov 2025) |
| `ENVIO_PG_PORT` | Postgres port |
| `ENVIO_PG_PASSWORD` | Database password |
| `ENVIO_PG_USER` | Database user |
| `ENVIO_PG_DATABASE` | Database name |
| `ENVIO_PG_PUBLIC_SCHEMA` | Public schema name override |
| `ENVIO_HASURA` | Toggle Hasura (`false` to disable, v2.26.0+) |
| `MAX_BATCH_SIZE` | Batch size before DB writes (default: 5000, set to 1 for debugging) |

### Logging Variables

| Variable | Purpose |
|----------|---------|
| `LOG_STRATEGY` | Output format: `console-pretty` (default), `ecs-file`, `ecs-console`, `file-only`, `console-raw`, `both-prettyconsole` |
| `LOG_LEVEL` | Console log level |
| `FILE_LOG_LEVEL` | File log level |
| `LOG_FILE` | Output file location |
| `TUI_OFF` | Set `true` to disable Terminal UI |

Log levels (ascending): trace, debug, info, udebug, uinfo, uwarn, uerror, warn, error, fatal.

### Setup

```bash
# .env file
ENVIO_API_TOKEN=your-secret-token
ENVIO_RPC_URL=https://arbitrum.direct.dev/your-api-key

# Or terminal export
export ENVIO_API_TOKEN=your-secret-token
```

---

## Hasura / GraphQL API

### Local Access

Dashboard: `http://localhost:8080` | Password: `testing`

### Sample Query

```graphql
query MyQuery {
  User(limit: 5) {
    id
    latestGreeting
    numberOfGreetings
  }
}
```

### Available Tables

- Custom entities from `schema.graphql`
- `dynamic_contracts` (dynamically registered contracts)
- `raw_events` (when `raw_events: true`)

### Aggregations Best Practice

GraphQL aggregates (count/sum) are disabled in hosted service for performance. Compute aggregations at indexing time instead:

```graphql
type GlobalState {
  id: ID!
  count: Int!
}
```

```typescript
NftContract.Mint.handler(async ({ event, context }) => {
  const globalState = await context.GlobalState.get("global-state");
  const newCount = globalState.count + 1;
  context.GlobalState.set({ ...globalState, count: newCount });
});
```

---

## Deployment

### Hosted Service

**Requirements:**
- Version 2.21.5+ (v2.29.x not supported)
- pnpm 9.10.0 compatible
- Repository size < 100MB

**Process:**
1. Login at [envio.dev/app/login](https://envio.dev/app/login) via GitHub
2. Install Envio Deployments GitHub App
3. Add indexer → select repository → set config path, root directory, deployment branch
4. Push to deployment branch to trigger automatic deployment

**Free plan limits:** 3 indexers, 3 deployments each. Auto-deletion at 20GB storage or 30 days.

**Features (paid plans):**
- IP whitelisting
- Effect API cache
- Built-in alerts (Discord, Slack, Telegram, email)
- Zero-downtime deployments
- Deployment tags
- Direct database access (dedicated plans)

### Self-Hosting

Uses Docker with three services: PostgreSQL, Hasura, and the Envio Indexer.

Reference: [github.com/enviodev/local-docker-example](https://github.com/enviodev/local-docker-example)

Required environment variables: `ENVIO_API_TOKEN`, `ENVIO_PG_PASSWORD`, `ENVIO_PG_USER`, `HASURA_GRAPHQL_ADMIN_SECRET`.

---

## Fuel Network Support

### Configuration

```yaml
ecosystem: fuelnetwork
contracts:
  - name: SwayContract
    events:
      - name: NewGreeting
        logId: "8500535089865083573"
```

The `logId` is found in the contract's ABI file. Can be omitted when event name matches struct name.

### Event Types

- **LOG_DATA** — Primary event type from Sway's `log` instruction
- **Mint**, **Burn**, **Transfer**, **Call** — Additional receipt types

### Handler

```typescript
SwayContract.NewGreeting.handler(async ({ event, context }) => {
  const message = event.params.message;
  const blockHeight = event.block.height;
  const txId = event.transaction.id;
  const sourceContract = event.srcAddress;
});
```

### HyperFuel Endpoints

- Mainnet: `https://fuel.hypersync.xyz`
- Testnet: `https://fuel-testnet.hypersync.xyz`

---

## Solana/SVM Support (Experimental, v3.0.0-alpha.3+)

- **RPC-only** — HyperSync for Solana not yet available
- **Block handlers only** — No log/instruction-level handlers yet
- **Finalized blocks only** — ~20s latency, no reorg support
- Supports: Block Handler, Effect API, Hosted Service deployment

---

## V3 Migration Guide

### Key Changes

| V2 | V3 |
|----|-----|
| `networks` | `chains` |
| `confirmed_block_threshold` | `max_reorg_depth` |
| `unordered_multichain_mode` | `multichain: ordered\|unordered` |
| `experimental_createEffect` | `createEffect` |
| `transaction.kind` | `transaction.type` |
| `block.chainId` | `context.chain.id` |
| Address type `string` | `` `0x${string}` `` |
| `getWhere.field.eq(value)` | `getWhere({ field: { _eq: value } })` |

### Removed

- `loaders`, `preload_handlers`, `unordered_multichain_mode`, `event_decoder`, `rpc_config`
- Lowercased entity type exports

### Required

- Node.js 22+
- `"type": "module"` in package.json
- `ENVIO_API_TOKEN` for HyperSync

### New Features

- ESM-only with top-level await
- 3x historical backfill improvement
- Handler auto-registration from `src/handlers/`
- `context.chain` for chain info
- Vitest-integrated testing framework
- Conditional event handlers
- ClickHouse Sink (experimental)
- WebSocket RPC support (experimental)

---

## Migration from The Graph

1. `npx envio init` — Generate boilerplate
2. Convert `subgraph.yaml` → `config.yaml`
3. Copy schema (remove `@entity` directives)
4. Migrate handlers: AssemblyScript → TypeScript
   - `Entity.save()` → `context.Entity.set()`
   - Convert to async functions with `await`
   - Use `context.addContractName(address)` for dynamic contracts

---

## Performance Benchmarks (April 2025)

| Scenario | Envio | Nearest Competitor | The Graph | Ponder |
|----------|-------|--------------------|-----------|--------|
| LBTC Token Transfers | 3m | 8m (2.6x slower) | 3h9m | 1h40m |
| LBTC with RPC Calls | 1m | 6m (6x slower) | 1h3m | 45m |
| 100K Block Processing | 7.9s | 1m (7.5x slower) | 10m | 33m |

---

## Supported Networks

- **200+ EVM networks** — Ethereum, Arbitrum, Optimism, Polygon, Base, Avalanche, BSC, Gnosis, and many more (L1, L2, L3, testnets)
- **Fuel** — Mainnet and testnet
- **Solana** — Experimental

HyperSync is the default data source for supported networks (up to 1000x faster than RPC). For networks not on HyperSync, RPC data sources are available.

Network support requests via [Discord](https://discord.gg/DhfFhzuJQh).
