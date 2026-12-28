---
name: templar-research
description: Find Templar papers and experiment reports on distributed AI training, verify a result against its primary source, and explain the measurement, baseline and limits. Use for research questions about PULSE, SparseLoCo, Covenant-72B or Crucible.
---

# Trace a Templar research result

Start from the claim the user wants to check. Look for the experiment that
measured it in [Templar publications](https://www.tplr.ai/publications).

If a connected Templar client lists the public `find_research` tool, call it
with `{}` to browse or a single topic such as `{"topic":"distributed_rl"}`.
The collection is selective. Check the publications page for work outside it.
No account access is needed.

| Question | Topic | Where to look first |
| --- | --- | --- |
| How much data moved when workers synchronized model weights? | `distributed_rl` | [PULSE paper](https://arxiv.org/abs/2602.03839) |
| What did sparse updates do to model loss? | `low_bandwidth_training` | [SparseLoCo paper](https://arxiv.org/abs/2508.15706) |
| What was trained over the internet, and at what scale? | `decentralized_pretraining` | [Covenant-72B technical report](https://arxiv.org/abs/2603.08163) |
| How did the team estimate GPU rental costs? | `training_economics` | [Crucible experiment report](https://www.tplr.ai/publications/blog/introducing-crucible) |

## Check the evidence

1. Open `sourceUrl` for the reported finding and `paperUrl` for the method,
   or follow the source links above. Cite the document that contains the
   measurement. When available, include the section, table or figure.
2. Report the metric with units, workload, baseline and experimental conditions.
   Distinguish measurements from modeled comparisons. If only an abstract or
   summary is accessible, say which details you could verify.
3. Explain the limit that matters for the user's question. For PULSE,
   a reduction in bytes transferred during weight synchronization alone
   cannot establish an end-to-end training speedup. For Crucible, cite the
   run and assumptions behind the historical cost estimate. A current rental
   estimate needs a fresh quote.
