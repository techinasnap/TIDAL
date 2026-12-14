# TIDAL Protocol Specification

**Version 0.2 (draft, not implemented)**

> **Status:** This is an early design draft. No software implements it yet.
> Values marked `TODO` or `placeholder` are undecided and are good places
> to contribute. This version supersedes v0.1 and the token-routing model
> in `docs/token-model.md`.

---

## 1. Introduction

TIDAL is a protocol for pooling AI inference compute across independent
nodes. Participants who share idle GPU capacity earn credit, and spend
that credit to run their own jobs on other people's GPUs.

Think BitTorrent ratios, but for inference: credit is a record of what
you gave and took. It is not a currency and is not meant to be traded.

### 1.1 Design philosophy

- **No whales.** No single participant should be able to dominate
  routing, credit, or capacity. Small nodes get a fair share.
- **Weighted, not deterministic.** Routing is weighted random selection
  based on capacity, uptime, and audit history.
- **Fair queuing.** Heavy requesters cannot starve light ones.
- **Unpredictable audits.** Challenge jobs look like real jobs, so a node
  cannot cheat selectively.
- **Commodity hardware first.** Consumer GPUs and common open-weight
  models stay relevant.
- **No content logging.** The protocol never records prompts or outputs.

---

## 2. Terminology

| Term | Meaning |
|------|---------|
| **Requester** | A participant submitting an inference job. |
| **Node** | A participant running models and serving jobs. |
| **Coordinator** | v1 only: a single server that tracks nodes, routes jobs, and keeps the ledger. |
| **Relay** | v2: forwards encrypted jobs without seeing content. |
| **Job** | One inference request. |
| **Credit** | Ledger units, measured in generated output tokens, weighted by model class. |
| **Model ID** | An identifier for a specific model and quantization. |
| **Audit job** | A challenge job indistinguishable from a real one, used to verify nodes. |

A single participant can be both a requester and a node.

---

## 3. Topology

### 3.1 v1 (prototype)

```
Requester  <-->  Coordinator  <-->  Node
```

The coordinator registers nodes, assigns jobs, and records the ledger.
It may be written in any language. Nodes may wrap llama.cpp, Ollama, or
similar engines.

### 3.2 v2 and later (goals)

- Relays between requesters and nodes, so no party sees both who is
  asking and what is asked.
- Anonymous credit, so balances are not linked to individual jobs.
- A decentralized coordinator and ledger.

---

## 4. Node lifecycle

### 4.1 `REGISTER`

A node announces itself and the models it serves.

```json
{
  "type": "REGISTER",
  "node_id": "ed25519:ab12...",
  "public_key": "ed25519:ab12...",
  "models": [
    { "model_id": "llama-3-8b-q4", "max_context": 8192 }
  ],
  "capacity": { "gpu_class": "consumer-24gb", "concurrent_jobs": 2 },
  "signature": "..."
}
```

### 4.2 `HEARTBEAT`

Sent periodically (interval `TODO`, placeholder 30s). A node missing
several heartbeats is marked offline.

```json
{
  "type": "HEARTBEAT",
  "node_id": "ed25519:ab12...",
  "free_slots": 1,
  "timestamp": "2026-12-14T18:00:00Z",
  "signature": "..."
}
```

### 4.3 `DEREGISTER`

A node leaves cleanly. Jobs in progress should finish or be reassigned.

---

## 5. Job lifecycle

### 5.1 States

```
submitted -> assigned -> running -> completed
                |           |
                +-----------+--> failed
submitted / assigned / running --> cancelled
submitted / assigned / running --> expired
```

Completed, failed, cancelled, and expired are final. A final job must
never be re-run or re-assigned.

### 5.2 `JOB_SUBMIT`

The requester sends job **metadata only**. No prompt is included.

```json
{
  "type": "JOB_SUBMIT",
  "job_id": "uuid",
  "requester_id": "ed25519:cd34...",
  "model_id": "llama-3-8b-q4",
  "max_output_tokens": 512,
  "expires_at": "2026-12-14T18:05:00Z",
  "nonce": "random",
  "signature": "..."
}
```

The coordinator reserves credit up to `max_output_tokens`.

### 5.3 `JOB_ASSIGN`

The coordinator selects a node (see section 6) and tells both parties.

```json
{
  "type": "JOB_ASSIGN",
  "job_id": "uuid",
  "node_id": "ed25519:ab12...",
  "node_public_key": "ed25519:ab12..."
}
```

The node replies `JOB_ACCEPT` or `JOB_REJECT`. A rejection returns the
job to routing, up to a retry limit (`TODO`).

### 5.4 `JOB_PAYLOAD`

The requester encrypts the prompt to the node's public key and sends it
through the coordinator, which forwards only ciphertext.

```json
{
  "type": "JOB_PAYLOAD",
  "job_id": "uuid",
  "ciphertext": "..."
}
```

### 5.5 `JOB_RESULT`

The node returns the output, encrypted to the requester's public key,
with a count of generated tokens.

```json
{
  "type": "JOB_RESULT",
  "job_id": "uuid",
  "node_id": "ed25519:ab12...",
  "output_tokens": 311,
  "ciphertext": "...",
  "signature": "..."
}
```

Streaming responses are an open question (section 10).

### 5.6 `JOB_FAIL` and `JOB_CANCEL`

`JOB_FAIL` carries a `reason` (for example `model_unavailable`,
`out_of_memory`, `timeout`). `JOB_CANCEL` is sent by the requester.
Reserved credit is released in both cases.

---

## 6. Routing

Routing is **weighted random selection** among eligible nodes.

### 6.1 Eligibility

A node is eligible if it is online, serves the requested `model_id`, and
has a free slot.

### 6.2 Weighting (placeholder)

```
weight = capacity_factor * uptime_factor * audit_factor
```

- Weights are **capped** so no single node can win a disproportionate
  share of jobs.
- The exact formula and caps are `TODO`.

### 6.3 Fair queuing for requesters

The coordinator should apply weighted fair queuing so heavy requesters
cannot starve light ones. A requester's queue share is based on recent
usage, not on credit balance alone. Details are `TODO`.

---

## 7. Credit accounting

### 7.1 Unit

One credit equals one generated output token on a reference model class.
Other model classes use a weight multiplier (`TODO`).

### 7.2 Ledger entry

```json
{
  "entry_id": "uuid",
  "job_id": "uuid",
  "node_id": "ed25519:ab12...",
  "requester_id": "ed25519:cd34...",
  "output_tokens": 311,
  "credit_delta": 311,
  "timestamp": "2026-12-14T18:00:42Z"
}
```

### 7.3 Rules

- Credit is **earned** by the node and **spent** by the requester on
  completion of a job.
- Credit is reserved at submit time and settled to the actual token count.
- Balances cannot go below zero.
- Credit is non-transferable and not redeemable for money.
- **Starter balance:** new participants receive a small grant (`TODO`).
- **Earning cap:** a limit per node per period, so one farm cannot run
  away with the network (`TODO`).
- **Decay:** unused credit shrinks slowly, so hoarding does not pay
  (`TODO`).

---

## 8. Verification

A node's signature proves who sent a result, not that the right model
produced it. Verification is an open problem, but v0.2 proposes:

- **Audit jobs.** The coordinator occasionally submits challenge jobs
  that are indistinguishable from real ones. The outcome updates the
  node's `audit_factor`.
- **Redundancy sampling.** A small fraction of real jobs run on two
  nodes and are compared.
- **Tolerance.** GPU output is not bit-identical across runs, so
  comparison must use similarity checks, not hashes (`TODO`).

Repeated audit failures reduce routing weight and may remove a node.

---

## 9. Privacy and logging

### 9.1 What the protocol records

- Node and requester IDs
- Which node served which job (in v1, the coordinator can see this)
- Model ID, token counts, and timestamps
- Heartbeats and audit outcomes

### 9.2 What the protocol never records

- Prompts
- Outputs
- Any content derived from them

### 9.3 Known limits

- **Nodes see plaintext prompts.** The model must read them.
- **In v1, the coordinator can link a requester to a node.** Relays
  (v2) are intended to close this gap.
- Nothing prevents a node operator from logging locally. The protocol
  cannot enforce this on hardware it does not control.

---

## 10. Open questions

- Streaming responses and partial-result billing
- Unit of credit across different GPUs and model sizes
- Anonymous credit (Privacy Pass-style tokens vs. e-cash)
- Sybil resistance without a hard identity requirement
- Fair-queuing and weighting formulas
- Decentralizing the coordinator and ledger
- Hardware confidential computing for node privacy
- Handling abusive or illegal jobs without reading content

---

## 11. Changes from v0.1

- "Inference token" renamed to **job**. "Credit" now means the ledger unit.
- Deterministic routing replaced with **weighted random** selection.
- `priority`, `compute_weight`, and `allocation_policy` removed.
- Added node registration, heartbeat, credit accounting, verification,
  and a privacy section.
- `result_hash` replaced by signed, encrypted results with token counts.
- Added `model_id`, nonces, expiry, and signatures to messages.
