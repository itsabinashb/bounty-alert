# Aleo

- Page: https://immunefi.com/bug-bounty/aleo/scope/
- Max bounty: $30,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Blockchain/DLT
- PoC required for: blockchain_dlt - critical, blockchain_dlt - high
- End date: (none)

## Assets in scope (3)

- [blockchain_dlt] https://github.com/aleo-labs-protocol/leo — Leo compiler
- [blockchain_dlt] https://github.com/aleo-labs-protocol/snarkOS — snarkOS
- [blockchain_dlt] https://github.com/aleo-labs-protocol/snarkVM — snarkVM

## Asset notes

- For snarkVM and snarkOS, the code in scope is the latest release tag deployed on mainnet, including credits.aleo. At relaunch this is v4.13.1. v5.0.0 enters scope when it is released, with its consensus version activating on mainnet at block height 24,602,000.
- For the Leo compiler, the code in scope is the latest leo-lang release (v4.4.6 on 1 December 2026). Only a miscompilation that puts funds in a deployed program at risk is in scope, rated at the severity of that loss.
- Code on the staging branch that is not in a release tag is out of scope. Tagged code is in scope once its mainnet activation height is set.

## Impacts in scope (10)

- [blockchain_dlt] Critical: Double spend or replay of a settled transaction
- [blockchain_dlt] Critical: Exposing private records, or linking a private transaction to its recipient, at the protocol level
- [blockchain_dlt] Critical: Permanent chain split that needs a hard fork
- [blockchain_dlt] Critical: Permanent freezing of funds that needs a hard fork
- [blockchain_dlt] Critical: Proof soundness break, such as a verifier accepting an invalid or forged proof
- [blockchain_dlt] Critical: Theft of funds
- [blockchain_dlt] Critical: Unauthorized minting, or inflation of total supply
- [blockchain_dlt] High: Chain split or network partition
- [blockchain_dlt] High: Corruption of node state
- [blockchain_dlt] High: Remote code execution on nodes, provers, sequencers or other protocol infrastructure

## Impact notes

These are the only impacts in scope. A report must demonstrate one of them.

High impacts count only when a non-privileged actor causes them and the protocol can't resolve them alone: recovery needs a coordinated upgrade, a restart or manual intervention.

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
| Critical | Theft of funds; double spend or replay; unauthorized minting or inflation; proof soundness break | 10% of funds directly at risk, from 10,000 to 30,000. Proof soundness breaks and unbounded minting pay 30,000. |
| Critical | Permanent freezing of funds that needs a hard fork | 10% of funds frozen, from 10,000 to 30,000 |
| Critical | Exposing private records, or linking a private transaction to its recipient, at the protocol level | 10,000 to 30,000. 30,000 when the attacker can expose any record or link any transaction on their own; 10,000 when the attack needs regularly occurring conditions that the attacker can't create alone. |
| Critical | Permanent chain split that needs a hard fork | 10,000 |
| High | Chain split or network partition; remote code execution on nodes, provers, sequencers or other protocol infrastructure; corruption of node state | 5,000 to 10,000. 10,000 for remote code execution on a validator or a chain split among validators; 5,000 for the other High impacts. |

- Critical ranges from USD 10,000 to 30,000, and High from USD 5,000 to 10,000.
- Repeated triggers of one vulnerability count as one report.
- The terms published at submission time apply. Rewards may be revised upward.
- Attacks that need a Byzantine minority are out of scope.

__Definitions__

- **Non-privileged actor:** anyone without validator signing keys, node operator access (including the REST JWT token), or governance or multisig keys. Users, delegators, provers, peers and program deployers are non-privileged.
- **Byzantine minority:** validators that together hold less than 1/3 of stake and deviate from the protocol. Attacks that need 1/3 of stake or more are out of scope.
- **Operator action:** anything beyond running the current release unchanged: an upgrade, a manual restart, a resync or a configuration change.
- **Funds directly at risk:** what an attacker could steal, mint or freeze on mainnet at submission time, not the amount moved in the PoC.

__Proof of Concept__

A working PoC is required for every report.

- Use the release tag in scope, with the consensus version active on mainnet, or scheduled with its activation height set.
- Network impacts: run a local devnet of at least four validators (snarkOS devnet.sh), with honest nodes unmodified. Report block heights and times before, during and after the attack.
- Value impacts: show an unmodified verifier or VM accepting the invalid proof, transaction or state change. Unit tests count when they call production code paths.
- Never test on mainnet or the public testnet. Theoretical claims, and tool or AI output without a working PoC, are closed.

__Reward Payment Terms__

Payouts are handled by the Aleo team directly and are denominated in **USD**. Rewards are paid in **USDCx** on **Aleo** at the USD amount, within 14 days of confirmation. KYC is required.

## Out of scope (program-specific)

- Impacts not listed in this program, including all Medium and Low impacts
- Code not in the release tag, or behind a consensus version not yet scheduled on mainnet
- The REST API: resource exhaustion, rate limits, and checks on endpoints that need the JWT token. Remote code execution or ledger corruption through REST stays in scope.
- Denial of service by volumetric flooding or peer-slot exhaustion, or that only drops the attacker's own connections
- Crash or resource exhaustion of a single non-validator node
- Prover availability and prover rewards, when block production is not affected
- Logic errors in user programs, including Leo programs, when the VM behaves as specified
- Tests, benches, examples, dev or test features, and CLI developer commands
- Attacks that need a Byzantine minority or 1/3 of stake or more, validator keys or node operator access
- Non-production network setups. In production, validators accept P2P connections only from trusted peers, and BFT connections only from committee members.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (0)

(none)
