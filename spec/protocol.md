# TIDAL Protocol Specification  
Token‑Inference Decentralized Allocation Layer

This document defines the formal specification for the TIDAL protocol, including message formats, node responsibilities, state transitions, routing behavior, and deterministic allocation rules. It serves as the authoritative reference for implementers of TIDAL nodes, engines, and tooling.

---

## 📘 1. Introduction

TIDAL is a decentralized protocol for pooling, routing, and allocating inference compute across independent nodes using **token‑driven signals**.  
The protocol defines:

- how workloads enter the network  
- how inference tokens encode routing and allocation metadata  
- how nodes evaluate and process workloads  
- how deterministic allocation ensures fairness and reproducibility  
- how results flow back through the network  

This specification describes the rules required for interoperable implementations.

---

## 🧩 2. Core Entities

### **2.1 Inference Token**
A structured metadata object representing a unit of work.  
Defined in detail in `docs/token-model.md`.

### **2.2 Node**
An independent participant that contributes inference compute and processes workloads.

Nodes must implement:
- token evaluation  
- routing logic  
- allocation logic  
- execution engine  
- state transition handling  

### **2.3 Workload**
The actual inference request associated with a token.  
May be text, vision, audio, multimodal, or custom.

### **2.4 Allocation Engine**
Deterministic logic that decides how compute is distributed based on token metadata.

### **2.5 Routing Layer**
Rules governing how tokens move between nodes.

---

## 🔗 3. Message Types

TIDAL uses structured messages for communication between nodes.  
All messages must be deterministic, serializable, and cryptographically verifiable.

### **3.1 `TOKEN_CREATE`**
Issued when a workload enters the network.

Fields:
- `token_id`
- `workload_class`
- `compute_weight`
- `priority`
- `routing_hints`
- `allocation_policy`

### **3.2 `TOKEN_ROUTE`**
Sent when a node forwards a token to another node.

Fields:
- `token_id`
- `from_node`
- `to_node`
- `routing_reason`
- `state_before`
- `state_after`

### **3.3 `TOKEN_ALLOCATE`**
Indicates that a node has accepted a token and allocated compute.

Fields:
- `token_id`
- `node_id`
- `allocated_compute`
- `allocation_policy`
- `timestamp`

### **3.4 `TOKEN_EXECUTE`**
Represents execution of the workload.

Fields:
- `token_id`
- `node_id`
- `execution_metadata`
- `result_hash`

### **3.5 `TOKEN_COMPLETE`**
Final message indicating successful completion.

Fields:
- `token_id`
- `result_hash`
- `completion_state`

### **3.6 `TOKEN_FAIL`**
Indicates failure at any stage.

Fields:
- `token_id`
- `node_id`
- `failure_reason`
- `state_at_failure`

---

## 🔄 4. Token State Model

Inference Tokens move through a deterministic lifecycle. Each transition is reproducible, verifiable, and governed by strict protocol rules.

### **4.1 State Diagram**

The token lifecycle can be represented as:

created → routed → allocated → executing → completed  
                      ↘  
                       failed

### **4.2 Allowed States**

- **created** — Token is initialized with metadata and workload information.  
- **routed** — Token has been forwarded to a node based on routing logic.  
- **allocated** — A node has accepted the token and reserved compute resources.  
- **executing** — The workload is actively being processed.  
- **completed** — Execution finished successfully; results are finalized.  
- **failed** — Execution or routing terminated due to an error or constraint.

### **4.3 State Transition Rules**

Transitions must follow deterministic rules:

- `created → routed`  
  Token enters the network and is evaluated for initial routing.

- `routed → allocated`  
  A node accepts the token and commits compute resources.

- `allocated → executing`  
  Workload execution begins.

- `executing → completed`  
  Execution finishes successfully; results are hashed and returned.

- `executing → failed`  
  Execution fails due to incompatibility, resource exhaustion, or protocol violation.

### **4.4 Determinism Requirements**

- Given identical token metadata and network conditions, transitions must produce identical outcomes.  
- Nodes may not modify core metadata fields.  
- Invalid transitions must be rejected.  
- Completed or failed tokens must not re‑enter the lifecycle.


---

## ⚙️ 5. Node Responsibilities

Nodes must implement the following behaviors:

### **5.1 Token Validation**
Nodes must verify:
- token integrity  
- metadata authenticity  
- allowed state transitions  

### **5.2 Routing Decision**
Nodes evaluate:
- workload class  
- compute weight  
- priority  
- routing hints  
- local capacity  

Routing decisions must be deterministic.

### **5.3 Allocation Decision**
Nodes determine:
- whether they can accept the workload  
- how much compute to allocate  
- whether to forward or reject  

Allocation must follow the token’s `allocation_policy`.

### **5.4 Execution**
Nodes must execute workloads according to:
- model compatibility  
- compute availability  
- deterministic execution rules  

### **5.5 Result Handling**
Nodes must:
- produce a result hash  
- return results via deterministic routing  
- finalize token state  

---

## 🧮 6. Deterministic Allocation Rules

Allocation is governed by the token’s `compute_weight` and `allocation_policy`.

### **6.1 Allocation Inputs**
- token metadata  
- node capacity  
- network state  
- routing hints  

### **6.2 Allocation Outputs**
- `allocated_compute`  
- acceptance or forwarding decision  
- updated token state  

### **6.3 Determinism Requirement**
Given identical inputs, allocation must produce identical outputs across all nodes.

---

## 🛰️ 7. Routing Rules

Routing is token‑driven and deterministic.

### **7.1 Routing Inputs**
- priority  
- workload class  
- routing hints  
- node capabilities  
- network topology  

### **7.2 Routing Outputs**
- next node  
- routing reason  
- updated state  

### **7.3 Routing Constraints**
- nodes may not modify token metadata  
- routing must follow allowed transitions  
- routing must be reproducible  

---

## 🔐 8. Verification & Integrity

Nodes must support:

### **8.1 Token Integrity Checks**
- metadata hashing  
- signature verification  
- state validation  

### **8.2 Result Verification**
- result hashing  
- optional zero‑knowledge proofs (future extension)

### **8.3 Replay Protection**
Tokens must not be re‑executed or re‑allocated once finalized.

---

## 🚀 9. Future Extensions

Planned additions to the protocol include:

- multi‑token batch workloads  
- hierarchical routing  
- cryptographic incentive mechanisms  
- zero‑knowledge verification  
- distributed model hosting  
- adaptive compute weighting  

These will be added in future versions of the specification.

---

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Token Model](../docs/token-model.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Routing Logic](../docs/routing.md)**  
- **[Architecture](../design/architecture.md)**  

