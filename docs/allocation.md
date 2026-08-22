# TIDAL Allocation Logic  
Token‑Inference Decentralized Allocation Layer

This document describes the **deterministic allocation logic** used by TIDAL to distribute inference compute across nodes based on token metadata. Allocation is central to fairness, reproducibility, and transparency in the protocol.

---

## 🧮 Allocation Goals

The allocation system is designed to:

- ensure **predictable** distribution of compute  
- respect **token‑encoded policies**  
- remain **independent** of centralized schedulers  
- be **reproducible** across implementations  
- support **verification** and auditing  

Allocation decisions must be explainable from token metadata and node state alone.

---

## ⚙️ Inputs to Allocation

Allocation decisions are based on the following inputs:

- **Token metadata**  
  - `compute_weight`  
  - `priority`  
  - `workload_class`  
  - `allocation_policy`  
  - `routing_hints`  

- **Node state**  
  - available compute capacity  
  - current load  
  - supported workload classes  
  - local policies  

- **Network context (optional)**  
  - known neighboring nodes  
  - topology awareness  
  - latency or locality preferences  

All inputs must be used in a deterministic way.

---

## 🧩 Core Allocation Concepts

### **1. Compute Weight**

`compute_weight` represents the expected cost of executing the workload.

Uses:
- capacity planning  
- fairness modeling  
- routing decisions  
- admission control  

Nodes must treat `compute_weight` as a **deterministic signal**, not a suggestion.

---

### **2. Allocation Policy**

`allocation_policy` defines how compute should be distributed. Examples:

- minimum required compute  
- maximum allowed compute  
- strict vs flexible allocation  
- fallback behavior (forward vs reject)  

Policies must be enforced consistently across nodes.

---

### **3. Acceptance vs Forwarding**

For each token, a node must decide:

- **Accept** — allocate compute and proceed to execution  
- **Forward** — route the token to another node  
- **Reject** — fail the token if no valid allocation is possible  

This decision must be deterministic given the inputs.

---

## 🔄 Allocation Decision Flow

A node’s allocation logic follows this high‑level flow:

1. **Validate token metadata**  
2. **Check workload compatibility**  
3. **Evaluate compute capacity vs `compute_weight`**  
4. **Apply `allocation_policy` constraints**  
5. **Decide: accept, forward, or reject**  
6. **If accepted, reserve compute and emit `TOKEN_ALLOCATE`**  

Each step must be reproducible.

---

## 🧱 Deterministic Allocation Rules

### **Rule 1 — Capacity Check**

A node must not accept a token if:

- available capacity < required capacity derived from `compute_weight`  
- accepting the token would violate local safety thresholds  

### **Rule 2 — Policy Enforcement**

`allocation_policy` must be applied exactly as encoded:

- if minimum compute cannot be met → forward or reject  
- if maximum compute would be exceeded → reject  
- if policy requires local execution → do not forward  

### **Rule 3 — Priority Handling**

Higher `priority` may influence:

- ordering of allocation decisions  
- preemption of lower‑priority workloads (if supported)  

Priority must not violate determinism.

### **Rule 4 — Reproducibility**

Given identical:
- token metadata  
- node capacity  
- network context  

The allocation decision must be identical across implementations.

---

## 🧠 Allocation Outputs

When a node accepts a token, it must produce:

- `allocated_compute` — the amount of compute reserved  
- `allocation_policy` — the policy applied  
- `node_id` — the allocating node  
- `timestamp` — allocation time  
- updated token state (`allocated`)  

These are emitted via `TOKEN_ALLOCATE`.

---

## 🧪 Example Allocation Scenarios

### **Scenario 1 — Sufficient Capacity**

- `compute_weight` = medium  
- node has ample capacity  
- policy allows flexible allocation  

Result: node accepts, reserves compute, proceeds to execution.

### **Scenario 2 — Insufficient Capacity, Forward Allowed**

- `compute_weight` = high  
- node capacity is low  
- policy allows forwarding  

Result: node forwards token using `TOKEN_ROUTE`.

### **Scenario 3 — Strict Local Execution**

- policy requires local execution  
- node capacity is insufficient  

Result: node fails token with `TOKEN_FAIL` and appropriate reason.

---

## 🔐 Allocation and Verification

Allocation decisions must be verifiable:

- capacity at time of decision should be auditable  
- `allocated_compute` must match node’s internal accounting  
- policy enforcement must be demonstrable from metadata  

Future extensions may include:

- cryptographic proofs of allocation  
- zero‑knowledge capacity attestations  

---

## 🚀 Future Extensions

Planned enhancements to allocation logic include:

- dynamic compute weighting  
- multi‑token batch allocation  
- adaptive policies based on network conditions  
- incentive‑aware allocation models  

These will be documented in future revisions of this file.

---

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Token Model](../docs/token-model.md)**  
- **[Protocol Specification](../spec/protocol.md)**  
- **[Routing Logic](../docs/routing.md)**  
- **[Architecture](../design/architecture.md)**  
