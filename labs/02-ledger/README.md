# Lab 02: Ledger

Double-entry ledger. Entries sum to zero per currency and are never updated or deleted.

- [ ] Idempotent posting; concurrent retries never double-post
- [ ] Compare row locks, conditional updates and serializable isolation
- [ ] Outbox with deduplicating consumers
- [ ] `PENDING` state and reconciliation for unknown outcomes
- [ ] Invariants hold after random kills and network faults
