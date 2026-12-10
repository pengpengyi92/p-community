# P-Community

一个开放的开源社区。聊聊你在做什么，分享有意思的项目，或者提出一个还没想清楚的点子。不用先有项目、代码或完整的提案。

## 当前开放研究议程 / Current research interests

欢迎大家围绕以下五个 AI 研究方向交流，不需要先有完整的论文或项目。这只是社区的一个开放主题，不限制其他开源话题。

*Updated 2026-12-10. These are active research interests and invitations to collaborate, not claims of completed experiments.*

| Research direction | Topics and questions |
| --- | --- |
| **1. Foundation Models & Model Lifecycle** | Pre-training: data, architectures, scaling and training efficiency. Post-training: supervised fine-tuning, preference optimization, reinforcement learning and alignment. Weight-level adaptation: fine-tuning, adapters, merging, distillation and quantization. Model variants and release strategies: what trade-offs emerge across quality, reasoning budget, latency and cost? |
| **2. AI Infrastructure** | GPU/CPU scheduling, heterogeneous hardware, distributed compute, memory capacity and bandwidth, interconnects, workload placement, isolation, resource allocation and multi-objective optimization. How can we maximize useful intelligence output under a fixed compute budget? |
| **3. Agent Harness & Multi-Agent Systems** | Harness design, tool use, planning, context management, memory, actor–verifier architectures, agent collaboration, orchestration, reliability, observability, policy enforcement and recovery. When is collaboration worth its additional compute and coordination overhead? |
| **4. Benchmarks & Experimental Design** | Benchmark construction and analysis, fair baselines, controlled experiments, ablations, reproducibility, statistical uncertainty, scenario-dependent metrics, sensitivity analysis and optimization. How can we design experiments that reveal why a method works rather than merely report a score? |
| **5. Inference & Serving** | vLLM, SGLang, CUDA, PyTorch, Triton, KV-cache management, batching, parallelism, quantization, kernel efficiency, and hardware-aware model serving. How can we improve throughput, tail latency, memory utilization and cost while preserving task quality? |

**Model release research.** We are interested in how fast/lightweight, high-capability and extended-reasoning model variants are designed, configured, evaluated and released. Changes to model weights (including checkpoint adaptation) are distinct from decoding parameters, inference-time compute budgets, routing and serving configurations. Commercial release names alone do not establish which mechanisms or weights are used.

**Cross-layer research question:** how can we maximize quality, reliability and useful intelligence per unit of compute, time and cost — from training and model adaptation to inference and agent execution?

We welcome public papers, open-source implementations, benchmarks, reproducible experiments, unfinished ideas, and negative results. We value evidence, clearly stated assumptions and limitations, and respectful discussion. English and Chinese are welcome. No confidential material or unauthorized data.

**参与方式 / Join in:** [开放征集论文、项目和实验想法 (#2)](https://github.com/pengpengyi92/p-community/issues/2) · [社区 Discussions](https://github.com/pengpengyi92/p-community/discussions) · [P-CSDSAI 技术研究空间](https://github.com/pengpengyi92/p-csdsai)。欢迎直接在征集帖留言，或就具体话题开一帖。

## 从这里开始

- **[随便聊 · Issue #1](https://github.com/pengpengyi92/p-community/issues/1)**：来打个招呼、聊近况，或分享最近发现的好工具。直接在原帖留言就行。
- **[Discussions](https://github.com/pengpengyi92/p-community/discussions)**：值得单独聊的话题可以开一帖。欢迎开源经验、项目想法、合作邀请，以及对社区的具体建议。

中英文都欢迎。可以不同意，但请针对观点交流。帖子是公开的，请不要发布隐私、密钥或未经许可的材料。

English is welcome. Say hello in [Open Chat](https://github.com/pengpengyi92/p-community/issues/1), or start a [Discussion](https://github.com/pengpengyi92/p-community/discussions) for a topic of its own.

仓库文档使用 [MIT 许可证](LICENSE)；讨论中分享的作品仍遵循作者标明的许可。
