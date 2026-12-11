# Schema Changelog

_Loop 71. Anchor issue: #81._

## 2026-12-11 — ADL v0.3: the `decision` output unit

- **Additive.** `price.outputUnit.unit` may be `decision`, for a provider that
  sells answers from a fixed set (yes or no, a label, a score) at one price an
  answer (nissan/reddi-agent-protocol#1420). The allowed answers are stated
  with existing fields: a required `output-check` eval gate whose
  `evidence.schema` is the answer's JSON Schema. No other schema change.
- **Additive.** `examples/v0.3/live-solana-decision-provider-agent.yaml`.

## 2026-11-29 — ADL v0.3: media units and pooled Budget terms

- **Additive.** A per-token `price` may carry `outputUnit: { unit,
  tokensPerUnit }` (`unit` one of `second`, `image`, `character`, `page`, the
  units of a `reddi.receipt.v2` receipt): the provider counts that many output
  tokens for each unit it delivers, so a buyer can read a price per second
  from the document (owner approval to extend the spec, 29 November 2026).
- **Additive.** A charge intent may carry `budget: { acceptedJudges,
  minReservation? }`: the provider can be paid from a pooled Budget and names
  the judges it accepts (empty: Budgets with no judge only). Conformance
  requires a per-token price settled by `metered-escrow` and rejects `budget`
  on a spend or refund intent.
- **Additive.** `examples/v0.3/live-solana-media-provider-agent.yaml` and
  three fixtures: `budget-per-call-price`, `output-unit-unknown`,
  `budget-judge-not-an-address`.
- The spec title and the schema `$id` say v0.3 (they still said v0.2).

## 2026-11-22 — ADL v0.3: 5% fee with a 2.5% launch rate

- **Breaking.** `protocolFee.bps` must be 500 (5%). The new optional
  `protocolFee.launchRate: { bps, endsAt }` must be `{ bps: 250, endsAt:
  '2027-04-01T00:00:00Z' }` when present: the protocol charges 2.5% on payouts
  before that time and 5% from then on, by the rate in force at payout (owner
  decision, 22 November 2026; nissan/reddi-agent-protocol#896). The 0.1 SOL
  cap is unchanged.
- **Additive.** Fixture `wrong-protocol-launch-rate`; both live examples
  declare the launch rate.

## 2026-11-21 — ADL v0.3: per-token prices, metered escrow, 2.5% fee

- **Breaking.** The protocol fee is 250 bps (2.5%) of the amount actually
  paid, with `protocolFee.cap: { symbol: SOL, amount: '0.1' }` required.
  Conformance rejects 5 bps and a missing or different cap. `protocolFee.base:
  actual-cost` is optional. Replaces the 5 bps fee below (owner decision,
  20 November 2026).
- **Additive.** A charge `price` can be per token: `{ per: token,
  inputPerMillion, outputPerMillion, maxPerCall }`. `settlement` gains
  `metered-escrow`; conformance requires per-token prices and
  `metered-escrow` to go together, and the payment policy bounds a per-token
  charge by `maxPerCall`.
- **Additive.** `examples/v0.3/live-solana-per-token-provider-agent.yaml` and
  four fixtures: `per-token-direct-settlement`, `metered-escrow-per-call-price`,
  `per-token-missing-max-per-call`, `wrong-protocol-fee-cap`.

## 2026-11-20 — ADL v0.3: live Solana payments, V1 assets, price and fee, receipt v2 (#452)

- **Breaking. v0.3 replaces v0.2 with no compatibility mode.** A v0.2 document
  fails v0.3 validation with a pointer to
  `docs/ADL-V0.2-TO-V0.3-MIGRATION.md`. v0.2 files remain as superseded history.
- **Breaking.** `currency` (`USD`/`USDC`/`EUR`/`GBP`) is replaced by
  `asset: { symbol, network, mint }` with symbols `SOL`, `USDC`, `PYUSD`,
  `USDG`, `AUDD` and networks `solana-devnet`, `solana-mainnet-beta`. Mainnet
  mints are checked against the protocol allowlist. (#441, in part)
- **Breaking.** `rails` becomes a single `rail`; `x402-dry-run` is removed as a
  rail and `extensions.x402.mode` (`dry-run` or `live`) is required. Level 3
  now permits a live `solana` rail; other rails in live mode fail. (#445)
- **Breaking.** Charge intents require `price`, `payTo`, `settlement`,
  `requireReceipt: true`, `receiptRef`, `policyRefs` and a matching payment
  policy, and are no longer skipped by conformance. (#389 item 1, #440)
- **Breaking.** Receipt refs require `format`; the only value is
  `reddi.receipt.v2`.
- **Additive.** `extensions.x402.protocolFee` (`bps`, `rounding`, `paidBy`);
  conformance requires 5 bps and requires the block for a live charge.
- **Additive.** `examples/v0.3/` (the 16 migrated examples plus
  `live-solana-provider-agent.yaml`), 16 `examples/invalid/adl-v0.3-*`
  fixtures, and `scripts/adl_v03_conformance.py`.

## 2026-07-22 — ADL v0.2: observability, x402 hardening, examples (#331–#334)

- **Additive.** Observability minimums: `harness.observability` gains typed
  `events`, `summaries`, `destinations`, `evidenceRefs`, `traceRef`,
  `retention`, `redaction`, `receipts`, and `exports`. Minimum required event
  sets are cumulative per conformance level (Level 1 `trace.started` through
  Level 4 `adapter.loss.reported`); missing required events are conformance
  failures, not schema failures. (#331)
- **Breaking (spend/refund intents).** x402 authority schema hardening:
  spend-capable or refund-capable `extensions.x402.intents[*]` must now declare
  `purpose`, `scope`, `authority` (with `principal`, `spender`, `maxAmount`,
  `currency`, `rails`, `purpose`, `scope`, `expiresAt`, `revocation`, `audit`),
  `requireReceipt: true`, `receiptRef`, and `policyRefs`. `currency` and
  `rails` are now closed enums (`USD`/`USDC`/`EUR`/`GBP`;
  `x402-dry-run`/`solana`/`base`/`stripe`/`other-x402`). Receipt declarations
  bind via `extensions.receipts.refs`. (#332, #333)
- **Additive.** Checked `examples/v0.2/` set (12 positive examples plus
  invalid fixtures) and stable machine-readable validation diagnostics with
  category, path, line, and column. (#334)

## 2026-07-21 — ADL v0.2: contracts and vocabulary tightening (#325–#330)

- **Breaking (when tools declare risky metadata).** Tool contract metadata +
  policy linkage: tools/functions may declare `permissions`, `sideEffects`,
  `timeout`, `retryPolicy`, and `auditLevel`. Mutating, network, payment,
  shell, filesystem, messaging, and MCP tools must declare explicit
  `policyRefs` bound to a matching allow policy; tool IDs must be unique
  across `harness.tools` and `harness.functions`. (#325)
- **Breaking.** Eval-gate completion contract: `harness.evalGates` entries now
  require `required`, `severity`, `appliesTo`, `evidence`, `retryable`, and
  `onFailure` in addition to v0.1's `id`/`type`/`rule`. Completion is computed
  from gate results, fail-closed on missing evidence. (#326)
- **Breaking.** Source-boundary vocabulary: data-source aliases `document`,
  `web`, and `knowledge-base` are removed (`file`/`url` are canonical).
  `dataSources` entries now require `sourceRef` (type-prefixed), `trust`,
  `citationRequired`, and `sourceCheck`; shape fields are mutually exclusive
  per type. (#327)
- **Additive.** Conformance-level field mapping: optional top-level
  `conformance` block and the Level 0–4 profile matrix mapping required field
  sets and evidence outputs per level. (#328)
- **Breaking.** Provider capability constraints: `model.providers.*` is now a
  closed provider-id enum (`openai`, `anthropic`, `gemini`, `ollama`) and
  `model.requirements` is a closed vocabulary (`toolCalling`,
  `structuredOutput`, `streaming`, `jsonMode`, `contextWindow`,
  `maxOutputTokens`, `modalities`). Unknown provider ids or requirement keys
  fail schema validation. (#329)
- **Additive (strict when present).** Runtime/deployment descriptor
  normalization: `harness.runtime` gains typed `network`, `secretRefs`,
  `storage`, `scheduler`, `activation`, and `constraints`; `harness.deployment`
  and `harness.recovery` mirror the same typed boundary. Embedded secret
  values are invalid; declarations remain report-only. (#330)

## 2026-07-20 — ADL v0.2: canonical shape and policy model (#321–#324)

- **Breaking.** Canonical shape normalization: `apiVersion` is
  `reddiagent.dev/v0.2`; `harness.instructions` must be an object with exactly
  one of `inline` or `path` — the legacy bare-string form fails validation.
  The prose field contract is machine-checked against the schema. (#321)
- **Breaking.** Structured permission/capability policy model:
  `harness.policies` entries replace free-form `type`/`rule` prose with
  required `capability`, `subject`, `resource`, `action`, `effect`, `scope`,
  and `enforcement` (plus optional `limits`/`approval`). Unknown capabilities
  and unenforceable targets fail closed. (#322)
- **Breaking.** policyRef compatibility binding: risky capabilities must bind
  to an allow policy whose capability, resource, action, and enforcement
  target match; a nearby policy id is not enough. (#324)
- **Breaking.** Source-boundary/extension strictness baseline: unknown
  extension namespaces fail schema validation unless prefixed with `x-` or an
  `http(s)://` URI key; v0.1's warn-only strict mode is gone. (#321)

## 2026-05-22

- Added ADL v0.1 JSON Schema.
- Added policy type enum.
- Added eval gate type enum.
- Added extension namespace registry.
- Added invalid example for missing harness instructions.
- Added builder-facing validation guidance without changing the ADL schema contract.
- Added invalid fixture examples for unsupported model capability, unsupported runtime target, invalid tool id, duplicate fallback providers, and invalid x402 rails.
- scripts/validate_examples.py now defaults to builder-facing text while preserving --format raw and adding --format json for UI/CI consumers.

## Compatibility

Current valid examples still pass after policy/eval enum tightening.
