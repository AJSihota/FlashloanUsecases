# AGENTS.md

## Cursor Cloud specific instructions

This is a **Solidity smart contract** educational project (DeFi 201 - Aave Flash Loans). There is no backend server or frontend UI — contracts are compiled and deployed via [Remix IDE](https://remix.ethereum.org/).

### Dev tooling

All dev tools are defined in `package.json` scripts:

| Command | Purpose |
|---|---|
| `npm run solhint` | Lint Solidity contracts (`contracts/**/*.sol`) |
| `npm run prettier:solidity` | Format Solidity contracts with Prettier |
| `npm run ganache` | Start ganache-cli forking Ethereum mainnet (requires valid Infura key) |

### Known caveats

- **ganache-cli v6.9.1 requires Node 12.** The pinned version crashes with "Callback was already called" on Node 14+. Use `nvm use 12` before running ganache-cli. Solhint and Prettier work fine on Node 22.
- **`npm run ganache`** hardcodes an Infura API key that may be expired. For local-only development, run `npx ganache-cli --port 8545 --deterministic` instead (no fork).
- **`npm test`** is a placeholder (`echo "Error: no test specified" && exit 1`). There are no automated tests in this repo.
- The `solhint` linter exits with code 1 due to pre-existing errors (45 errors, 223 warnings) in the existing contracts. This is expected.
