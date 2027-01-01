# Forge Memory — context that survives the conversation

The memory system behind **Forge**: a set of cooperating layers that decide what an AI agent sees on this call, what it keeps for the next one, and what it is allowed to forget.

> Most Forge source is private. This page describes outcomes and the ideas behind them — not a build guide.

## The problem

An agent that re-sends its whole history on every call gets slower, more expensive and measurably worse as the conversation grows: the one useful evidence is buried under tool output from two hours ago. A bigger context window delays that failure; it does not fix it.

Forge treats context as an **economy** instead of a bin: retrieval proposes, promotion decides, consolidation rewrites, and decay removes. Every layer is benchmarked against a replayable baseline, and losing ideas are kept on the record.

## The layers

**1 · Associative recall** — lexical and vector search run as separate engines and an adaptive policy picks where each one is strongest. Code-aware tokenisation, chunking and reranking sit on top.

**2 · Vertex — conversation graph memory** — a separate index that follows proposals, decisions and commitments across conversations. Turns are linked by similarity and reference, so a query can walk a neighbourhood of related evidence (two hops, both directions) instead of only matching text. Replay of held-out replies checks that it actually recovers what was said.

**3 · 4D / Phyllotaxis — geometric retrieval** — an embedding-free candidate finder. Items are placed on a 4-dimensional torus by golden-angle (sunflower / phyllotaxis) geometry, and distance on that shape stands in for cosine similarity: zero vectors, zero embedding calls, built for the hot path. The same golden-angle placement also drives a parallel byte-target search that hands each worker a maximally spread slice of the target.

**4 · Consolidation, promotion and sleep** — memories are promoted into durable stores, decayed, reconsolidated after new evidence, and swept nightly. A verified correction can outlive the conversation it was learned in; an unverified one cannot.

## What it measured

All numbers come from stored benchmark runs in the Forge workspace; each is reproducible with `node --test` / `.data` replay harnesses on the private side.

| Benchmark | Result |
| --- | --- |
| Hybrid retrieval — 5,092 files, 5,146 chunks, 25 queries | **100% recall@6, 92% top-1, 68 ms median** (p95 ~76 ms) |
| — of which: embeddings alone | 88% recall@6, 84% top-1, 24 ms |
| — of which: golden-angle geometry alone | 68% recall@6, 20% top-1, 68 ms |
| Vertex graph index — 496 vertices, 519 observations, 263 links | **~0.06 ms median lookup**, p95 ~0.14 ms, inside a 20 ms budget; 0 false positives on negative controls |
| Historical task replay — 18 sessions, 42 labelled tasks, 68 required targets, 2,500-char budget | used to tune task-aware, diversity-aware context selection |
| Node memory reuse — repeated searches, 12 workers, 10 runs | **up to 79.5% less CPU time** than the same algorithm without memory |

The honest read: geometry alone loses to embeddings on quality — it wins on cost and complementarity. Mixed in adaptively, the combination beats either engine on its own. That result, not the folklore, is why the hybrid exists.

## Load-aware distributed compute

Memory work is not free, so Forge spreads it: a small compute pool (Mac Studio, a Linux box, a VPS) where remote workers pick up non-model work — snapshot compaction, source analysis and search.

- **Resource-aware scheduling** — workers are chosen by CPU load, free memory, network latency and active jobs; the local VPS is the fallback.
- **Measured offload**: snapshot compaction peak memory **89 → 23 MiB**, runtime **1,152 → 376 ms** when moved to a remote worker.
- **Bounded caches** — history and transcript caches capped at 16 MiB each with automatic expiry, across three replicas.
- **Remote-first inference** — preferred hosts answer first; the VPS answers last.

## Why it's shaped like this

Three beliefs, each one earned from a measurement:

1. **Retrieval is not the product — selection is.** The same evidence pool scores differently once you account for what the model already has, so selection is task-aware, budget-aware and diversity-aware.
2. **Memory needs a cost.** A memory with no decay becomes noise; forgetting is a feature you have to design.
3. **An embedding is a convenience, not a requirement.** Having a cheap geometric path keeps recall honest when embeddings are cold, busy or absent.

## Stack

TypeScript / Node · SQLite · embeddings · Rust and Python subsystems · distributed workers · replay benchmarks

## Status

Active research system, running daily. Details of scoring, index layout, promotion thresholds and datasets are intentionally private.
