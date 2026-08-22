# TIDAL Routing Logic  
Token‑Inference Decentralized Allocation Layer

This document defines the deterministic routing logic used by TIDAL to move inference tokens between nodes. Routing is driven entirely by token metadata, node capabilities, and reproducible decision rules. No centralized scheduler exists; routing is emergent, decentralized, and cryptographically accountable.

---

## 🛰️ Routing Goals

The routing system is designed to:

- move workloads through the network **predictably**  
- ensure routing decisions are **deterministic**  
- respect token‑encoded **priority** and **hints**  
- avoid centralized control or opaque heuristics  
- maintain **reproducibility** across implementations  
- support **verification** and auditing  

Routing must be explainable from token metadata and node state alone.

---

## 🔗 Inputs to Routing

Routing decisions are based on:

### **Token Metadata**
- `priority`  
- `workload_class`  
- `routing_hints`  
- `compute_weight`  
- `allocation_policy`  

### **Node Capabilities**
- supported workload classes  
- available compute  
- model compatibility  
- local routing policies  

### **Network Context**
- known neighboring nodes  
- topology awareness  
- latency or locality preferences  
- optional peer discovery mechanisms  

All routing inputs must be used deterministically.

---

## 🧩 Core Routing Concepts

### **1. Compatibility Filtering**
Nodes first determine whether they are compatible with the token:

- workload class supported  
- model availability  
- resource constraints  
- policy constraints  

Incompatible nodes must not accept or execute the token.

---

### **2. Priority‑Aware Routing**
`priority` influences routing order and selection:

- high‑priority tokens may be routed to nodes with lower load  
- low‑priority tokens may be routed to nodes with higher availability  
- priority must not violate determinism  

Priority is a **signal**, not a command.

---

### **3. Routing Hints**
`routing_hints` provide optional guidance:

Examples:
- preferred node capabilities  
- memory requirements  
- latency sensitivity  
- model‑specific constraints  

Hints must be applied deterministically and may influence node selection.

---

### **4. Forwarding vs Acceptance**
Nodes must decide:

- **Accept** — if compatible and allocation rules allow  
- **Forward** — if compatible but cannot allocate  
- **Reject** — if incompatible or policy forbids forwarding  

Forwarding must be deterministic.

---

## 🔄 Routing Decision Flow

A node’s routing logic follows this sequence:

1. **Validate token metadata**  
2. **Check compatibility**  
3. **Evaluate priority and hints**  
4. **Determine local acceptance vs forwarding**  
5. **Select next node deterministically**  
6. **Emit `TOKEN_ROUTE` message**  
7. **Update token state to `routed`**  

Routing must not modify core token metadata.

---

## 🧱 Deterministic Routing Rules

### **Rule 1 — Compatibility First**
Nodes must not accept or forward tokens they cannot execute.

### **Rule 2 — Deterministic Node Selection**
Given identical inputs, routing must select the same next node across implementations.

### **Rule 3 — Priority Influence**
Priority may influence routing order but must not override compatibility or policy constraints.

### **Rule 4 — Policy Enforcement**
Routing must respect:
- strict local execution policies  
- forwarding restrictions  
- fallback behaviors  

### **Rule 5 — No Metadata Mutation**
Nodes may not modify token metadata fields.

---

## 🧭 Node Selection Logic

Node selection must be deterministic.  
Common strategies include:

### **1. Capability‑Weighted Selection**
Nodes are ranked by:
- workload compatibility  
- model availability  
- resource sufficiency  

### **2. Priority‑Weighted Selection**
Higher priority may shift ranking toward lower‑load nodes.

### **3. Hint‑Aware Selection**
Routing hints may adjust ranking based on:
- latency  
- memory  
- model type  

### **4. Tie‑Breaking**
If multiple nodes are equally valid, tie‑breaking must be deterministic:

Examples:
- lexicographic node ID  
- stable hashing  
- deterministic ordering  

Randomness is not allowed.

---

## 🧪 Example Routing Scenarios

### **Scenario 1 — Compatible Node Available**
- workload class supported  
- node has capacity  
- hints match local capabilities  

Result: node accepts token.

### **Scenario 2 — Compatible but Overloaded**
- node supports workload  
- insufficient capacity  
- forwarding allowed  

Result: node forwards token to next compatible node.

### **Scenario 3 — Strict Local Execution**
- policy requires local execution  
- node cannot execute workload  

Result: node fails token with `TOKEN_FAIL`.

### **Scenario 4 — Multiple Valid Nodes**
- several nodes compatible  
- deterministic ranking selects one  

Result: token routed predictably.

---

## 🔐 Routing and Verification

Routing decisions must be verifiable:

- `TOKEN_ROUTE` messages must include routing reason  
- node selection must be reproducible from metadata  
- forwarding must follow allowed transitions  
- routing failures must include explicit reasons  

Future extensions may include:

- cryptographic routing attestations  
- zero‑knowledge routing proofs  

---

## 🚀 Future Extensions

Planned enhancements to routing logic include:

- hierarchical routing trees  
- locality‑aware routing  
- adaptive routing based on network conditions  
- multi‑token batch routing  
- incentive‑aware routing  

These will be documented in future revisions.

---

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Token Model](../docs/token-model.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Protocol Specification](../spec/protocol.md)**  
- **[Architecture](../design/architecture.md)**  
