# TIDAL Architecture  
Token‑Inference Decentralized Allocation Layer

This document describes the high‑level architecture of the TIDAL protocol. It explains how core components interact, how inference tokens move through the system, and how nodes coordinate deterministic routing and allocation without centralized control.

---

## 🧱 Architectural Overview

TIDAL is built around five core architectural layers:

1. **[Token Layer](ca://s?q=Explain_TIDAL_token_layer)** — defines inference tokens and their metadata  
2. **[Routing Layer](ca://s?q=Explain_TIDAL_routing_layer)** — moves tokens between nodes deterministically  
3. **[Allocation Layer](ca://s?q=Explain_TIDAL_allocation_layer)** — distributes compute based on token signals  
4. **[Execution Layer](ca://s?q=Explain_TIDAL_execution_layer)** — performs inference workloads  
5. **[Verification Layer](ca://s?q=Explain_TIDAL_verification_layer)** — ensures integrity, reproducibility, and correctness  

These layers form a pipeline that transforms workloads into deterministic, verifiable inference results.

---

## 🌊 1. Token Layer

The Token Layer defines the structure and behavior of **Inference Tokens**, the core primitive of the protocol.

Responsibilities:
- encode workload metadata  
- define routing and allocation signals  
- maintain deterministic state transitions  
- ensure immutability of core fields  

Tokens are created when workloads enter the network and guide all subsequent decisions.

See: **[Token Model](../docs/token-model.md)**

---

## 🛰️ 2. Routing Layer

The Routing Layer determines how tokens move between nodes.

Responsibilities:
- evaluate token metadata  
- select compatible nodes  
- apply deterministic routing rules  
- forward tokens with `TOKEN_ROUTE` messages  
- avoid centralized schedulers  

Routing is influenced by:
- workload class  
- priority  
- routing hints  
- node capabilities  
- network topology  

Routing must be reproducible across all implementations.

See: **[Routing Logic](../docs/routing.md)**

---

## ⚙️ 3. Allocation Layer

The Allocation Layer decides how much compute a node should allocate to a token.

Responsibilities:
- evaluate `compute_weight`  
- apply allocation policies  
- determine acceptance vs forwarding  
- reserve compute resources  
- produce `TOKEN_ALLOCATE` messages  

Allocation must be:
- deterministic  
- fair  
- reproducible  
- independent of external context  

See: **[Allocation Logic](../docs/allocation.md)**

---

## 🧠 4. Execution Layer

The Execution Layer performs the actual inference work.

Responsibilities:
- run model workloads  
- manage compute resources  
- produce execution metadata  
- generate result hashes  
- update token state to `executing` and `completed`  

Execution must follow:
- model compatibility rules  
- deterministic behavior  
- reproducible output hashing  

Nodes may use any inference engine internally as long as results are deterministic and verifiable.

---

## 🔐 5. Verification Layer

The Verification Layer ensures correctness and integrity across the protocol.

Responsibilities:
- validate token metadata  
- verify state transitions  
- hash results for reproducibility  
- prevent replay attacks  
- optionally support zero‑knowledge verification (future extension)  

Verification ensures that nodes cannot:
- alter token metadata  
- forge results  
- bypass allocation rules  

See: **[Protocol Specification](../spec/protocol.md)**

---

## 🔄 End‑to‑End Flow

Below is the high‑level flow of a workload through TIDAL:

1. **Token Creation**  
   Workload enters the network and receives an inference token.

2. **Routing**  
   Token is evaluated and forwarded to a compatible node.

3. **Allocation**  
   Node accepts the token and reserves compute resources.

4. **Execution**  
   Node performs inference work and produces a result hash.

5. **Completion**  
   Token is finalized and results are returned.

6. **Verification**  
   Token and results are validated for integrity and reproducibility.

This pipeline is deterministic and decentralized.

---

## 🧩 Node Architecture

A TIDAL node consists of the following internal components:

- **Token Validator** — checks metadata integrity  
- **Routing Engine** — evaluates routing rules  
- **Allocation Engine** — applies deterministic allocation logic  
- **Execution Engine** — performs inference workloads  
- **State Manager** — handles token lifecycle transitions  
- **Verification Module** — hashes results and validates transitions  

Nodes may differ in implementation details but must follow the protocol spec.

---

## 🕸️ Network Architecture

TIDAL does not prescribe a specific transport layer. Nodes may communicate over:

- HTTP/HTTPS  
- QUIC  
- libp2p  
- custom transports  

The protocol defines **message semantics**, not transport semantics.

This ensures:
- interoperability  
- flexibility  
- decentralized deployment  
- compatibility with heterogeneous environments  

---

## 🚀 Future Architectural Extensions

Planned enhancements include:

- distributed model hosting  
- hierarchical routing trees  
- multi‑token batch execution  
- adaptive compute weighting  
- cryptographic incentive mechanisms  
- zero‑knowledge verification  

These will be added in future versions of the architecture document.

---

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Token Model](../docs/token-model.md)**  
- **[Protocol Specification](../spec/protocol.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Routing Logic](../docs/routing.md)**  
