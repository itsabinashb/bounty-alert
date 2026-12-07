# Audit Comp | Intmax V3

- Page: https://immunefi.com/bug-bounty/audit-comp-intmax-v3/scope/
- Max bounty: $21,000
- KYC required: no
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium
- End date: 2026-12-20T23:00:00.000Z

## Assets in scope (4)

- [smart_contract] https://github.com/immunefi-team/audit-comp-intmax-v3-plonky2/tree/47cd45fddb4e9d25989b28e4241029f4f9d22f32/mle/contracts/src — On-chain MLE/WHIR verifier: PinnedMleVerifierV2, MleVerifierV2 and the contracts they import, including the 2 generated constant files; the legacy V1 contracts in this folder are out of scope
- [smart_contract] https://github.com/immunefi-team/audit-comp-intmax-v3-zkp/tree/8a126b9584c7ec010b18515eb5615dba8fa643f4/contracts/src — Solidity contracts: IntmaxRollup, ChannelSettlementManager, ChannelSettlementVerifier, CloseFundingMaterializer, BlobKZGVerifier, SafeERC20 and IPinnedMleVerifierV2
- [smart_contract] https://github.com/immunefi-team/audit-comp-intmax-v3-zkp/tree/8a126b9584c7ec010b18515eb5615dba8fa643f4/src/circuits — Plonky2 ZK circuits (balance, channel, validity, withdraw) and their witness generators, test-only code excluded
- [smart_contract] https://github.com/immunefi-team/audit-comp-intmax-v3-zkp/tree/8a126b9584c7ec010b18515eb5615dba8fa643f4/src/regev/transfer_stark.rs — Plonky3 AIRs for channel transfers, channel updates, withdrawal claims and balance refresh

## Asset notes

__Assets in scope__

The competition covers two repositories, frozen at the commits below. Researchers review Immunefi's copies, which are identical to the client's code at those commits.

- **intmax3-zkp** at commit 8a126b9584c7ec010b18515eb5615dba8fa643f4 ([repository](https://github.com/immunefi-team/audit-comp-intmax-v3-zkp/tree/8a126b9584c7ec010b18515eb5615dba8fa643f4)):
  - `contracts/src`: the 7 Solidity contracts;
  - `src/circuits`: the Plonky2 circuits and their witness generators, excluding test-only code (`channel/e2e_flow.rs`, `validity/block_hash_chain/nofn_attack.rs`, `test_utils` and the `test_fixture` modules);
  - `src/regev/transfer_stark.rs`: the Plonky3 AIRs.
- **intmax-plonky2** at commit 47cd45fddb4e9d25989b28e4241029f4f9d22f32 ([repository](https://github.com/immunefi-team/audit-comp-intmax-v3-plonky2/tree/47cd45fddb4e9d25989b28e4241029f4f9d22f32)), the submodule `contracts/lib/polygon-plonky2` that intmax3-zkp pins at the commit above:
  - the on-chain MLE/WHIR verifier in `mle/contracts/src`: PinnedMleVerifierV2, MleVerifierV2 and the contracts they import, including the generated constant files `generated/MleWhirV2.sol` and `generated/WhirProfilesV2.sol`.

The code in scope is about 29,900 nSLOC: 20,942 in intmax3-zkp (72 files) and 8,937 in the verifier (22 files, not counting the 2 generated constant files).

__Code the in-scope code uses__

The following code is in scope only where in-scope code uses it:

- `src/falcon_sig`, `src/poseidon_sig/list.rs`, `src/regev/hash_sig.rs`, `src/constants.rs`, `src/utils`, `src/common` and `src/ethereum_types`, where an in-scope circuit or `state_update_verifier.rs` uses it;
- the Regev encryption layer (`src/regev/encrypt.rs`, `keys.rs`, `params.rs`, `mod.rs`) and `vendor/regev-plonky3-5495eda`, where `transfer_stark.rs` or `state_update_verifier.rs` uses it;
- INTMAX's own patches to Plonky3 0.5.3 in `vendor/` (in p3-fri and p3-merkle-tree). Upstream Plonky3 code INTMAX did not change is out of scope.

__Contracts that hold funds__

- `IntmaxRollup.sol`: every channel's deposits (ETH and the ERC-20 tokens the deployer registers), the block producers' bonds, and credited payouts waiting to be pulled.
- `ChannelSettlementManager.sol`: one per channel; it holds a closed channel's ETH and tokens, pulled from the rollup, until holders claim them.

Nothing can be paused or upgraded. The nine on-chain verifiers are fixed at deployment, and the verifier contracts have no owner and no state-changing functions.

__Privileged roles__

| Role | Holder | Powers |
| :---- | :---- | :---- |
| Deployer | Timelock | Fixed at deployment; cannot be rotated. Registers tokens (append-only), channels and settlement Managers; sets the KZG verifier once; sets the block-producer admin and producers; chooses the verifier cores, adapters and configurations at deployment. Cannot pause, upgrade, swap verifiers, change stakes or time periods, or move escrow. |
| Block producer admin | Timelock | Adds or revokes block producers; may post blocks. |
| Block producers | Single key | Allow-listed and bonded; post blocks with proof data in blobs. A proven-invalid post loses the bond (90% to the reporter). |
| Daemon co-signers | Multisig | 2 to 8 per channel; every co-signer must sign each channel state; they hold the exit kit. |
| Fraud treasury | Single key | Fixed at deployment; receives 10% of forfeited bonds; no other powers. |

Anyone can finalize blocks, submit fraud proofs, attest proof data, pay out withdrawals, submit or cancel a close, and claim. Harm caused by any caller doing these is in scope.

__Deployment__

The competition targets a Sepolia deployment built from the competition commit, with circuits built with `authenticated-tail-receive` and the verifier submodule at the commit above. Never test against the Sepolia deployment or any public network: run PoCs in the test suites or on a local chain.

__Build and test__

```
git clone https://github.com/immunefi-team/audit-comp-intmax-v3-zkp
cd audit-comp-intmax-v3-zkp
git submodule update --init --recursive
cargo build --release --features authenticated-tail-receive
cargo test --release --features authenticated-tail-receive
foundryup --install v1.5.1
cd contracts && forge test -vvv
```

Contract tests use Foundry 1.5.1, the version INTMAX's CI pins; with newer Foundry releases, `test_closeLifecycle_endToEnd` can fail when run on its own. Tests must run in release mode with the `authenticated-tail-receive` feature: circuits built without it are out of scope. The full circuit suite needs about 37 GB of memory, so run it module by module. If the verifier submodule is not at the pinned commit, `cargo` and `forge` stop and print the `git submodule update` command. The submodule step fetches intmax-plonky2 at the pinned commit from the client's repository; it is the same code as Immunefi's copy.

__Asset Accuracy Assurance__

The code is frozen at the commits above for the whole competition. No code updates in scope will be made public until the competition ends.

__KYC__

KYC is not required for this competition.

__Insights__

Insights are accepted, under Immunefi's Insight Severity Level article and the Standardized Competition Reward Terms.

__Standardized Rules__

This competition follows Immunefi's standard competition rules. For the full default rules on validity, duplicates, known issues, severity, disputes, KYC, payments and publication, read [How Audit Competitions Work: Rules and Policies](https://immunefisupport.zendesk.com/hc/en-us/articles/48851147752081-How-Audit-Competitions-Work-Rules-and-Policies). Where this program page defines a specific rule, the program page prevails.

## Impacts in scope (8)

- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield
- [smart_contract] Critical: Permanent freezing of funds
- [smart_contract] Critical: Protocol insolvency
- [smart_contract] Critical: Soundness bug in a ZK circuit, the Plonky3 AIRs or the on-chain MLE/WHIR verifier: a proof of a false statement is accepted on L1 or by co-signers
- [smart_contract] High: Revealing a holder's encrypted balance, a transfer amount or a Regev secret key to anyone other than its owner, beyond what close claims disclose by design
- [smart_contract] High: Temporary freezing of funds for at least 24 hours
- [smart_contract] Medium: Griefing (e.g. no profit motive for an attacker, but damage to the users or the protocol)
- [smart_contract] Medium: Smart contract unable to operate due to lack of token funds

## Impact notes

__Proof of Concept (PoC) Requirements__

A runnable PoC is required for every report.

- PoCs run in the Foundry and Rust test suites of the repositories in scope, at the competition commits, with circuits built with the `authenticated-tail-receive` feature. The code in scope must be unmodified, except as allowed below.
- For a soundness bug in a circuit or a Plonky3 AIR, the PoC may change how the proof is generated (witness generation, trace generation or prover tooling) to build the false proof. The circuit and AIR constraint code, the verifier and the verifier data must stay unchanged, and the proof must verify against the circuit as built at the competition commit.
- For the on-chain verifier, the PoC is a Foundry test (in intmax-plonky2 `mle/contracts`, or in intmax3-zkp with the submodule at its pinned commit) that shows PinnedMleVerifierV2, built with one of the production configurations in `contracts/test/data/*_mle_config.json`, accepting the crafted proof bytes. The proof bytes may come from modified prover tooling; the verifier code and its configuration must be unmodified.
- Circuit PoCs need a machine with 20 to 40 GB of memory.
- Never test on the Sepolia deployment, a public testnet or mainnet.

__Notes on the impacts__

- **Soundness:** a proof of a false statement that a circuit, the Plonky3 AIRs or the on-chain MLE/WHIR verifier accepts, on L1 or by co-signers, is paid as Critical.
- **Privacy:** revealing a holder's encrypted balance, a transfer amount or a Regev secret key to anyone other than its owner, beyond what close claims disclose by design, is paid as High.
- **Verifier liveness:** a verifier that rejects valid proofs is paid through the freezing impacts (permanent, or temporary for at least 24 hours).
- There is no Low impact in this competition.

__Intended behaviour__

The following are intended and are not bugs:

1. Any single co-signer can stall its channel by not signing. The cluster warns after 1 minute, halts after 5 minutes and closes automatically after 24 hours on the last fully signed state.
2. All co-signers of a channel acting together can reallocate that channel's funds.
3. Block producers are allow-listed by the deployer or the block-producer admin and can censor or omit transactions; there is no forced inclusion.
4. Anyone can remove a block not finalized within 3,600 L1 blocks (about 12 hours). The removal forfeits nothing and also drops every later block.
5. `finalize` returns false instead of reverting when a proof is invalid.
6. Fraud is proven only on the verifier's invalid verdict (an exact `InvalidMleProof()` from the pinned decoder or core). A proof that runs out of gas or cannot be evaluated never convicts the block producer.
7. No signature waits for Ethereum: a state is final for the channel once every co-signer signs it. A signed payment whose block never reaches L1 cannot be settled, received or closed on: the close falls back to the newest head whose backing is finalized, and later payments roll back.
8. A state from before a posted burn cannot close, and a burn cannot be posted after a freeze; the close returns the amount instead.
9. A channel can close one version older than its latest state when a withholding coordinator spends a cancel. This is accepted as a bounded misallocation.
10. Withdrawals are accepted against any finalized root; nullifiers prevent double spending.
11. Delegates who joined after a channel's settlement Manager was deployed cannot request a close themselves. They can still claim.
12. Close claims reveal the recipient, token and amount on chain.
13. Deposits from addresses that hold no slot in the channel are credited to the channel's bootstrap delegate slot and refunded by hand.
14. The Falcon aggregate proof accepts duplicate keys; close and cancel enforce distinct members.
15. A rollback does not restore pending deposit and registration chains.
16. A channel holds up to 2^20 balance holders (2 to 8 co-signers plus delegates). The on-chain Verifier sets no upper bound on the delegate count; the claim circuits bound member_count + delegate_count to 2^20.
17. A late-deposit refund needs a block posted and finalized after the deposit, so it waits on the block producer.
18. Each verifier adapter and core is pinned to one chain id and one circuit configuration; on another chain it reverts.
19. WHIR targets about 101.5 bits of aggregate generic work, the recursion's Poseidon about 95 bits and the Regev STARK about 100 bits, all below 128 bits by design.

__Trust assumptions__

- In scope: a block producer posting an invalid block or proof that the contracts accept; how the in-scope code implements, parameterises and constrains the cryptographic primitives; the on-chain verifier's own correctness.
- The role holders listed under Privileged roles are trusted for the actions described there.
- Fee-on-transfer and hook-skimming tokens fail closed: deposits and ERC-20 payouts revert unless the measured balance delta equals the amount. Rebasing tokens are not supported, and the deployer-curated token registry is the control.

__Public Disclosure of Known Issues__

Bug reports for publicly disclosed bugs are not eligible for a reward. Known issues are:

- the issues listed below;
- issues publicly disclosed in the in-scope repositories before the competition starts;
- limitations stated in code comments at the competition commits.

A report on a root cause already reported in INTMAX's internal reviews is valid only if the fix is incomplete or introduces a new bug.

__Known Issues__

| ID | Issue | Status |
| :---- | :---- | :---- |
| KI-01 | An exit kit anchored inside a validity candidate cannot close: the close falls back to the newest head whose root ends a candidate, and later payments roll back (design spec §2.11). | Open, owner decision |
| KI-02 | The Verifier sets no delegate-count ceiling; one-transaction truncation; late-incoming cursor stall (audit status of 20 Oct, B-series). | Open, owner decisions |
| KI-03 | Zero-amount sends consume the credit budget (64 force a refresh); a cell credited past 2^64 can no longer be decrypted; duplicate signatures are tolerated; the small-block +1 is unpinned; `withdraw` takes synthetic recipients (wallet-core review of 18 Oct). | Open, documented |
| KI-04 | N>2 MMCS schedule binding in the vendored Merkle library; no production instance (crypto review of 16 Oct, C06 residual). | Open |
| KI-05 | `aux_data == tx_leaf_hash` is not proved in-circuit (F-AUX-1). | Residual by design |
| KI-06 | `registerChannel` checks no member signature (registration consent). | Tracked |
| KI-07 | The KZG trusted setup is supplied by the caller and affects the data-availability guarantee only (B-6). | Accepted trust assumption |
| KI-08 | One operator holds all co-signer keys of a channel as deployed (D-1). | Owner deferred |
| KI-09 | The late-incoming adapter is checked at deployment only for its pin, not its configuration digests; frozen-channel sub-blocks are a manual stop (design spec §2.8). | Open |
| KI-10 | Documentation drift: some repository documents are out of date at the competition commit, including gas figures, the deploy runbook's status banner and the verifier's 128-bit security addendum. Reports that only restate these documents are not eligible. | Open (documentation) |
| KI-11 | Verifier: `fraudVerdictCompact` can be made to consume about 95% of an honest proof's gas before rejecting (re-audit of 18 Sep, M-1). | Open |
| KI-12 | Verifier: no Merkle leaf/node domain separation (leaf length 64 only at numVariables 4; deployed circuits use at least 9); Poseidon partial-round constant asymmetry (value-identical) (re-audit of 18 Sep, informational). | Accepted |
| KI-13 | The findings F-1 to F-11 in public [issue #35](https://github.com/InternetMaximalism/intmax3-zkp/issues/35), an independent reviewer's notes of 6 Sep 2026 at commit 3e2d45c, as far as each still applies at the competition commit. They cover the WHIR constituent-batching fix awaiting external review, the proof-system security levels, post-close withdrawal liveness, the fraud-proof timeout cascade, the `--regev-test-proofs` downgrade, dependency advisories, a documentation inconsistency, deployer centralisation, `unwrap` use, the retired entry points and the local-chain runtime seal. | Public |
| KI-14 | Co-signer payload decoding builds every declared ciphertext row before any check, so a request body of about 2 MB can make a co-signer allocate gigabytes (`src/common/balance_state.rs`, `src/bin/channel_member.rs`). The fix is public in open [pull request #39](https://github.com/InternetMaximalism/intmax3-zkp/pull/39) and is not in the competition commit. | Fix public, not merged |

__Code with limited testing or review (in scope)__

INTMAX lists the following gaps in its own testing and review. They are not known issues: the code they describe is in scope, and a valid bug found there is rewarded at its full severity.

- The late-incoming adapter has no cross-lane real-proof tests (design spec §2.8).
- `claimLateDeposit` has not been tested on chain with a real proof (design spec §2.12).
- Release evidence is outstanding: an independent cryptographic review, a public-chain end-to-end payout with production key custody, and a clean-clone rebuild with a bytecode match.
- Verifier areas the re-audit of 18 Sep did not verify: the coset and bit-reversal conventions, WHIR mutation tests beyond n=10, `PoseidonGateExt3` and `CosetInterpolationGateExt3` (not read line by line), and the `circuit_digest` coverage of `luts`.
- Verifier release gates still open in `mle/README.md`: a Fiat-Shamir and grinding theorem with an oracle budget, the parent composition with the recursion's Poseidon (about 95 bits), an external cryptographic review, and the fixture migration and acceptance matrix.
- The verifier's 7 Nov gas rewrite and 26 Nov proof-of-work change postdate every verifier review.

__Previous Reviews__

INTMAX has not commissioned an external audit of V3. An independent reviewer published security notes in public [issue #35](https://github.com/InternetMaximalism/intmax3-zkp/issues/35) on 6 Sep 2026, at an older commit; its findings are known issues (KI-13). INTMAX's internal reviews are AI-assisted and have not had an independent third-party review. They are in the repositories in scope:

- intmax3-zkp `doc/audit`: final-audit-092026.md, release-status-2026-09-18.md, docs/audit-status-2026-10-20.md, audit30-08-2026-integrated.md, audit28-08-2026.md, circuit-contract-inventory-and-gaps.md and lean-current-safety.md.
- intmax-plonky2 `mle/README.md` and `mle/audit` (README.md, REPORT.md, SCOPE.md), and `mle/tasks/reaudit_wire3_soundness_2026-09-18.md` and `mle/tasks/head_soundness_review_2026-10-16.md`.

__Private Known Issues Reward Policy__

Private known issues, meaning known issues that were not publicly disclosed, are valid for a reward at their full severity and unlock the reward pool without any downgrade. Public known issues are invalid.

__Feasibility Limitations__

Impact is assessed on the logic of the code at the competition commits, under the most impactful conditions the design plausibly allows. Attacks on the cryptographic primitives themselves, or attacks that need more work than the stated design points (about 101.5 bits for WHIR, about 95 bits for the recursion's Poseidon and about 100 bits for the Regev STARK), are out of scope. A concrete bug in the verifier, circuit or STARK code that accepts a false proof with less work is in scope.

## Rewards

- [smart_contract] Critical: level=critical, payout=Portion of the Reward Pool, pocRequired=False
- [smart_contract] High: level=high, payout=Portion of the Reward Pool, pocRequired=False
- [smart_contract] Medium: level=medium, payout=Portion of the Reward Pool, pocRequired=False

## Reward notes

Rewards are distributed among SRs according to Immunefi’s Standardized Competition Reward Terms and include the All Star Pool and Podium Pool reserved for All Star Program participants.

Rewards are denominated in USD and distributed in USDC on Ethereum.

The total reward pool is USD 21,000. It unlocks in full if at least one valid bug is found. If no valid bug is found, 15% of the pool (USD 3,150) unlocks and is distributed under the Insight Rewards Formula.

Private known issues, meaning known issues that were not publicly disclosed, are valid and unlock the reward pool.

A private known issue that is publicly disclosed during the competition becomes a public known issue, as set out in the Private Known Issues Reward Policy.

Immunefi will administer researcher payouts from the prepaid reward pool. After the competition has concluded and the final bug reports have been resolved, rewards are distributed all at once based on Immunefi’s distribution formula.

## Out of scope (program-specific)

__INTMAX-specific out of scope__

1. Everything in intmax3-zkp outside the assets: `node/`, `hosting/`, `api/`, the wallet, services and binaries; the rest of `src/`, including `src/slot_view.rs`, `src/l1_raw_transaction.rs`, `src/blob_sidecar.rs`, `src/live_balance_service.rs`, `src/wallet_core.rs`, `src/wasm_wallet.rs` and `src/bin`; `src/deprecated`; `src/wrapper_config`; the native Falcon signer in `src/falcon_sig/vendor`; `contracts/script`, `contracts/test` and `doc/`.
2. Test-only code in `src/circuits`: `channel/e2e_flow.rs`, `validity/block_hash_chain/nofn_attack.rs`, `test_utils`, and the `test_fixture` modules.
3. Code in `src/falcon_sig`, `src/poseidon_sig/list.rs`, `src/regev/hash_sig.rs`, `src/constants.rs`, `src/utils`, `src/common` and `src/ethereum_types` that no in-scope circuit or `state_update_verifier.rs` uses.
4. Code in the Regev encryption layer (`src/regev/encrypt.rs`, `keys.rs`, `params.rs`, `mod.rs`) and in `vendor/regev-plonky3-5495eda` that neither `transfer_stark.rs` nor `state_update_verifier.rs` uses.
5. Upstream Plonky3 code that INTMAX did not change, and the unused Plonky3 0.4.2 copies in `vendor/plonky3`. For Plonky2, item 7 applies: INTMAX's Plonky2 Rust fork is out of scope, INTMAX's own changes included.
6. Contract code no deployed path can reach: the retired entry points that always revert (`submitSpecialClose`, `submitLateOutgoingDebitCorrection`, `authorizeCloseFunding`, `materializeNative`/`materializeERC20`); `LegacyTerminalChildFundingMaterializer`; the local-chain-only 5-argument `postBlockAndSubmit`; the Verifier's test helpers.
7. Everything in intmax-plonky2 except the verifier contracts in scope: the Plonky2/Starky/field Rust fork; `mle/src` (the prover and the Rust verifier); the unreachable legacy contracts `MleVerifier.sol`, `Plonky2GateEvaluator.sol`, `SumcheckVerifier.sol`, `TranscriptLib.sol`, `ConstraintEvaluator.sol`, `EqPolyLib.sol`, `GoldilocksField.sol`, `PackedClaimLib.sol` and `generated/MleWhirV1.sol`; tests, gas profiling, the Lean models and papers.
8. Attacks on the cryptographic primitives themselves (Falcon-512, Regev/LWE, Poseidon, Keccak), or attacks that need more work than the stated design points (about 101.5 bits for WHIR, about 95 bits for the recursion's Poseidon, about 100 bits for the Regev STARK).
9. All co-signers of a channel colluding to reallocate that channel's funds.
10. A co-signer refusing to sign or going offline.
11. A block producer censoring or delaying transactions.
12. Ethereum's KZG trusted setup.
13. Off-chain services going offline: the block producer, provers, publishers, relay and co-signer daemons.
14. Deployments that enable the Regev Test proof level (`--regev-test-proofs` or the diagnostics feature), circuits built without `authenticated-tail-receive`, or verifiers deployed with a configuration, circuit or chain id other than the competition deployment's.
15. Trusted actions: the deployer or the block-producer admin registering a token, channel, settlement Manager or block producer that the code allows.
16. Rebasing tokens, which are not supported; the deployer-curated token registry is the control.
17. The known issues listed in this program.

## Out of scope and rules

To be determined

## Prohibited activities (program-specific)

Testing on the Sepolia deployment or on any public testnet or mainnet is prohibited. Run PoCs in the test suites or on a local chain.

## Known issues (0)

(none)
