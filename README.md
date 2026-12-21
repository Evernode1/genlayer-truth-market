# TruthMarket — AI-resolved parimutuel prediction markets on GenLayer

A prediction market is only as good as its resolver. A centralised resolver
can be bribed, censored, or simply wrong with no recourse; a plain smart
contract cannot read the news, a price page, or an official result at all;
and an unstructured "ask an LLM who won" contract is neither auditable nor
reproducible — the question, the sources, and the mapping from verdict to
payout are all mushy, so nobody can price the risk of staking.

**TruthMarket** locks every degree of freedom before money is at risk. The
creator locks a yes/no question, written resolution criteria, 1–5
authoritative source URLs, and betting/resolution/appeal windows — none of
it can ever be edited. Staking is **parimutuel**: implied probability is
the pool ratio, winners split the whole pot pro-rata (minus a 1% creator
fee on the losing pool), and there is no order book and no selling. After
the close, anyone triggers resolution: GenLayer validators fetch the
locked sources live, **pin hash-checked snapshots** on-chain, and must
agree **exactly** on `YES` / `NO` / `INVALID`, with a verbatim citation
quote verified against the pinned snapshot. `INVALID` (ambiguous question,
silent or contradictory sources) refunds everyone. One staker may appeal
with a bond for a **stricter citation-verified recheck** before claims
open. Silence is never a trap: unresolved markets expire into refunds, an
empty winning pool refunds, and the owner pause can never block
resolution, appeals, or claims. No admin key can resolve, edit, redirect,
or seize funds.

| | |
| --- | --- |
| Network | GenLayer Studionet (testnet) |
| Contract address | `0x64E548D037635C730DD2d343Dbe3a1A742f7674d` (GenLayer Studionet) — see `DEPLOYMENTS.md` |
| Contract source | `contract/truth_market.py` (identical copy at the repository root: `truth_market.py`) |
| Constructor arguments | None |
| Helper page | `truth_market_helper.html` (static function list + Studio/explorer links) |
| Design rationale | `DECISIONS.md` |
| Frontend | Separate repo `genlayer-truth-market-frontend` (Vite + React, built-in + browser wallets) |

## Flow

1. **Create** — `create_market(question, criteria, source_urls_json,
   betting_window_seconds, resolution_window_seconds,
   appeal_window_seconds)`, payable. The question must end with `?`;
   criteria (20–2,000 chars) state exactly how YES/NO/INVALID is decided;
   sources are 1–5 unique public https URLs. `msg.value` is optional
   **seed liquidity** (may be zero): split equally between the YES and NO
   pools (odd base unit to NO) and attributed to the creator's position,
   so odds exist immediately and the seed wins/loses/refunds like any
   stake. Terms lock forever; there is no edit method.
2. **Stake** — `stake(market_id, "YES"|"NO")`, payable, before
   `close_at`. Stakes accumulate per user per side; a user may hold both
   sides. **Parimutuel pricing**: implied probability = pool ratio at any
   moment, final payout = your winning stake ÷ winning pool ×
   distributable pot. No selling, no withdrawal — a stake is final.
   `preview_payout(market_id, side, stake)` shows the hypothetical payout
   at current pools so UIs never reimplement the maths. The creator may
   stake like anyone else, but once any `stake()` call lands the market
   can no longer be cancelled.
3. **Cancel (pre-stake only)** — `cancel_market(market_id)`: the creator
   cancels before any `stake()` call and the seed returns. After that,
   resolution/appeal/expiry are the only exits — no rug-pull.
4. **Resolve** — `resolve(market_id)`, anyone, at/after `close_at`.
   Validators fetch every source URL live inside the non-deterministic
   block and pin a normalised excerpt (≤ 2,500 chars) plus its SHA-256
   hash, under exact snapshot agreement. They then answer `YES` / `NO` /
   `INVALID` from the pinned snapshots under the locked criteria; a
   validator accepts only an **identical** outcome, and a YES/NO verdict
   must cite a verbatim quote (10–200 chars) verified against the pinned
   snapshot. If no source can be fetched the call fails and may be
   retried — a transient outage never manufactures an INVALID.
5. **Appeal or finalise** — claims stay closed during the appeal window.
   One staker may `appeal(market_id, grounds)` posting a bond of **2% of
   the total pool, capped at 10 GEN**; anyone then calls
   `resolve_appeal(market_id)`: sources are fetched and pinned again,
   exact agreement is still required, and the citation must again verify
   verbatim. If the outcome **flips**, the bond is refunded and claims
   open on the new outcome; if it **stands**, the bond is forfeited into
   the distributable pool. With no appeal, anyone calls
   `finalize(market_id)` once the appeal deadline passes.
6. **Claim** — `claim(market_id)` once per user: winners receive
   `floor(winning_stake × distributable / winning_pool)` where
   distributable = total pool − creator fee + any forfeited bond. The
   creator separately calls `claim_creator_fee(market_id)` for **1% of
   the losing pool, capped at 100 GEN**. Integer-division dust stays in
   the contract (deterministic, never sweepable).

**Refund mode** (no fee, every stake back pro-rata, forfeited bond shared
by all stakers): outcome `INVALID`, an **empty winning pool** (nobody to
pay), or `expire_market(market_id)` on a market nobody resolved by its
resolution deadline. An appeal whose recheck never runs within one
resolution window also expires: original outcome stands, bond refunded.
Every state has a permissionless path to claims; nobody needs the owner.

The owner **pause** blocks only `create_market` / `stake` (new
commitments); resolve, appeal, finalise, expire, cancel, and claims keep
working while paused.

## Functions

### Writes

| Function | Who | Notes |
| --- | --- | --- |
| `create_market(question, criteria, source_urls_json, betting_window_seconds, resolution_window_seconds, appeal_window_seconds) → u256` | anyone | Payable seed (may be 0), split equally YES/NO. Returns market id. |
| `stake(market_id, side)` | anyone | Payable; `side` is `"YES"`/`"NO"`; before `close_at`; accumulates. |
| `cancel_market(market_id)` | creator | Only before any `stake()` call; seed returned. |
| `resolve(market_id)` | anyone | At/after `close_at`; exact-agreement YES/NO/INVALID + verified citation. |
| `appeal(market_id, grounds)` | one staker | Payable; bond exactly 2% of pool (cap 10 GEN); once, inside appeal window. |
| `resolve_appeal(market_id)` | anyone | Stricter recheck; final; bond refunded on flip, forfeited otherwise. |
| `finalize(market_id)` | anyone | After appeal deadline with no appeal; opens claims. |
| `expire_market(market_id)` | anyone | Unresolved past deadline → INVALID refunds; appeal recheck timeout → original outcome, bond back. |
| `claim(market_id)` | staker | Once; winner payout or refund. |
| `claim_creator_fee(market_id)` | creator | Once; 1% of losing pool (cap 100 GEN); zero in refund mode. |
| `pause()` / `unpause()` | owner | Blocks new markets/stakes only. |

### Views (all return JSON strings; amounts are decimal strings)

| Function | Returns |
| --- | --- |
| `get_market(market_id)` | Full record: question, criteria, sources, pools, implied probabilities (bps), staker counts, timestamps, outcome, reason, citation, pinned snapshots (resolution + appeal), appeal state, settlement terms, `appeal_bond_required`, `creator_fee_if_yes/no`. |
| `get_position(market_id, party)` | One address's YES/NO stakes, claimed flag, payout, and `claimable` right now (zeros if no position). |
| `preview_payout(market_id, side, stake_amount)` | Hypothetical payout/profit/multiple if you stake now and win, pools and implied probability before/after, creator fee. |
| `get_platform_stats()` | Owner, paused, counters (markets/stakes/resolved/appeals/finalized/cancelled/expired/claims), totals (staked/paid out/fees/bonds forfeited), `next_market_id`. |
| `get_config()` | Every limit, window range, fee/bond parameter, lifecycle and deadlock-exit list a frontend needs. |

Argument types are schema-friendly (`str` / `u256` / `bool` / `Address`
storage); market ids and windows are `u256`, side/outcome are strings,
JSON payloads (source URLs) are JSON strings.

## Economics at a glance

- **Odds**: implied probability = side pool ÷ total pool (5000 bps each
  on an empty/seeded-even market). Final odds are the ratio at close.
- **Creator fee**: 1% of the losing pool, floored, hard cap 100 GEN,
  claimed separately, zero on refunds. Previewed in `get_market` and
  `preview_payout`.
- **Appeal bond**: 2% of the total pool, floored, min 1 base unit, hard
  cap 10 GEN. Refunded on an outcome flip; forfeited into the
  distributable pool if the outcome stands.
- **Dust**: pro-rata floors leave at most a few base units behind; they
  stay in the contract forever. No sweep function exists.
- **Caps**: each stake/seed ≤ 10²⁷ base units, each pool ≤ 10²⁸, so all
  payout multiplications stay far inside u256.

## Tests

Offline stdlib unit tests stub the `genlayer` module (leader/validator
pairs run in-process and must agree exactly; renders/LLM replies are
queued fixtures; the transaction clock is controllable):

```
python3 -m unittest discover -s tests -v
```

36 tests cover payout/fee/bond/dust maths, odds, seed splitting,
validation (question/criteria/URLs/SSRF/injection), staking and
accumulation, cancel rules, resolution with pinned snapshots and citation
verification, validator/snapshot disagreement, INVALID and
empty-winning-pool refunds, appeal flip/stand/forfeiture (including
refund-mode bond sharing), expiry paths, pause-never-traps-funds, and the
JSON views. No GenVM or network needed.

## Safety notes

- Non-deterministic calls happen only inside leader/validator closures on
  in-memory copies; storage writes and transfers are deterministic and
  happen afterwards. The contract, never the LLM, computes money.
- Question, criteria, sources, appeal grounds, and source pages are
  treated as untrusted data in prompts (delimiters stripped, injection
  phrasing screened); a page instructing validators how to answer is
  treated as attempted manipulation.
- Source URLs must be https, credential-free, and not local/private IP
  literals (SSRF hygiene; DNS rebinding is the render service's job).
- Snapshot equivalence is exact (fetched/failed pattern + SHA-256 of the
  stored excerpt). Very volatile pages may need a resolve retry or a
  more stable URL — see `DECISIONS.md`.
- This is unaudited testnet software. Use small amounts.
