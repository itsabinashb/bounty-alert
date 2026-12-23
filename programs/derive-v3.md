# Derive v3

- Page: https://immunefi.com/bug-bounty/derive-v3/scope/
- Max bounty: $250,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium, smart_contract - low
- End date: (none)

## Assets in scope (30)

- [smart_contract] https://arbiscan.io/address/0x77b7787a09818502305C95d68A2571F090abb135 — DRV on Arbitrum (proxy)
- [smart_contract] https://basescan.org/address/0x0eCA5fA53b2951F78E916C9B29F45C8D909F1cb2 — cbBTC adapter (TokenOFTAdapter) (proxy)
- [smart_contract] https://basescan.org/address/0x591382db5d153BE499e9b9694b4fB43530f2FeE7 — WETH adapter (TokenOFTAdapter) (proxy)
- [smart_contract] https://basescan.org/address/0x9d0E8f5b25384C7310CB8C6aE32C8fbeb645d083 — DRV on Base (proxy)
- [smart_contract] https://etherscan.io/address/0x0762365e088Fb8D285b295d782BB7b23690713e2 — HYPE hub OFT (OFTToken18) (proxy)
- [smart_contract] https://etherscan.io/address/0x0BE350083E2b8Cd328Ef403DA7a2E6478bcF1Ba8 — SlowDeposit escrow implementation
- [smart_contract] https://etherscan.io/address/0x13FD17b60735Be034b874E31Ef4aeD2cd613c9F9 — FXRP hub OFT (OFTToken6) (proxy)
- [smart_contract] https://etherscan.io/address/0x2e3023ca882Ee359EBfa69b740bE318dF1B5cD7c — cbBTC hub OFT (OFTToken8) (proxy)
- [smart_contract] https://etherscan.io/address/0x2e7dF4fAf35a1599979C7E764444e112d936ec42 — SpotVault (proxy)
- [smart_contract] https://etherscan.io/address/0x515cFd2EaD10c174bA42AbeCf630945FFB27189A — DividendsV2
- [smart_contract] https://etherscan.io/address/0x7c743D79C9C595cE332314503d84cBBb4E85FA63 — WithdrawalOutbox (proxy)
- [smart_contract] https://etherscan.io/address/0x86e5C346f2F6A221b2bEaE428848FB84AF96F277 — WeeklyDrip
- [smart_contract] https://etherscan.io/address/0xA20f87a5443E3Be4925109cA189134c825932560 — WithdrawFactory escrow implementation
- [smart_contract] https://etherscan.io/address/0xB1D1eae60EEA9525032a6DCb4c1CE336a1dE71BE — DRV on Ethereum (proxy)
- [smart_contract] https://etherscan.io/address/0xB8B9bE9497811B11B7a7b93Eb446b5e73F8732ff — SlowDeposit
- [smart_contract] https://etherscan.io/address/0xD21D1D05a980503c9682C9802860Ea363eFE35cA — stDRV (proxy)
- [smart_contract] https://etherscan.io/address/0xD903EE77c30d435f0d833b084eD878eA0F85737E — WETH hub OFT (OFTToken18) (proxy)
- [smart_contract] https://etherscan.io/address/0xE366CcA474968e33b777E13905829A3b800CFAD3 — OnchainActionManager (proxy)
- [smart_contract] https://etherscan.io/address/0xFec48bBC648bd2284520d862Ec67fc68F709915e — WithdrawFactory
- [smart_contract] https://etherscan.io/address/0xb5EaD284CD00fD0EB37E84327a4ee781172A07D6 — wSOL hub OFT (OFTToken9Seeded) (proxy)
- [smart_contract] https://etherscan.io/address/0xc2908Db337AA16fB22b01bd4e8fF91460b23fF4B — jitoSOL hub OFT (OFTToken9Seeded) (proxy)
- [smart_contract] https://etherscan.io/address/0xd330145C17fB6EF2a21ACf1275Ce683A305F58BB — VerifiableApp (proxy)
- [smart_contract] https://flare-explorer.flare.network/address/0x8F8c29B0271D4c60435DaF148df4a84edcB21c98 — FXRP adapter (TokenOFTAdapter) (proxy)
- [smart_contract] https://hyperevmscan.io/address/0x1E0470Ef72d029Bdc87D3B8543Fb62fc04db9670 — HYPE adapter (NativeTokenOFTAdapter) (proxy)
- [smart_contract] https://hyperevmscan.io/address/0x9628BBa16DB41EA7fe1FD84f9CE53bC27c63f59b — DRV on HyperEVM (proxy)
- [smart_contract] https://optimistic.etherscan.io/address/0x33800De7E817A70A694F31476313A7c572BBa100 — DRV on Optimism (proxy)
- [smart_contract] https://robin.etherscan.io/address/0x3d1a9Bb61210e2d996D770038Adc9769271f30Bf — DRV on Robinhood (proxy)
- [smart_contract] https://solscan.io/account/46KaqgEC2gkZPQaZF1x71z8G2SiAGyezZ5aTu1dr4tYf — Derive OFT program (SOL + jitoSOL)
- [smart_contract] https://solscan.io/account/9aeaRHgETzGgd4c7i13eMte5ZMMceRi1n2Veegk3ZEJF — jitoSOL OFT store
- [smart_contract] https://solscan.io/account/9iPYJoMdWyQsYw5xB2v5heqPNZL2w13xUecaMeRpxRZJ — wSOL OFT store

## Asset notes

(none)

## Impacts in scope (12)

- [smart_contract] Critical: Bridged tokens or DRV minted or released on one chain without the matching lock or burn on the other
- [smart_contract] Critical: Direct theft of user funds held in SpotVault, the deposit or withdrawal escrows, or the OFT adapters and stores, or of balances recorded in the VerifiableApp state, other than unclaimed yield. Losses that result from risk parameter choices (margin, haircuts, caps, auction parameters, feed configuration) or from trading and liquidation working as designed are not theft. A report must show a bug in a listed contract or in the zk program.
- [smart_contract] Critical: Permanent freezing of user funds: a deposit, withdrawal or bridge transfer that can't be recovered by any means, even with a contract upgrade or an owner action
- [smart_contract] Critical: Protocol insolvency: because of a bug, SpotVault holds less of an asset than the protocol's own accounting requires for the accepted VerifiableApp state. Losses handled by the liquidation and insolvency process (Expected behaviour) are not insolvency. Rounding dust, and deposits or withdrawals still in flight (not yet reflected in both SpotVault and the accepted state), don't count either.
- [smart_contract] Critical: The zk program proves, and the VerifiableApp accepts, a state transition that moves or freezes another user's funds, or creates a balance, without the signed action or deposit that authorises it. A transition that breaks a protocol rule without one of these effects is not a Critical under this impact.
- [smart_contract] High: A bug in a listed contract stops users from queueing a forced withdrawal (an L1 withdrawal through OnchainActionManager), or stops clearBatchSubmitter from opening batch submission after the submitter stall timeout, for at least 14 days.
- [smart_contract] High: Temporary freezing of user funds: deposits, withdrawals or bridge transfers blocked for at least 7 days. A block that only a contract upgrade or an owner action can lift counts as at least 7 days. A guardian pause, a guardian bucket refill and the WithdrawalOutbox throttle working as designed are not a freeze.
- [smart_contract] High: Theft of stDRV dividends (DividendsV2) or WeeklyDrip rewards by an address not entitled to them
- [smart_contract] High: stDRV dividends or WeeklyDrip rewards that can't be claimed without a contract upgrade or an owner action
- [smart_contract] Medium: A function users need to deposit, withdraw, bridge or claim runs out of gas because of data an attacker can grow
- [smart_contract] Medium: An attacker, with no profit, blocks other users' deposits, withdrawals, bridge transfers or claims for at least 24 hours and less than 7 days. A transaction that fails once and succeeds on retry is not in scope.
- [smart_contract] Low: stDRV, DividendsV2 or WeeklyDrip pay a user less than the amount the contract's own accounting gives that user, without loss of principal

## Impact notes

- Funds means assets held by or bridged through the listed contracts, including balances recorded in the VerifiableApp state.
- Permanent means it can't be undone by any means, even with a contract upgrade or an owner action.
- Impacts are assessed on the contracts deployed at the listed addresses, and on the zk program whose verification key matches `programVKey()` on the mainnet VerifiableApp. An eligible testnet finding under item 3 of "Proof of concept and testnet rules" is assessed as if that version ran on mainnet.

## Rewards

- [smart_contract] Critical: maxReward=$250,000, minReward=$20,000, rewardCalculationPercentage=10, rewardModel=range
- [smart_contract] High: maxReward=$20,000, minReward=$2,000, rewardModel=range
- [smart_contract] Medium: fixedReward=$2,000, rewardModel=fixed
- [smart_contract] Low: fixedReward=$1,000, rewardModel=fixed

## Reward notes

Critical and High impacts that put funds at risk pay 10% of the funds directly affected, within the range of their severity. The funds directly affected are the funds that can leave the listed contracts before the WithdrawalOutbox throttle and a guardian pause stop them, counting 6 hours from the first malicious transaction to the pause. For freezing impacts, the funds affected are the funds frozen. An attack that Derive's automatic invariant pause would stop before any funds leave is still paid as a Critical, at the Critical minimum (USD 20,000). For a state transition the VerifiableApp should have rejected, the funds affected are those the accepted state transition would let the attacker move or freeze on mainnet when the report is submitted. Funds are counted at the date and time the report is submitted. For repeatable attacks, the first attack counts in full, and each repeat within 24 hours of the previous one counts with a 50% reduction (the second at 50%, the third at 25%, and so on), within the 6 hours above. Rewards are paid in USDC on Ethereum. Where the generic reward calculation shown above differs, this section applies. This program follows the Primacy of Rules: it runs strictly under the terms on this page.

## Out of scope (program-specific)

- Everything on the Derive chain (957), including DRV, stDRV and the legacy Solana receivers there. That chain is cut off from all bridges.
- Contracts not listed in Assets in Scope are out of scope, including all Derive v2 contracts and the TSA contracts.
- Third-party contracts: Succinct's SP1 verifier gateway, and the LayerZero endpoints, message libraries, DVNs and executors. Failures of LayerZero or Succinct components are out of scope unless the report shows how the failure puts funds held by the listed contracts at risk, lets Derive reduce that exposure, and is the first notice of the issue.
- Attacks that need a trusted role to act maliciously or to be compromised are out of scope: the owner (the governance Safes and the Timelock), the guardian and the pausers of the WithdrawalOutbox, the batch submitter, the sequencer, the prover, the keepers, the feed signers and feed providers, the LayerZero OApp owners and delegates (including the DVN configuration they set), the DRV minter roles, the upgrade authority of the Solana OFT program, and the funders of DividendsV2 and WeeklyDrip. A bug that lets anyone else act as one of these roles is in scope.
- Vault curators are trusted with the funds in the vaults they curate, including curators who created the vault themselves. Losses a curator causes to that vault's depositors are out of scope, for example through bad trades or by manipulating the share price when a deposit or withdrawal is settled. A bug that lets anyone else use a curator's powers, or that puts funds outside that vault at risk, is in scope.
- Off-chain components are out of scope: the sequencer, prover servers, keepers and frontends. A valid report shows a root cause in a listed contract or in the zk program. A bug in a listed contract or the zk program is in scope even when its impact completes off-chain. The zk program itself is tested through testnet.
- Findings in a testnet version of the zk program that is neither the mainnet version nor an audited release candidate, as defined in item 3 of "Proof of concept and testnet rules" in the Overview.
- Price moves: reports that rely on price moves must use moves that live markets can produce, shown on a fork of the production system with the deployed feeds. Instantaneous moves of many times the price, or unlimited leverage that the margin rules don't allow, are out of scope.
- Any denial-of-service (DoS or DDoS) attack on testnet or its infrastructure: transaction, order or action flooding, spam, or load on the sequencer, prover, RPCs or APIs.
- Any testing on mainnet. Participants found testing against mainnet will be disqualified from the program.
- Known issues: a bug Derive already knew about or had fixed before the report was submitted, including a fix not yet deployed, when Derive shows dated evidence of it.

__Expected behaviour__

The behaviour below is expected and is not a vulnerability on its own. A report that shows one of these mechanisms reaching a listed impact remains in scope.

- Liquidation is a Dutch auction (StartAuction and bid ops). Short feed dips can start auctions, and they recover.
- Withdrawals are blocked for accounts in auction, and any balance change ends the auction.
- Withdrawals are throttled and queued, payouts can be paused, and the guardian can refill buckets.
- An L1 withdrawal that fails the risk check, or runs when feeds are missing, is skipped and the funds stay in the account.
- Transfers between risk universes go through an insolvency gate.
- Owner powers: setRoot, setVKey, setVerifier, setBatchSubmitter and setSubmitterStallTimeout (up to 28 days).
- The submitter stall timeout is 28 days. After clearBatchSubmitter, a batch still needs a valid proof. The availability of a prover is not a contract bug.
- Rounding dust.
- Supply, borrow and open-interest caps. A cap that is reached, including by an attacker depositing or opening positions with their own funds, blocks more deposits or positions until capacity is free, and is not the Medium griefing impact. A bug in how a cap is counted remains in scope. A universe freeze and loss socialization also block or reduce withdrawals by design.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

Exception to the default rules: black-box testing of the zk program on Derive's Sepolia testnet is allowed, without denial of service. This applies only to the six testnet contracts listed in the Overview and to the testnet API. All other testing must be done on local forks.

## Known issues (1)

- The WithdrawalOutbox throttle can be used up by cycling funds, which delays other users' withdrawals until the throttle refills. (https://docs.derive.xyz/)
