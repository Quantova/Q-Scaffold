# Quantova Dev Base Template

A minimal starter template for building on Quantova, a post quantum Layer 1 blockchain. Use this template to scaffold a project that reads chain state, deploys a contract to the Quantova Virtual Machine, and sends signed transactions through the gateway. It targets the live Quantova network Q-test-net-01, whose native asset TQTOV is a test asset.

Quantova's cryptography, virtual machine, contract language, and consensus are built on the NIST post quantum standards, so the keys, signatures, finality, and randomness that secure the network are designed to withstand both classical and quantum attack. Signatures use ML-DSA-65 and key exchange uses ML-KEM-768.

## What this template shows

1. Reading chain state from the gateway with a small client.
2. A QAsset fungible token written in Quanta and compiled to a QVM container.
3. The shape of a deploy transaction, signed with QCore.js and submitted to the gateway.

## The stack in one paragraph

The virtual machine is the QVM, which executes compiled containers on a deterministic register machine, with post quantum signature verification, hashing, and Merkle proof checking as native instructions. Consensus is QORUS. A committee is sampled by sortition each round to attest to a proposed block, and finality is recorded as a single aggregated certificate under ML-DSA-65 keys. The committee is bounded, so the work to finalize a block does not grow with the validator set. Cryptography is Q-Crypto, Quantova's implementation of the NIST post quantum standards, with ML-DSA-65 for signatures, ML-KEM-768 for key exchange, SLH-DSA, SHA-3 with SHAKE, and ChaCha20-Poly1305 for the transport channel. Addresses are Q1 bech32m strings written with a capital Q. The asset is QTOV and its base unit is the Quon, where one QTOV is one million Quon. On Q-test-net-01 the native asset is TQTOV, a test asset. The contract language is Quanta, where assets are linear resources and authority is a capability, so whole classes of vulnerability are caught at compile time. The fungible standard is QAsset and the non fungible standard is QCollectible. The name service is QNS, with domains under a capital Q top level like Jeff.Q.

## Quickstart

```bash
git clone https://github.com/Quantova/Q-Scaffold.git my-quantova-app
cd my-quantova-app
npm install
```

Point the client at a gateway.

```bash
export QUANTOVA_GATEWAY="http://127.0.0.1:8645"
npm run interact
```

Set QUANTOVA_GATEWAY to your gateway endpoint. The gateway URL for the live network Q-test-net-01 is listed in the developer documentation. A local node serves the gateway on port 8645 by default. Transactions are signed for Q-test-net-01 unless QUANTOVA_CHAIN names another chain.

## What is inside

1. `client.js` is a small gateway client built on the QCore.js Client, so every request goes through its transport checks. Every call is an HTTP POST to /v1/<method> with a flat JSON body.
2. `interact.js` reads node info, the chain head, chain parameters, supply, and an optional account balance.
3. `ExampleQAsset.quanta` is a QAsset fungible token written in Quanta.
4. `deploy.js` builds a deploy transaction from the compiled contract, signs it with QCore.js, submits it to the gateway once QUANTOVA_SUBMIT is set to yes, records the attempt in your own `~/.quantova` directory so a rerun never pays twice, and refuses to sign when it could not prove the deployment unless you pass `--accept-unconfirmed`.
5. `finality-pin.json` holds the genesis hash and validator rosters you trust, which `deploy.js` uses to prove the deployment final. See `deploying.md`.
6. `.gitignore` keeps `node_modules`, `build`, key and seed files and env files out of git.
7. `getting-started.md`, `interacting.md`, `deploying.md`, and `project-structure.md` are the guides.

## The gateway

The gateway is an HTTP POST to /v1/<method> with a flat JSON body. The methods are node_info, head, validators, chain_params, get_account, get_transaction, submit_transaction, get_block, supply, get_container, get_storage, and get_events. The full reference is in the developer documentation.

## The SDK

The client SDK is the QCore family. QCore.rs is the Rust core. QCore.js is published on npm as @quantovainc/qcore. QCore.py is the Python binding. Use QCore.js for key management and for signing transactions with ML-DSA-65. This template pins @quantovainc/qcore 0.11.2 exactly, with a lockfile. Signing for Q-test-net-01 also needs the network genesis pinned in `finality-pin.json`, because the chain only accepts transactions signed over its genesis.

## Conventions this template follows

1. Addresses are Q1 bech32m strings written with a capital Q. There are no 0x addresses.
2. Amounts are denominated in Quon, and one QTOV is one million Quon. Divide a Quon amount by one million to read QTOV.
3. Reads and submissions go through the gateway over HTTP POST to /v1/<method>.
4. Transactions are signed locally with an ML-DSA-65 key using QCore.js, then submitted with submit_transaction.
5. A recorded transaction is included. Value is settled on QORUS finality, and a finalized block does not reorg.

## Links

1. Website https://quantova.org
2. Developer documentation, listed on the website
3. Developer content, the developer-content repository
4. Consensus specifications, the consensus-specs repository
5. Security policy and how to report, the security documentation repository

## Security

The Quantova stack has been independently audited by [NioLabs](https://niolabs.io), and the Quantova cryptography and chain are covered by a live public bug bounty with [HackenProof](https://hackenproof.com/programs/quantova) where independent security researchers continue to test the code for rewards. The chain is at testnet.

## License

Quantova Inc, 2026. See LICENSE.
