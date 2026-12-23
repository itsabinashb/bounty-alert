# Aleo

- Page: https://immunefi.com/bug-bounty/aleo/scope/
- Max bounty: $30,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Blockchain/DLT
- PoC required for: blockchain_dlt - critical, blockchain_dlt - high
- End date: (none)

## Assets in scope (2)

- [blockchain_dlt] https://github.com/aleo-labs-protocol/snarkOS — snarkOS
- [blockchain_dlt] https://github.com/aleo-labs-protocol/snarkVM — snarkVM

## Asset notes

- For snarkVM and snarkOS, the code in scope is the latest release tag deployed on mainnet, including credits.aleo.
- Code on the staging branch that is not in a release tag is out of scope. Tagged code is in scope once its mainnet activation height is set.

## Impacts in scope (10)

- [blockchain_dlt] Critical: Double spend or replay of a settled transaction
- [blockchain_dlt] Critical: Exposing private records, or linking a private transaction to its recipient, at the protocol level
- [blockchain_dlt] Critical: Permanent chain split that needs a hard fork
- [blockchain_dlt] Critical: Permanent freezing of funds that needs a hard fork
- [blockchain_dlt] Critical: Proof soundness break: protocol verification accepts a forged proof into canonical state, or a program deployed on mainnet relies on an opcode that accepts one
- [blockchain_dlt] Critical: Theft of funds
- [blockchain_dlt] Critical: Unauthorized minting, or inflation of total supply
- [blockchain_dlt] High: Chain split or network partition among validators
- [blockchain_dlt] High: Corruption of validator node state
- [blockchain_dlt] High: Remote code execution on nodes, provers, sequencers or other protocol infrastructure

## Impact notes

These are the only impacts in scope. A report must demonstrate one of them.

High impacts count only when a non-privileged actor causes them and the protocol can't resolve them alone: recovery needs a coordinated upgrade, a restart or manual intervention. Client-based attacks are not included: effects limited to non-validator clients are out of scope. Remote code execution on a client or prover is the only exception, and it does not need to meet the recovery requirement.

## Rewards

- [blockchain_dlt] Critical: maxReward=$30,000, minReward=$10,000, rewardCalculationPercentage=10, rewardModel=range
- [blockchain_dlt] High: maxReward=$10,000, minReward=$5,000, rewardModel=range

## Reward notes

__Rewards by Threat Level__

Rewards are distributed according to the impact demonstrated by the report.

- **Critical:** direct, irreversible loss or creation of value, or a violation of the system's core security guarantees.
- **High:** an attack by a non-privileged actor that breaks network operation or node security and cannot be resolved by the protocol alone. Recovery requires a coordinated upgrade, restart, or manual intervention.

| Severity | Impact | Reward (USD) |
|---|---|---|
| Critical | Theft of funds; double spend or replay; unauthorized minting or inflation; proof soundness break | 10% of funds directly at risk, from 10,000 to 30,000. Protocol-level proof soundness breaks, and unbounded minting of Aleo credits, USDCx or assets bridged to Aleo through Hyperlane, pay 30,000. |
| Critical | Permanent freezing of funds that needs a hard fork | 10% of funds frozen, from 10,000 to 30,000 |
| Critical | Exposing private records, or linking a private transaction to its recipient, at the protocol level | 10,000 to 30,000. 30,000 when the attacker can expose any record or link any transaction on their own; 10,000 when the attack needs regularly occurring conditions that the attacker can't create alone. |
| Critical | Permanent chain split that needs a hard fork | 10,000 |
| High | Chain split or network partition among validators; remote code execution on nodes, provers, sequencers or other protocol infrastructure; corruption of validator node state | 5,000 to 10,000. 10,000 for remote code execution on a validator or a chain split among validators; 5,000 for the other High impacts. |

- Critical ranges from USD 10,000 to 30,000, and High from USD 5,000 to 10,000.
- Repeated triggers of one vulnerability count as one report.
- The terms published at submission time apply. Rewards may be revised upward.
- Attacks that need a Byzantine minority are out of scope.

__Definitions__

- **Non-privileged actor:** anyone without validator signing keys, node operator access (including the REST JWT token), or governance or multisig keys. Users, delegators, provers, peers and program deployers are non-privileged.
- **Byzantine minority:** validators that together hold less than 1/3 of stake and deviate from the protocol. Attacks that need validators holding 1/3 of stake or more to deviate from the protocol are out of scope.
- **Chain split:** validators commit different blocks at the same height.
- **Network partition:** validators are divided into groups that can no longer communicate or reach consensus with each other.
- **Non-validator client:** a node that follows the chain without taking part in consensus.
- **Operator action:** anything beyond running the current release unchanged: an upgrade, a manual restart, a resync or a configuration change. Restarting or resyncing an individual client does not meet the recovery requirement for High.
- **Protocol-level proof soundness break:** the verification that validators run on transactions and blocks accepts a forged proof into canonical state, meaning state committed in a block. A forged proof is one that verifies although no valid witness for its statement was used. A forged proof accepted only by an opcode that a program calls is a program-level break, even though validators run that opcode.
- **Program-level proof soundness break:** an opcode that programs call to verify proofs accepts a forged proof. It qualifies only when a program deployed on mainnet at submission time uses that opcode and an attacker can reach the call. A program that the attacker deployed or controls does not count.
- **Unauthorized minting:** creating credits, or units of a deployed program's token, that the program's deployed code would not allow if the VM ran it correctly. A bug in a program's own code, including the USDCx and Hyperlane programs, is a logic error in a user program and is out of scope. Minting a token that the attacker created or controls is not unauthorized minting.
- **Funds directly at risk:** what an attacker could steal, mint or freeze on mainnet at submission time, not the amount moved in the PoC.

__Proof of Concept__

A working PoC is required for every report.

- Use the release tag in scope, with the consensus version active on mainnet, or scheduled with its activation height set.
- Network impacts: run a local devnet of at least four validators (snarkOS devnet.sh), with honest nodes unmodified. Report block heights and times before, during and after the attack.
- The production topology is mandatory. The attack can't depend on access to a validator's REST API, untrusted validator peers, modified honest nodes, or any other configuration not used in production. The production setup is the one documented in the README of the [snarkOS release](https://github.com/aleo-labs-protocol/snarkOS/releases) in scope, under Port Configuration and Run an Aleo Node: validators keep the REST API disabled, accept peer connections only from their trusted peers and the bootstrap nodes, and accept BFT connections only from committee members. The development settings that devnet.sh applies, such as development keys and activation heights, are allowed, but the attack can't rely on the development keys. devnet.sh also starts validators with the REST API enabled and makes its clients trusted peers of the validators, the role a validator's own core clients have in production: keep those clients unmodified, run the attacker's node as an extra client or prover connected only to them, never to a validator, and use a validator's REST API only to read results.
- Value impacts (theft, double spend or replay, unauthorized minting or inflation, program-level proof soundness breaks, and permanent freezing): show an unmodified verifier or VM accepting the invalid proof, transaction or state change. For permanent freezing, show the unmodified VM or ledger rejecting the valid transactions that should move the funds. Unit tests count when they call production code paths.
- Value impacts also need demonstrated mainnet exposure. The report names the affected programs, assets, accounts or records, and states the funds directly at risk at submission time, with the block height used. Where amounts are private, an estimate from public data is enough if the report shows how it was calculated. For code in scope that is scheduled but not active yet, state the funds that would be directly at risk on mainnet at that block height if it were active. With no funds directly at risk under this rule, a value impact is not met.
- Protocol-level proof soundness breaks, privacy impacts, network impacts and remote code execution don't need a funds figure. For a protocol-level proof soundness break, show the forged proof accepted by the unmodified code path that validators use to verify a transaction or block and add it to the ledger, in a test or on a local devnet.
- Never test on mainnet or the public testnet. Theoretical claims, and tool or AI output without a working PoC, are closed.

__Goodwill Payments__

Goodwill payments are outside the reward table. A goodwill payment does not mean that a report met an impact in scope, and it does not set a precedent for other reports.

__Reward Payment Terms__

Payouts are handled by the Aleo team directly and are denominated in **USD**. Rewards are paid in **USDCx** on **Aleo** at the USD amount, within 14 days of confirmation. KYC is required.

## Out of scope (program-specific)

- Impacts not listed in this program, including all Medium and Low impacts
- Known issues, whether Aleo published them or kept them private
- Code not in the release tag, or behind a consensus version not yet scheduled on mainnet
- The REST API: resource exhaustion, rate limits, and checks on endpoints that need the JWT token. Remote code execution through the REST API of a client or prover, using endpoints that don't need the JWT token, and corruption of validator node state through a client's REST API, stay in scope.
- Denial of service by volumetric flooding or peer-slot exhaustion, or that only drops the attacker's own connections
- Client-based attacks: effects limited to non-validator clients, such as a crash, resource exhaustion, a stalled sync or a wrong local ledger. Remote code execution on a client or prover stays in scope.
- Block delays that end without operator action, including a stall that lasts only while the attacker keeps sending messages
- Attacks that need a majority of validators, by stake, to be offline first, unless the report shows a non-privileged actor causing that outage
- Prover availability and prover rewards, when block production is not affected
- Logic errors in user programs, including Leo programs, when the VM behaves as specified
- Proof verification opcodes that no program deployed on mainnet uses at submission time
- Tests, benches, examples, dev or test features, and CLI developer commands
- Attacks that need validators that deviate from the protocol (a Byzantine minority, or 1/3 of stake or more), validator keys or node operator access
- Attacks that depend on a configuration not used in production, as described under Proof of Concept in the Rewards section

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (0)

(none)
