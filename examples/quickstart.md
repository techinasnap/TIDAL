# TIDAL Quickstart  
Token‑Inference Decentralized Allocation Layer

This quickstart provides a minimal, end‑to‑end walkthrough of how a workload enters the TIDAL network, becomes an inference token, and flows through routing, allocation, and execution inside a simple reference node.

It is intentionally language‑agnostic and focuses on protocol behavior rather than implementation details.

---

## 🚀 1. Create a Minimal Node

A TIDAL node needs five basic components:

- Token Validator — checks metadata integrity  
- Routing Engine — decides where tokens go  
- Allocation Engine — determines acceptance vs forwarding  
- Execution Engine — performs inference work  
- State Manager — updates token lifecycle  

For quickstart purposes, create a simple node object:

```text
node:
  id: "node-1"
  capacity: 100
  supported_classes: ["text"]
```
This node can execute text workloads and has a compute capacity of 100 units.

## 🌱 2. Create a Workload
A workload is any inference request.
For example:

```text
workload:
  type: "text"
  input: "Hello, world!"
```
When this workload enters the network, it receives an **Inference Token**.

## 🧩 3. Generate an Inference Token
Tokens encode routing and allocation metadata.

Example token:

```text
token:
  token_id: "tidal-001"
  workload_class: "text"
  compute_weight: 20
  priority: 1
  routing_hints: []
  allocation_policy:
    min_compute: 10
    max_compute: 50
  state: "created"
```
This token requires 20 units of compute and has a simple allocation policy.

## 🛰️ 4. Route the Token
The node evaluates:

- workload class → supported
- compute weight → within capacity
- priority → normal
- routing hints → none
- allocation policy → compatible

Routing decision: **accept locally**.

Emit a ```TOKEN_ROUTE``` message:

```text
TOKEN_ROUTE:
  token_id: "tidal-001"
  from_node: "entry"
  to_node: "node-1"
  routing_reason: "compatible"
```
Token state becomes: ```routed```.

## ⚙️ 5. Allocate Compute
Node checks:

- available capacity (100)
- required compute (20)
- policy constraints (min 10, max 50)

Allocation decision: **accept**.

Emit a ```TOKEN_ALLOCATE``` message:

```text
TOKEN_ALLOCATE:
  token_id: "tidal-001"
  node_id: "node-1"
  allocated_compute: 20
```
Token state becomes: ```allocated```.

## 🧠 6. Execute the Workload
Node performs inference work using its execution engine.

Emit a ```TOKEN_EXECUTE``` message:

```text
TOKEN_EXECUTE:
  token_id: "tidal-001"
  node_id: "node-1"
  execution_metadata:
    model: "example-text-model"
    duration_ms: 42
  result_hash: "abc123"
```
Token state becomes: ```executing```.

## 🏁 7. Complete the Token
Execution finishes successfully.

Emit a ```TOKEN_COMPLETE``` message:

```text
TOKEN_COMPLETE:
  token_id: "tidal-001"
  result_hash: "abc123"
  completion_state: "success"
```
Token state becomes: ```completed```.

## 📚 Next Steps
To continue building out TIDAL:

- Implement a real Execution Engine
- Add multiple nodes and test deterministic routing
- Simulate capacity exhaustion and forwarding
- Add result verification and hashing
- Expand token metadata for more complex workloads

See related documents:

Token Model (docs/token-model.md)

Allocation Logic (docs/allocation.md)

Routing Logic (docs/routing.md)

Protocol Specification (spec/protocol.md)

## 📚 Related Documents

- **[Overview](../docs/overview.md)**  
- **[Token Model](../docs/token-model.md)**  
- **[Allocation Logic](../docs/allocation.md)**  
- **[Routing Logic](../docs/routing.md)**  
- **[Protocol Specification](../spec/protocol.md)**  