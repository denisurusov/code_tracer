```yaml
id: noteworthy-bank-record-stores
type: noteworthy
title: Decision — verdicts as a file tree; ledger in Postgres with a daily hash export
status: active
review: proposed
summary:
  origin: machine
  pinned: true
  updatedAt: 2026-12-27T00:00:00Z
provenance:
  conversationId: konspekt-delivery-map
  timestamp: 2026-12-27T00:00:00Z
createdAt: 2026-12-27T00:00:00Z
updatedAt: 2026-12-27T00:00:00Z
```
# Decision: verdicts as a file tree; ledger in Postgres with a daily hash export

**Decision.**

1. **Verdict store.** One JSON file per verdict, `verdicts/{sha256}.json`, in
   object storage with write-once retention.
2. **Ledger store.** A Postgres table of `ledger-event`s with a `prev_hash`
   column, plus projection tables for `ledger-row` and `state-pointer`.
3. **Daily export.** Each `lineKey` has its own chain, so the export is a file
   listing the latest event hash for every `lineKey`. It is written once a day to
   the same write-once storage as the verdicts.

**Why a file tree for verdicts.** A verdict is an audit record and needs its own
retention policy. A file can be read without registry tooling, and its name is
already its identity.

**Why Postgres for the ledger.** The exposure owner and the console query it
every day, and several writers append to it. JSON lines are simple to replay and
handle neither need well.

**Why the export.** A database administrator can rewrite rows and recompute every
later hash, which leaves a chain that verifies against itself. The exported
hashes sit outside the database and reveal the change. Changes made and reversed
between two exports stay undetected, and one day is the accepted interval.

**Rejected: verdicts as OCI artifacts.** This keeps one storage technology, and
it exposes audit records to registry cleanup rules.

**Rejected: JSON lines as the ledger store.** Closest to the append-only pattern
in `noteworthy-ledger-substrate`. The pattern is kept here by the hash chain, the
replayable projections and the export.

**Binds:** §5 and §7 of `artifact-deployment-topology`. **Implements:**
`noteworthy-ledger-substrate`.
**Open:**
1. Retention periods for verdicts and exports. Bank policy.
2. Who verifies the chain against the exports. Activity S6 in
   `artifact-operating-model` is the natural place.
