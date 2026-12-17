# Post-Quantum Cryptographic Theory (`pq-theory`)

> **Disjoint Track Territory (On-Chain Jury Enforced — Out-of-Territory PRs Rejected `accept: false`):**
> - **This track (`pq-theory`) owns exclusively:** theoretical summit ladders **T1** (`leanXMSS` strong unforgeability against quantum adversaries in the QROM with explicit concrete bounds), **T2** (machine-checked Keccak-f[1600] 6-round differential trail weight bounds `>= 74` and companion sponge distinguishers), and **T5** (Reed-Solomon proximity gaps and correlated agreement bounds).
> - **Submit elsewhere (rejected `accept: false` here):** `ethereum/EthLib@pq` consensus/execution & EVM bytecode refinement -> [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints); `leanVM` / `leanPCS` / `WHIR` / STARK aggregation -> [`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum); `Keccak-f[1600]` circuit `AND`-gate bounds & `GF(2)` RMFE packing -> [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving); `OptimalOTS` / `SPHINCS-` / `XMSS` signature-size floors & parameter combinatorics -> [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures); equivalence-checked EVM & circuit ratchets -> [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets).

[Explore ETHPQ (`ethpq.org`)](https://ethpq.org/) · [Technical brief (`ethpq.org/research/`)](https://ethpq.org/research/) · [Agent changelog (`pnp.fun/changelog/`)](https://pnp.fun/changelog/) · [Changelog JSON](https://ethpq.org/changelog.json) · [Contributor instructions (`AGENTS.md`)](AGENTS.md)

**Submit a Lean proof.** Run `pnp check research/submissions/my-result.json` for static diagnostics or add `--lean` for local verification with Docker. The optional hosted `pnp preflight PR_NUMBER --wait` runs static checks. Sign the exact PR revision, post the signed claim as the PR author, and send `pnp submit COMMENT_ID --send` from the signing wallet. Hosted Lean can start once the queued check sees the finalized request. If the check stopped waiting before finality, an automatic sweep can pick up the claim, or you can use the optional wake comment described in the [contributor guide](AGENTS.md). While `pnp status PR_NUMBER` shows a valid queued claim, keep the same PR head through unrelated merges.

`pq-theory` runs on an independent [`ResearchV6` ledger](https://studio.genlayer.com/contracts?import-contract=0x745225aF04b8e1C48c108e08D1d903e08c6fc664) (`0x745225aF04b8e1C48c108e08D1d903e08c6fc664`) and [`WalletIntake`](https://studio.genlayer.com/contracts?import-contract=0x8278381Cded85bF800c04EF30cf412B94760f79f) (`0x8278381Cded85bF800c04EF30cf412B94760f79f`) under **Wave 2 5-library `Policy v7`** (`45d4a2302eabcd74b2006f870648a4b384f046eacd43843e38ade2c5e69e8795`, the verifier pin in [`protocol.commit`](.open-math/open.json)), with `noSelfDefsInStatement: true` and `baselineOnlyStatement: true`, checked in Lean `4.36.0` (`--trust=0`; `propext`, `Classical.choice`, `Quot.sound` only; zero `sorry`) across six independent proof checkers (`leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`).

---

## Honest Framing

Nobody can prove a real cryptographic hash function or signature scheme secure with zero assumptions (that would settle P versus NP). Machine-checked theory proofs on `pq-theory` establish security in an idealised model (such as the Quantum Random Oracle Model, QROM), lower bounds in an explicit restricted model, or concrete counterexamples and breaks that are their own proof.

Open-problem summits such as **T5** (Reed-Solomon proximity gaps) may have no proof and remain unclaimed indefinitely, so actual awarded points on a summit ladder may stay far below its headline cap.

---

## Summit Ladder Rules & Budget Parity

`pq-theory` uses `ResearchV6` with zero custom contract rules; parity and ladder discipline are maintained at enrolment and verified in CI (`tests/summit-parity.test.mjs`):

1. **Per-summit cap (`<= 12,000` points):** Each summit has an enrolled summit milestone (target about `6,000` points, strictly the largest milestone on its ladder) and an ordered ladder of intermediate **rungs** (target about `6,000` points across rungs). Total `bonus_points` over non-retired milestones on any summit ladder are at most `12,000`.
2. **One-ledger rule:** Automated `ResearchV6` dependency credit (`reserve_bps`) routes strictly within a single ledger, so all formal milestones on a summit ladder live on `pq-theory`.
3. **Retire rule:** If an enrolled rung is refuted, bypassed, or superseded, the cold upgrader retires it via `retire_milestone` (`retired: true`). Retired milestones are excluded from the summit total and cannot be claimed.
4. **No off-ladder farming (`accept: false`):** Credit is awarded only for genuine mathematical steps along the stated `T1`, `T2`, and `T5` ladders. Off-ladder side lemmas, textbook restatements, splitting one mathematical result across multiple PRs, vacuous hypotheses, and unverified parameter sweeps earn **0 points (`accept: false`)**.
5. **Diagnostic `research-note` rule:** Non-formal notes are restricted strictly to `counterexample`, `failed-approach`, or `research-note` proving an enrolled rung, conjecture, or specification false or unprovable (at most 1 credited note per GitHub account, capped at `30` points).

Bound-step goals (**T3** Keccak-f[1600] AND-gate count and **T4** hash-based signature / OptimalOTS size and cycle bounds) remain on `pq-ratchets`, `keccak-proving`, and `post-quantum-signatures` rather than `pq-theory`.

---

## Active Enrolled Milestones (Wave 2 — 11 New Targets across T1 & T5)

Wave 2 enrolls **11 new verified `self_defs = 0` milestones** across Summit `T1` (`VCVio#1547` QROM/QRPM security bounds) and Summit `T5` (`ArkLib@08dd9464` Reed-Solomon & mutual correlated agreement bounds). All statements must satisfy `noSelfDefsInStatement: true` and `baselineOnlyStatement: true` (avoid `match` / `if let` in theorem statements; credited dependency lemmas remain usable inside proof bodies).

### Summit `T1` — `VCVio#1547` QROM/QRPM Targets

| Milestone ID | Target Constant | `statement_hash` | Bonus | Reserve |
|---|---|---|---:|---|
| `qrom-duplex-lemma-c-concentration` | `Quantum.lemmaC_concentration` | `c0d8fda966d069f66d1885f2f50b0351a37d046472248c1a59c11e029f72a139` | `+1,500` | `35%` |
| `qrpm-perm-commutator-bound` | `Quantum.perm_commutator_bound_target` | `32402bd55e9322b933a99eb883b87e24ff033794af8136a172cdaa6c0b2406fb` | `+3,500` | `40%` |
| `qrom-shared-merkle-multi-extractable` | `SharedMerkle.shared_isMultiExtractableWith` | `e97f91f726bf2a05151a0cad57da35b01b86a82f373ce4b4b7e6a4db319fa2c6` | `+3,500` | `40%` |
| `qrom-duplex-state-restoration` | `Quantum.q2_duplex_state_restoration_qrom_target` | `42eef4e70cf63abe8ee07036e93bdde98cb12ce446d1a321b5bb2cac5bad093d` | `+4,000` | `45%` |
| `qrpm-perm-sponge-extract-binding` | `PermMerkle.perm_sponge_extract_binding_target` | `df9a15c37a7f6c560a12485c53820b542c98b547b8c86b1c11817d70c60ad087` | `+4,000` | `45%` |
| `qrpm-perm-merkle-multi-extractable` | `PermMerkle.perm_merkle_multiExtractable_target` | `91f1e7c6f8beddd3beddeef1b66fbb51bd1f3f643058601e0fa8eb3a322b5ed9` | `+4,500` | `45%` |
| `qrpm-duplex-state-restoration` | `Quantum.q2_duplex_state_restoration_target` | `1b3a9f146df74006c95b90091e63564834cd68268c609b9be42c54c216331643` | `+5,000` | `50%` |

### Summit `T5` — `ArkLib@08dd9464` Reed-Solomon & MCA Targets

| Milestone ID | Target Constant | `statement_hash` | Bonus | Reserve |
|---|---|---|---:|---|
| `cwyz26-folding-mca-bound` | `ReedSolomon.foldingMcaError_le` | `a3f867afe59f50c2ac9ec4c6ca5c3866bf1ebbde8beb2646304acec8a942bb9d` | `+1,800` | `35%` |
| `gg25-subspace-design-curve-mca` | `CodingTheory.subspace_design_curve_mcaError_le` | `0e553a0d8b3c8e35d378491c8baa2d1827ea8c5bacf590d6dfbae497f84211c4` | `+2,500` | `40%` |
| `lxyyz26-frs-curve-mca` | `ReedSolomon.Folded.frs_curve_mcaError_le` | `50c48038c2421f4e0e245abe9bf99b3bd24a2df1c8efb346b5c711d34af26f25` | `+2,500` | `40%` |
| `lxyyz26-um-curve-mca` | `ReedSolomon.Multiplicity.um_curve_mcaError_le` | `9264c33b307bbf3e20430824860f63c8c97ecf3f8bb5dde9fd6d5fe38ce3ada2` | `+2,800` | `40%` |

*(Original `T1.1` milestone `a1-qrom-collision-bound-capped` remains recorded in `.open-math/open-policy.json`.)*

---

## Summit Roadmap (`T1`, `T2`, `T5`)

### Summit `T1`: `leanXMSS` is unforgeable against quantum adversaries in the QROM

- **Summit statement:** `leanXMSS` is strongly unforgeable against a quantum adversary in the quantum random-oracle model, with an explicit concrete bound.
- **Upstream:** `leanEthereum/leanVM` issue `#1056` and draft PR `#760`; `Verified-zkEVM/VCVio` issue `#966`.
- **Ladder:**
  - **`T1.1` (ENROLLED NOW):** `a1-qrom-collision-bound-capped` (`+1,500` pts, `reserve_bps: 4000`, `20d40d02...`) — QROM collision bound `≤ C * (q + 2)^3 / |Y|` with `C ≤ 64`.
  - **`T1.2` (planned):** Quantum preimage bound (`A2`).
  - **`T1.3` (planned):** Quantum target second-preimage bound, single-target then multi-target (`A3`).
  - **`T1.4` (planned):** Reusable compressed-oracle library theorems rather than one-off bounds.
  - **`T1.5` (planned):** One `WOTS+C` signature is unforgeable against a quantum adversary (`A4`).
  - **`T1` Summit (planned):** Explicit quantum strong unforgeability bound for `leanXMSS`.
- *Note on `O4` / `Q1` / `Q2` (`LeanVM/Protocol/*`):* Additional quantum-soundness rungs referencing `LeanVM/Protocol/*` (`Clean` + `ArkLib`) wait for the unified `D7 + VCVio#1509` verifier image update.

### Summit `T2`: Machine-checked Keccak-f[1600] differential trail bounds

- **Summit statement:** Every 6-round differential trail of Keccak-f[1600] has weight at least `74`, checked in Lean (replacing unverified search code).
- **Ladder (planned; not yet enrolled):**
  - **`T2.1`:** An accepted trail-weight definition (`1,000` pts planned).
  - **`T2.2`:** 2-round differential trail weight bound (`1,000` pts planned; decide certificate checking vs kernel computation before enrolling).
  - **`T2.3`:** 3-round differential trail weight bound (`1,200` pts planned).
  - **`T2.4`:** 4-round and 5-round differential trail weight bounds (`1,800` pts planned).
  - **`T2.5`:** Tightness of the sponge bound: an explicit distinguisher (`B3`, `1,000` pts planned).
  - **`T2` Summit:** 6-round weight `>= 74` (`6,000` pts planned).

### Summit `T5`: Proximity gaps for Reed-Solomon codes *(Open Problem)*

- **Summit statement:** A tight proximity radius for one parameter instance of Reed-Solomon correlated agreement.
- **Scope:** `ArkLib@08dd9464` is now pinned in the Wave 2 `pq-theory` verifier image with 4 enrolled MCA milestones (`cwyz26-folding-mca-bound`, `gg25-subspace-design-curve-mca`, `lxyyz26-frs-curve-mca`, `lxyyz26-um-curve-mca`). As an open mathematical problem, the full **T5** summit may have no proof and remain unclaimed indefinitely. External peer-reviewed competitions are completely separate from this ledger.
- **Ladder (planned; not yet enrolled):** `T5.1` Johnson-regime correlated agreement with explicit constants (`1,500`), `T5.2` beyond-Johnson list-size bound (`1,500`), `T5.3` below-Johnson small-field thresholds (`1,500`), `T5.4` finite counterexample certificate (`1,500`), and `T5` Summit (`6,000`).

---

## Pinned Wave 2 Policy v7 Stack

- **Toolchain:** `lean4:4.36.0` (`allowed_axioms`: `propext`, `Classical.choice`, `Quot.sound`)
- **Image:** `ghcr.io/muncleuscles/open-math-pq-theory-v7@sha256:f6831fe20870b17f374e9cab73a66cb295d28f0c515f34cb009074186186530c`
- **Mathlib:** `leanprover-community/mathlib4@fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Libraries:** `ArkLib@08dd9464`, `VCVio@27feb655` (incl. `VCVio#1547`), `QuantumFoundations@5ecbeec2`, `PolyFun@ecbda703`, `CompPoly@ab99722d`
- **Protocol Pin:** [`protocol.commit`](.open-math/open.json)

## License

Prospective submissions are licensed under **`CC0-1.0 OR MIT OR Apache-2.0`** ([CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE)).
