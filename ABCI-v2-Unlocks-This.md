This is a curated list of use-cases that ABCI++ unlocks for application builders. To recall, ABCI++ is a codename for ABCI `v2`, released in CometBFT [v0.38](https://github.com/cometbft/cometbft/releases/tag/v0.38.0), and integrated in [Cosmos SDK v0.50](https://github.com/cosmos/cosmos-sdk/releases/tag/v0.50.0-rc.1).

**This page is WIP.**

## Decentralized oracle prices



## Optimistic block execution

Briefly, this is the ability of the application to execute a block before that block is finalized. _Without_ optimistic execution, the normal flow is (1) CometBFT finalizes a block, then (2) the application executes that block, and finally (3) the application gives control back to CometBFT. These 3 steps execute in a sequence. _With_ optimistic execution, roughly speaking, steps (1) and (2) can run in parallel with one another. This enables shorted block production times.

Optimistic block execution is an optimization feature, and is in the same spirit as [speculative execution](https://en.wikipedia.org/wiki/Speculative_execution) from conventional computing fields (eg databases, computer architecture).

The SDK team describes this feature in more detail [here](https://medium.com/the-interchain-foundation/optimistic-execution-landing-in-the-cosmos-sdk-a28fc72af650) for SDK release v0.50.

## Threshold Decryption for Mempool Privacy

https://eprint.iacr.org/2022/898


## Further references

[RFC 013: ABCI++](https://github.com/cometbft/cometbft/blob/v0.38.0-alpha.1/docs/rfc/tendermint-core/rfc-013-abci++.md#rfc-013-abci): The first RFC that proposed ABCI++ has a very [good table](https://github.com/cometbft/cometbft/blob/v0.38.0-alpha.1/docs/rfc/tendermint-core/rfc-013-abci%2B%2B.md#short-list-of-blocked-features--scaling-improvements-with-required-abci-phases) describing improvements that ABCI++ unlocks.