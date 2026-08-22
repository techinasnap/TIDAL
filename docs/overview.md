# TIDAL Overview  
Token‑Inference Decentralized Allocation Layer

TIDAL is a decentralized protocol for pooling, routing, and allocating **inference compute** across independent nodes using **token‑driven signals**. It defines how compute is contributed, how workloads flow, and how resources are deterministically distributed without centralized schedulers.

This document provides a high‑level conceptual overview of the protocol, its goals, and its core mechanics.

---

## 🌊 What TIDAL Is
TIDAL is a **distributed inference compute network** where nodes contribute processing power into a shared pool.  
Tokens act as dynamic carriers of state that guide:

- workload routing  
- priority and weighting  
- resource allocation  
- node participation and incentives  

The protocol is designed to be **deterministic**, **transparent**, and **cryptographically accountable**.

---

## 🧠 Why TIDAL Exists
Modern AI inference is centralized, expensive, and dependent on single‑provider infrastructure.  
This creates bottlenecks, high costs, and limited access.

TIDAL proposes a different model:

> **Inference compute as a decentralized, token‑weighted resource marketplace.**

This enables:
- shared compute across many nodes  
- token‑based incentives and routing  
- adaptive workload balancing  
- permissionless participation  
- predictable, reproducible allocation rules  

---

## ⚙️ Core Principles

### **1. Token‑Driven Routing**
Tokens encode routing metadata such as:
- priority  
- required compute class  
- expected cost  
- allocation weight  

Nodes use these signals to decide how workloads move through the network.

### **2. Deterministic Allocation**
Allocation rules are:
- predictable  
- reproducible  
- verifiable  
- independent of centralized control  

This ensures fairness and transparency.

### **3. Compute Pooling**
Nodes contribute inference capacity into a shared pool.  
The protocol defines how this capacity is measured, advertised, and consumed.

### **4. Distributed Enforcement**
No central coordinator exists.  
Rules are enforced through:
- token metadata  
- deterministic logic  
- cryptographic verification  

---

## 🔗 High‑Level Flow

1. A workload enters the network with an associated inference token.  
2. The token’s metadata determines routing and priority.  
3. Nodes evaluate the token and decide whether to accept, forward, or reject.  
4. Allocation logic determines how compute is distributed.  
5. Results are returned through the same deterministic flow.

This creates a **self‑balancing inference network**.

---

## 🧩 Components of the Protocol

- **Inference Tokens** — carriers of routing and allocation signals  
- **Node Model** — defines how nodes participate and contribute compute  
- **Allocation Engine** — deterministic resource distribution logic  
- **Routing Logic** — token‑weighted workload flow  
- **State Model** — reproducible transitions and verification rules  

Each component is documented separately in `docs/` and `spec/`.

---

## 🚀 Current Status
TIDAL is in early development.  
Initial goals include:

- defining core terminology  
- establishing token metadata structure  
- drafting allocation and routing rules  
- building a prototype inference engine  
- modeling distributed node behavior  

---

## 📚 Related Documents
- **[Token Model](../docs/token-model.md)**  
- **[Protocol Specification](../spec/protocol.md)**  
- **[Architecture](../design/architecture.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Routing Logic](../docs/routing.md)**  

---

## 📝 Contributing
See `CONTRIBUTING.md` for guidelines on how to participate in protocol development.
