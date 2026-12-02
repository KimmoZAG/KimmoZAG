# Kimmo Zhang · 张睿诚

**LLM systems & data infrastructure**<br>
M.S. student in Computer Science at Huazhong University of Science and Technology.

[Portfolio](https://kimmozag.github.io/Intro4kimmo/) · [Publications](https://kimmozag.github.io/Intro4kimmo/#research) · [Contact](https://kimmozag.github.io/Intro4kimmo/#contact)

## Tencent internship · Data infrastructure

**May–Oct 2026.** Worked on data movement and cache optimization for compute workloads.

- Cut per-batch synchronization time by about 91% in a TB-scale workload.
- Estimated about 9% less duplicate traffic from a PB-scale cross-region transfer sample.
- Improved the cache hit rate by about 16% and end-to-end speed by about 12% with cache prewarming.

[View the internship](https://kimmozag.github.io/Intro4kimmo/#projects)

## Selected projects and research

**NeuroMem** · Streaming memory benchmark · ICML 2026, first author<br>
Built a benchmark that interleaves writes and retrievals to evaluate external LLM memory as new information arrives.<br>
[Paper](https://proceedings.mlr.press/v306/zhang26cw.html) · [Benchmark](https://github.com/RIDE-Lab/neuromem-bench)

**SAGE** · LLM workflow orchestration · ICML 2026, co-author<br>
Designed the DataStream API and helped build a shared service pool for reusable agent operators and workflows.<br>
[Paper](https://proceedings.mlr.press/v306/liu26co.html) · [Repository](https://github.com/RIDE-Lab/SAGE)

**vLLM-HUST** · LLM inference on Ascend<br>
Implemented KV cache-aware replica routing and utility-based KV cache eviction for preemption. With Llama-3.1-8B-Instruct and Poisson arrivals of ShareGPT requests, P95 time to first token fell from 6.77 s to 0.63 s versus the original vLLM scheduler.<br>
[Project](https://vllm-hust.sage.org.ai/) · [Repository](https://github.com/vLLM-HUST/vllm-hust)

**CANDOR-Bench** · Continuous approximate nearest-neighbor search · SIGMOD 2026, third author<br>
Contributed to a benchmark for vector search over evolving data streams.<br>
[Paper](https://doi.org/10.1145/3786630) · [Benchmark](https://github.com/CGCL-codes/CANDOR-Bench)
