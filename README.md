# Forge Memory

**Can an agent recover a decision hours later, even when the user describes it in different words?**

I built Forge Memory to help an agent pick up unfinished work across conversations. The hard part is knowing which evidence still applies when a later correction changes an earlier decision.

## Finding the right file

I tested 25 queries over 5,092 files. I scored a hit when the expected file appeared in the first six results and tracked how often it ranked first.

| Method | First result | First six | Median latency |
| --- | ---: | ---: | ---: |
| Embeddings baseline | 21/25 | 22/25 | 24 ms |
| Forge Memory | 23/25 | 25/25 | 68 ms |

Forge found three more targets in the first six at a cost of 44 ms in median latency. The next question is whether those three extra hits change the agent’s answer enough to justify the wait.

This is a small benchmark on one corpus. A single query changes the reported rate by four percentage points. Finding the file is only one step toward completing the task.

## Recovering a decision

On a separate index of 496 items, median lookup time was about 0.06 ms and the 95th percentile was about 0.14 ms. The negative controls produced no false matches in this run. These numbers measure the lookup alone. They exclude model generation and end-to-end response time.

## Other measurements

- **Repeated searches.** Across ten runs with 12 workers, reusing prior work saved up to 79.5% of CPU time against the same search without reuse. This is the best observed reduction.
- **Snapshot compaction.** In an offload test, peak memory fell from 89 to 23 MiB and elapsed time fell from 1,152 to 376 ms.

## What I would test next

A user changes a requirement halfway through a long investigation. Can the agent recover the current instruction, cite the correction and decline to guess when the evidence is missing? I would score those outcomes separately from retrieval speed.

## Public evidence

The Forge implementation and evaluation corpus are private. This page reports aggregate results. A separate study, [Compaction Without Amnesia](https://github.com/bdrazn/nueralMEM), includes a public replay harness and measurements of evidence retention under different context budgets.

**Tools** · TypeScript, Node.js, Python, Rust, SQLite
