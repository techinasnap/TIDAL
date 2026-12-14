# TIDAL: Token‑Inference Decentralized Allocation Layer

**BitTorrent for AI inference.**

Got a GPU that's idle? Serve inference for others and earn credit. Need
more compute than you have? Spend that credit on someone else's GPU.
Inference traded for inference, with no middleman.

> 🙋 **This is an idea looking for builders.** I'm a sysadmin and an
> old-school PHP developer, not a distributed-systems engineer. Fork it,
> build it, rename it. **Pull requests, issues, and discussion are very
> welcome.**

---

## 🌊 Overview

TIDAL is a concept for a decentralized protocol that pools inference
compute across independent nodes. Think crypto mining's "contribute
hardware, earn tokens," but the work is useful (running models for
other people) and the tokens are credit, not a currency.

## ⚙️ How it works

- **Share:** run a node and contribute idle GPU capacity.
- **Earn:** every token you generate for the network earns credit.
- **Spend:** use credit to run your own jobs on other nodes.
- **Route:** jobs go to any available node with the right model loaded.

Credit is meant to work like a torrent ratio: a record of what you gave
and took. It isn't intended to be cashed out or traded.

## 🧭 Architecture (concept)

Three roles, so no single party sees both who is asking and what is
being asked:

- **Requester:** submits an inference job, paying with credit.
- **Relay** (v2): forwards encrypted jobs without seeing the content,
  inspired by Tor relays.
- **Compute node:** runs the model and returns the result. Sees the
  prompt, not who sent it.

**v1 prototype:** requesters talk to compute nodes through a single
coordinator (HTTP plus a database). Relays, anonymous credit, and
decentralization come later. Any language works. The coordinator could
be PHP, Go, or Python, and node agents can wrap llama.cpp or Ollama.

## 🔒 Principles

- **No content logging.** The protocol never records prompts or outputs.
  It tracks only what the network needs to function: which nodes are
  online and how many tokens each has served.
- **Reciprocity, not speculation.** No market price, no token to pump.
- **Permissionless.** Anyone with a GPU and a model can join.
- **No central coordinator** (long-term goal).

## ❓ Open problems

These are the hard parts, and good places to contribute:

- **Verification:** proving a node ran the right model honestly
  (spot-checks, redundancy).
- **Unit of credit:** a fair way to weigh different GPUs and model sizes.
- **Anonymous credit:** tracking credit without linking users to jobs.
- **Sybil and fake-work resistance.**
- **Node privacy limits:** compute nodes see plaintext prompts. Hardware
  confidential computing may help later.
- **Decentralizing the coordinator and ledger.**

Related projects worth studying: Bittensor, Petals, Akash, Gensyn.

## 🤝 Contributing

Open to PRs! Spec edits, diagrams, critiques, and prototypes are all
welcome. See `CONTRIBUTING.md`, and use Issues or Discussions for ideas.

## ⚠️ Status and disclaimer

TIDAL is an **idea and early design exploration**, not a running
network or a product. No software here operates as a service, and
nothing in this repository is legal, financial, or security advice.
Provided as-is under the MIT License, without warranty.

Anyone who builds or runs a node based on these ideas is responsible
for their own compliance with the laws where they operate.

## 📄 License

MIT License