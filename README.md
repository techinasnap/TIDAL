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

- **Re