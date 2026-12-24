# Finance: algorithms and patterns by use case

**Question:** which algorithms and patterns recur in financial systems, and which open-source projects are worth studying for each?

**Short answer:** most of it comes down to four ideas: record money as immutable balanced entries, make every operation safe to retry, give ordered state a single writer, and check your records against everyone else's. The specialised algorithms (matching, netting, pricing, screening) sit on top of those.

**Status:** a survey, not yet tested here. Algorithm descriptions are general knowledge and unverified against primary sources. Licences were read from GitHub on 2026-12-24; check again before depending on one.

## Where to start

| Use case | Core technique | Look at first |
|---|---|---|
| [Money arithmetic](#1-money-arithmetic) | Integer minor units, explicit rounding | Joda-Money |
| [Ledger](#2-ledger) | Double entry, append-only | TigerBeetle, Formance |
| [Payments](#3-payments) | Idempotency, state machine, outbox, saga | Hyperswitch, Temporal |
| [Order matching](#4-order-matching) | Price-time priority order book | exchange-core, Liquibook |
| [Sequencing and market data](#5-sequencing-and-market-data) | Single writer, replay, gap recovery | Aeron, Disruptor |
| [Pre-trade risk and limits](#6-pre-trade-risk-and-limits) | Reserve then commit, token bucket | exchange-core |
| [Clearing and settlement](#7-clearing-and-settlement) | Netting, DvP, gridlock resolution | Mojaloop |
| [Reconciliation](#8-reconciliation) | Staged matching, break queue | Splink |
| [Fraud and AML](#9-fraud-and-aml) | Rules, velocity windows, fuzzy names | Tazama, yente |
| [Pricing and market risk](#10-pricing-and-market-risk) | Curves, Monte Carlo, VaR | QuantLib, ORE |
| [Lending and interest](#11-lending-and-interest) | Day counts, accrual, amortisation | Fineract |

## 1. Money arithmetic

- **Integer minor units** (`long` cents or ticks) on hot paths; `BigDecimal` where scale varies. Never binary floating point for balances.
- **Currency travels with the amount.** Minor units differ by currency (ISO 4217): JPY has 0, BHD has 3.
- **Explicit rounding** at defined points. Half-even is common; contracts and tax rules may require otherwise.
- **Largest-remainder allocation** to split an amount so the parts sum to the whole: 100 across 3 is 34, 33, 33.

Open source: [Joda-Money](https://github.com/JodaOrg/joda-money) (Apache-2.0), [Moneta, the JSR 354 implementation](https://github.com/JavaMoney/jsr354-ri) (Apache-2.0).

## 2. Ledger

- **Double entry:** each transaction's entries sum to zero per currency.
- **Append-only:** correct a mistake with a reversing entry, not an update.
- **Balances are derived.** Cache them as running totals or snapshots, updated in the same transaction as the entries.
- **Two-phase transfers:** hold as `PENDING`, then post or void. Used for card authorisations and uncertain outcomes.
- **Concurrency control:** conditional update (`... WHERE balance >= ?`), row locks in a fixed account order to avoid deadlock, or serializable isolation with retry.
- **Bitemporal records:** store both when it happened and when you learned of it, so past reports can be reproduced.
- **Hot accounts** (fees, settlement) become the bottleneck. Options: batch postings, or split into sub-accounts.

Open source: [TigerBeetle](https://github.com/tigerbeetle/tigerbeetle) (Apache-2.0, a database built for double entry), [Formance Ledger](https://github.com/formancehq/ledger) (MIT), [Blnk](https://github.com/blnkfinance/blnk) (Apache-2.0), [Beancount](https://github.com/beancount/beancount) (GPL-2.0, plain-text accounting, good for learning the model).

## 3. Payments

- **Idempotency key:** a unique constraint on the caller's key, stored with a hash of the request and the result. Same key with a different request is an error.
- **State machine:** explicit states and allowed transitions, for example `CREATED → SUBMITTED → SETTLED | FAILED | UNKNOWN`.
- **Unknown outcome:** a timeout is not a failure. Query or reconcile before retrying with a new reference.
- **Transactional outbox:** write the state change and the event in one database transaction; publish afterwards. Delivery is at least once, so consumers deduplicate.
- **Saga:** a chain of local transactions with compensating actions. A compensation is a new business event (a refund), not a rollback.
- **Retries** with exponential backoff and jitter, behind a circuit breaker.
- **Cards:** Luhn check digit, ISO 8583 messages, tokenisation to keep card numbers out of your systems.

Open source:

- Orchestration: [Hyperswitch](https://github.com/juspay/hyperswitch) (Apache-2.0, payment switch), [Kill Bill](https://github.com/killbill/killbill) (Apache-2.0, billing).
- Workflow and events: [Temporal](https://github.com/temporalio/temporal) (MIT), [Conductor](https://github.com/conductor-oss/conductor) (Apache-2.0), [Debezium](https://github.com/debezium/debezium) (Apache-2.0, can publish the outbox from the database log).
- Messages: [Prowide ISO 20022](https://github.com/prowide/prowide-iso20022) (Apache-2.0), [moov-io/iso8583](https://github.com/moov-io/iso8583) and [moov-io/ach](https://github.com/moov-io/ach) (Apache-2.0), [jPOS](https://github.com/jpos/jPOS) (AGPL-3.0).

## 4. Order matching

- **Price-time priority:** best price first, then first in. **Pro-rata** (share by resting size) is used in some futures and options markets.
- **Order book structure:** a sorted map of price levels (or an array indexed by tick), a FIFO linked list of orders at each level, and a hash map from order ID to node for fast cancel.
- **Auction uncrossing:** at open and close, pick the single price that maximises executable volume, with tie-break rules set by the venue.
- **Determinism:** the same input sequence must produce the same trades. No wall-clock reads or random numbers inside the engine.
- **Execution algorithms** (the client side): TWAP, VWAP, participation of volume, iceberg.

Open source: [exchange-core](https://github.com/exchange-core/exchange-core) (Apache-2.0, Java, matching plus risk on the Disruptor), [Liquibook](https://github.com/enewhuis/liquibook) (BSD-style, C++).

## 5. Sequencing and market data

- **Single writer:** one thread owns the state and reads from a ring buffer, so the book needs no locks.
- **Sequencer and event sourcing:** order all inputs, journal them, rebuild state by replaying from a snapshot.
- **Replicated state machine:** replicas apply the same ordered log (Raft) for failover.
- **Gap detection:** sequence numbers on the feed; recover by retransmission or snapshot plus deltas. Redundant A/B feeds are merged on sequence number.
- **Conflation:** a slow consumer gets the latest value per instrument, not every tick. Acceptable for prices, not for orders or trades.
- **Rolling analytics:** OHLC bars, VWAP, EWMA volatility.

Open source:

- Transport and concurrency: [Aeron](https://github.com/aeron-io/aeron) (includes Aeron Cluster, a Raft implementation), [Agrona](https://github.com/aeron-io/agrona), [Disruptor](https://github.com/LMAX-Exchange/disruptor), [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue). All Apache-2.0.
- Encoding and FIX: [Simple Binary Encoding](https://github.com/aeron-io/simple-binary-encoding) (Apache-2.0), [QuickFIX/J](https://github.com/quickfix-j/quickfixj) (QuickFIX licence, BSD-style), [Artio](https://github.com/artiofix/artio) and [Philadelphia](https://github.com/paritytrading/philadelphia) (Apache-2.0, low-latency FIX).
- Storage: [QuestDB](https://github.com/questdb/questdb), [ClickHouse](https://github.com/ClickHouse/ClickHouse) (both Apache-2.0).

## 6. Pre-trade risk and limits

- **Checks in the order path:** size, notional, price collar, position and credit limit. Each should be constant time on in-memory state.
- **Reserve then commit:** hold funds or position when the order is accepted, adjust on fill, release on cancel. Checking without reserving lets concurrent orders overspend.
- **Token bucket or sliding window** for order rate limits.
- **Kill switch:** cancel everything for a participant or strategy.

Open source: [exchange-core](https://github.com/exchange-core/exchange-core) shows risk and matching in one pipeline.

## 7. Clearing and settlement

- **Gross settlement** (each payment alone) uses more liquidity; **net settlement** (offset, then pay the difference) builds up exposure until it settles.
- **Multilateral netting:** sum each participant's position across all counterparties; the positions total zero.
- **Delivery versus payment:** securities move only if cash moves.
- **Gridlock resolution:** find a set of queued payments that can settle together when none can settle alone. See the Bech–Soramäki algorithm.
- **Novation:** a central counterparty becomes buyer to every seller and seller to every buyer.

Open source: [Mojaloop central-ledger](https://github.com/mojaloop/central-ledger) (Apache-2.0, instant payment clearing), [OR-Tools](https://github.com/google/or-tools) (Apache-2.0, for netting posed as optimisation).

## 8. Reconciliation

- **Staged matching:** exact reference first, then amount, date and counterparty within tolerances, then manual review.
- **One-to-many matching:** a lump-sum bank credit covering several invoices is a subset-sum search; bound it by date and counterparty.
- **Three-way match:** internal ledger, processor report, bank statement.
- **Break queue:** every unmatched item has an owner, an age and a resolution entry. Re-running a file must not duplicate matches.

Open source: I did not find a dominant general-purpose engine (not an exhaustive search). [Splink](https://github.com/moj-analytical-services/splink) (MIT) does probabilistic record linkage, which covers the fuzzy stage.

## 9. Fraud and AML

- **Rules engine** plus score thresholds, with a record of why each decision was made.
- **Velocity features:** counts and sums per card, device or account over sliding windows.
- **Name screening:** normalise, block to narrow candidates, then score with Jaro-Winkler or edit distance.
- **Graph analysis:** cycles, fan-in and fan-out reveal layering and mule accounts.
- **Models:** gradient-boosted trees for labelled fraud, isolation forest for anomalies. Split training data by time to avoid leakage.

Open source: [Tazama](https://github.com/tazama-lf) (Apache-2.0, transaction monitoring), [Jube](https://github.com/jube-home/aml-fraud-transaction-monitoring) (AGPL-3.0), [Watchman](https://github.com/moov-io/watchman) (Apache-2.0) and [yente](https://github.com/opensanctions/yente) (MIT code; the OpenSanctions data has its own terms) for screening, [Flink](https://github.com/apache/flink) (Apache-2.0) for windows.

## 10. Pricing and market risk

- **Curve bootstrapping:** derive discount factors from market instruments, then discount cash flows.
- **Options:** Black-Scholes (closed form), binomial trees (early exercise), Monte Carlo (path dependence), finite differences.
- **Value at Risk:** historical, parametric or Monte Carlo. **Expected shortfall** averages the losses beyond the threshold.

Open source: [QuantLib](https://github.com/lballabio/QuantLib) (BSD-style, C++), [Open Source Risk Engine](https://github.com/OpenSourceRisk/Engine) (BSD-style), [Strata](https://github.com/tradingtechnologies/Strata) (Apache-2.0, Java), [Lean](https://github.com/QuantConnect/Lean) (Apache-2.0) and [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) (LGPL-3.0) for backtesting.

## 11. Lending and interest

- **Day-count conventions:** 30/360, ACT/360 and ACT/365 give different interest for the same dates.
- **Accrual:** accrue daily at higher precision, round when posting, and keep the residual.
- **Level-payment loan:** `payment = P·r / (1 − (1+r)^−n)`; the last instalment absorbs rounding.
- **End-of-day batch:** restartable and idempotent per account and business date.

Open source: [Apache Fineract](https://github.com/apache/fineract) (Apache-2.0, core banking).

## Licence cautions

- **Source-available, not open source:** [Marble](https://github.com/checkmarble/marble) (Elastic License 2.0) and [KurrentDB](https://github.com/kurrent-io/KurrentDB), formerly EventStoreDB (Kurrent License).
- **Copyleft:** jPOS, Jube and [Lago](https://github.com/getlago/lago) (AGPL-3.0), Beancount (GPL-2.0), NautilusTrader (LGPL-3.0). Check obligations before building on them.

## In financial systems

The failures that cost money are usually in the joins: a retry that posts twice, a timeout treated as a decline, a rounding difference that accumulates, a limit checked but not reserved.

## Open questions

- Which of these gets its own note next? Ledger and order matching already have labs (02 and 01).
- How do TigerBeetle and a PostgreSQL ledger compare on a hot account? Lab 02 could measure it.
- Array-indexed book or tree map: where is the crossover? Lab 01 could measure it.
