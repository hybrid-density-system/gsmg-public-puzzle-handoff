# GSMG public puzzle and chain evidence

Snapshot checked at **2026-12-08T18:22:40Z** on Bitcoin mainnet.

GSMG published the [original puzzle](https://gsmg.io/puzzle). The [public archive](https://gsmg-archive.org/) links its original prize address, `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe`.

## Two outputs from the later split

[Transaction `88cdb3cdca12b471551b1b26188508a14ca5fd8a415223ffb7c190381c9b9df3`](https://blockstream.info/tx/88cdb3cdca12b471551b1b26188508a14ca5fd8a415223ffb7c190381c9b9df3) confirmed in block 840725. [Both outputs were unspent](https://mempool.space/tx/88cdb3cdca12b471551b1b26188508a14ca5fd8a415223ffb7c190381c9b9df3) when checked.

| Output | Role | Address | BTC |
| --- | --- | --- | ---: |
| `:0` | Separate halving recipient | `17ucy1K9ZUAaoY6JVtM932W9jUp5LXfyHa` | 1.25000000 |
| `:1` | Original prize address | `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe` | 1.25324300 |

## What the snapshot records

- [Original prize address](https://blockstream.info/address/1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe): 133 confirmed unspent outputs totaling **1.25659880 BTC**.
- [Separate halving recipient](https://blockstream.info/address/17ucy1K9ZUAaoY6JVtM932W9jUp5LXfyHa): 46 confirmed unspent outputs totaling **3.75057193 BTC**.
- [Earlier split transaction](https://blockstream.info/tx/2aa9a4a90be819d5122d70c993280785a0508f163521e7b38cebb4db0b071b13) at block 630001.

## October 29 address receipt

The saved receipt records **57.69102967 BTC confirmed** at a separate public Bitcoin address on October 29, 2026. [57 BTC address receipt](57_BTC_ADDRESS_RECEIPT_20261029.md)

## Files

- [GSMG walkthrough PDF](output/pdf/GSMG_Visual_Source_Walk_Public.pdf) with Ara’s 21 steps in source order, artwork observations, and public transaction evidence.
- [Chain evidence JSON](chain_evidence.json) with exact output indexes, balances, and source links.
- [Public ZIP](GSMG_PUBLIC_PUZZLE_HANDOFF_20261208.zip) with the snapshot and its file checksums.
- [Short post text](POST_TEXT.txt) for sharing this repository.
- [SHA-256 checksums](SHA256SUMS.txt) for the published files.
