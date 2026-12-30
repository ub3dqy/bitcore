# Description
Crypto-RPC is a library that wraps other RPC libraries to create a normalized interface with RPCs.

# Usage

### Install
```sh
npm install @bitpay-labs/crypto-rpc
```

### Look up a Bitcoin transaction

Save this as `lookup.mjs`. Set `BTC_RPC_USER` and `BTC_RPC_PASS` for your local
Bitcoin Core node, then run `node lookup.mjs <txid>` with a mainnet transaction ID.

```javascript
import { CryptoRpc } from '@bitpay-labs/crypto-rpc';

const txid = process.argv[2];
if (!/^[0-9a-f]{64}$/i.test(txid)) {
  throw new Error('Expected a 64-digit hexadecimal transaction ID');
}

const { BTC_RPC_USER: user, BTC_RPC_PASS: pass } = process.env;
if (!user || !pass) {
  throw new Error('Set BTC_RPC_USER and BTC_RPC_PASS');
}

const rpc = new CryptoRpc({
  chain: 'BTC',
  protocol: 'http',
  host: '127.0.0.1',
  port: 8332,
  user,
  pass
});

const tx = await rpc.getTransaction({ currency: 'BTC', txid });
console.log(tx);
```

`chain` sets the default client and `currency` selects a client for one call.
To use the Bitcoin client directly, replace the `const tx` line with these
two lines. Both calls take an object.

```javascript
const btc = rpc.get('BTC');
const tx = await btc.getTransaction({ txid });
```

### Why did a confirmed transaction return `null`?

The Bitcoin client calls `getrawtransaction` without a block hash and returns
`null` for RPC error `-5`. Bitcoin Core can find a transaction in its mempool
without an index. For a confirmed transaction, run `bitcoin-cli getindexinfo txindex`
on the same node. An empty object means the index is off. If `synced` is false,
the index is still catching up.

To check the block independently, list Bitcoin mainnet explorers that support
transaction searches in the [Chain.Love](https://chain.love) catalog. This
command downloads the directory without sending your transaction ID.

```sh
curl -fsSL https://github.com/Chain-Love/chain-love/releases/latest/download/bitcoin.json |
  jq -r '.explorers[] | select(.chain == "mainnet") |
    select(any(.searchCapabilities[]?; . == "Tx" or . == "Transaction Hash")) |
    .actionButtons[]'
```

For a public transaction, compare the explorer's block hash with
`bitcoin-cli getblockhash <height>` at the same height.
