# TIDAL Token Model  
Token‑Inference Decentralized Allocation Layer

Inference Tokens are the core primitive of TIDAL. They act as **dynamic carriers of state** that encode routing, priority, cost, and allocation signals for workloads moving through the decentralized inference network.

This document defines the token structure, metadata fields, lifecycle, and behavioral rules that govern how tokens influence compute pooling and deterministic allocation.

---

## 🧩 What Is an Inference Token?

An **Inference Token** represents a unit of work entering the TIDAL network.  
It contains metadata describing:

- the workload’s requirements  
- its routing constraints  
- its priority and weighting  
- its expected compute cost  
- its allocation behavior  

Nodes use this metadata to make deterministic decisions about accepting, forwarding, or rejecting workloads.

Tokens are **not** currency.  
They are **state objects** that guide how inference compute is distributed.

---

## ⚙️ Token Structure

Each token contains a structured metadata object.  
Fields may evolve as the protocol matures, but the initial model includes:

### **1. `token_id`**
A unique identifier for the token.  
Used for tracking, verification, and state transitions.

### **2. `workload_class`**
Defines the type of inference workload, such as:
- text  
- vision  
- audio  
- multimodal  
- custom model class  

Nodes use this to determine compatibility.

### **3. `compute_weight`**
A deterministic measure of expected compute cost.  
Used for:
- allocation  
- routing  
- fairness  
- load balancing  

### **4. `priority`**
Indicates the workload’s urgency or importance.  
Higher priority influences routing decisions.

### **5. `routing_hints`**
Optional metadata that guides workload flow, such as:
- preferred node capabilities  
- latency sensitivity  
- memory requirements  
- model‑specific constraints  

### **6. `allocation_policy`**
Defines how compute should be distributed, e.g.:
- minimum required compute  
- maximum allowed compute  
- deterministic allocation rules  
- fallback behavior  

### **7. `state`**
Represents the token’s current lifecycle stage:
- `created`  
- `routed`  
- `allocated`  
- `executing`  
- `completed`  
- `failed`  

---

## 🔄 Token Lifecycle

Inference Tokens move through a deterministic lifecycle:

1. **Creation**  
   A workload enters the network and receives a token with initial metadata.

2. **Routing**  
   Nodes evaluate the token and decide whether to accept or forward it.

3. **Allocation**  
   The allocation engine determines how compute is distributed based on token metadata.

4. **Execution**  
   Nodes perform inference work according to the token’s requirements.

5. **Completion**  
   Results are returned through the same deterministic flow.

6. **Finalization**  
   The token is marked complete and archived for verification or auditing.

---

## 🧠 Behavioral Rules

Inference Tokens follow strict deterministic rules:

### **1. Tokens must be reproducible**
Given the same metadata and network state, routing and allocation must produce identical results.

### **2. Tokens must be verifiable**
Nodes must be able to cryptographically verify:
- token integrity  
- metadata authenticity  
- state transitions  

### **3. Tokens must be immutable**
Metadata cannot be altered after creation, except for allowed state transitions.

### **4. Tokens must be portable**
Tokens must be able to move across nodes without relying on centralized infrastructure.

### **5. Tokens must encode enough information for autonomous routing**
Nodes should not require external context to make decisions.

---

## 🔗 Interaction With Nodes

Nodes interact with tokens by:

- evaluating metadata  
- determining compatibility  
- applying deterministic allocation logic  
- performing inference work  
- updating token state  
- forwarding tokens when necessary  

Nodes do **not** modify core metadata fields.

---

## 🧮 Deterministic Weighting

The `compute_weight` field is central to TIDAL’s fairness model.  
It ensures:

- predictable resource distribution  
- transparent cost modeling  
- reproducible allocation outcomes  

Future versions may include:
- dynamic weighting  
- model‑specific cost curves  
- multi‑dimensional compute profiles  

---

## 🚀 Future Extensions

Planned expansions to the token model include:

- cryptographic signatures  
- zero‑knowledge verification  
- multi‑token batch workloads  
- hierarchical token routing  
- token‑based incentive mechanisms  

These will be documented in future versions of the protocol spec.

---

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Protocol Specification](../spec/protocol.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Routing Logic](../docs/routing.md)**  
- **[Architecture](../design/architecture.md)**  
