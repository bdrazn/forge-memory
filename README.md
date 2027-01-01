# Forge Memory

**The target file appeared in all 25 searches. An agent that opened only the first result would still have missed it twice.**

I built Forge Memory for agents that return to a project after the conversation has moved on. An agent might find the original release plan in seconds and still ship the wrong build if it misses a later correction.

[Inspect the retrieval benchmark](https://jimpopoola-website.vercel.app/lab/retrieval) · [Explore the replay data](https://jimpopoola-website.vercel.app/lab/compaction) · [Read the systems preprint](https://github.com/bdrazn/nueralMEM)

## Would you wait another 44 milliseconds?

I ran the same 25 queries against 5,092 files split into 5,146 chunks. For each query, I checked the rank of the expected file and recorded search latency.

| Method | Target ranked first | Target in first six | Median latency |
| --- | ---: | ---: | ---: |
| Embeddings baseline | 21/25 | 22/25 | 24 ms |
| Forge Memory | **23/25** | **25/25** | 68 ms |

If the agent opens one result, Forge gains two hits. If it inspects six, it gains three. In both cases the difference in median search time is 44 ms. Whether that trade saves time depends on what the agent does after a miss.

Each query moves the hit rate by four percentage points. To decide which search to use on a new repository, I’d also measure extra file reads, elapsed time and completed fixes.

## A test case for the next evaluation

Consider this **illustrative** project history.

| Record | What the agent knows |
| --- | --- |
| Monday | Release build 41 once its tests pass. |
| Tuesday | Build 41 passed, but a regression made build 42 the new candidate. |
| Wednesday | Someone asks, “Can we ship the current candidate?” |

A useful answer identifies **build 42**, cites Tuesday’s change and asks for its test results. The passing result belongs to build 41. An answer that combines the right build number with the wrong test result would sound convincing.

I’d score three things independently. Did search find the correction? Did the correction survive when the context was shortened? Did the agent use the right evidence when it answered?

## What the other timings measure

| Workload | Result | How to read it |
| --- | --- | --- |
| Decision lookup in a 496-item index | About 0.06 ms median and 0.14 ms at the 95th percentile | A single lookup. The file search above does more work. The negative controls produced no false matches in this run. |
| Repeated searches with 12 workers | Up to 79.5% less CPU time across ten runs | Best observed saving from reusing prior work. |
| Snapshot compaction | 1,152 to 376 ms and 89 to 23 MiB peak memory | One local versus worker comparison. [See what was timed](https://jimpopoola-website.vercel.app/lab/offload). |

The implementation and retrieval corpus are private. The separate [nueralMEM study](https://github.com/bdrazn/nueralMEM) publishes replay code and results for the second question, how much evidence reaches the model.

**Tools** · TypeScript, Node.js, Python, Rust and SQLite

[Read the memory evaluation plan](https://jimpopoola-website.vercel.app/memory) · [Explore the learning experiments](https://github.com/bdrazn/forge-experiments) · [Jimmy Popoola](https://github.com/bdrazn/bdrazn)
