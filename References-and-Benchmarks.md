# References and Benchmarks

Zero-Mem memory graph benchmarks and the research publications and specifications that inspired `macher-agent`.

---

## Zero-Mem Benchmarks (100,000 tokens)

Memory recall beyond the model's `:context-window` snip boundary operates through `search_conversation_history` (and `search_parent_conversation_history` for subagents) as well as proactive `<historical_context>` injection; see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory#long-term-recall-macher-agent-zero-mem).

**Active engine & methodology:**
- **Fixed-Point PPR** (`macher-agent-zero-mem-pagerank-fixed-point`) is the engine shipped and used automatically whenever `macher-agent-zero-mem` is installed (using scaled integer arithmetic to roughly halve latency and Emacs GC overhead relative to a floating-point implementation).
- **Float PPR** is shown as a historical floating-point baseline explaining why Zero-Mem uses fixed-point arithmetic (not a separate runtime toggle).
- **Glob** (`macher-agent-search-glob`) is core `macher-agent`'s default regex/substring fallback backend when `macher-agent-zero-mem` is not installed.
- **Traces vs tokens**: Zero-Mem segments conversation history into chunked semantic/tool/reasoning **traces** (document nodes in the bipartite entity-trace graph — up to 12 lines per prompt/response chunk, or one node per tool/reasoning block). The tables below measure query latency and Emacs GC overhead across 1,000, 5,000, and 10,000 indexed traces drawn from a ~100,000-token corpus.

### 1,000 Traces

| Engine | Time | GC Cycles | GC Time |
| --- | --- | --- | --- |
| Float PPR | 0.050142 s | 2 | 0.034173 s |
| Fixed-Point PPR | 0.028505 s | 1 | 0.016375 s |
| Glob | 0.000026 s | 0 | 0 s |

### 5,000 Traces

| Engine | Time | GC Cycles | GC Time |
| --- | --- | --- | --- |
| Float PPR | 0.277900 s | 11 | 0.200374 s |
| Fixed-Point PPR | 0.142280 s | 5 | 0.092353 s |
| Glob | 0.000062 s | 0 | 0 s |

### 10,000 Traces

| Engine | Time | GC Cycles | GC Time |
| --- | --- | --- | --- |
| Float PPR | 0.589837 s | 20 | 0.429688 s |
| Fixed-Point PPR | 0.293908 s | 9 | 0.197646 s |
| Glob | 0.000115 s | 0 | 0 s |

---

## References and Inspiration

This project draws architectural patterns, memory management concepts, skill routing ideas, and evaluation methodologies from the following publications and specifications:

- **Ratchet (`zhang2026ratchet`)** — inspires the `@ratchet-router` / `@ratchet-synthesiser` skill discovery and evolution workflow ([Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools)) and LLM-as-a-judge evaluation patterns ([PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows#evaluations-llm-as-a-judge)).
- **Beyond a Million Tokens (`tavakoli2025beyondmilliontokens`)** — inspires `macher-agent-zero-mem` entity/trace graph recall beyond the active context window ([VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory#long-term-recall-macher-agent-zero-mem)).
- **Deep Understanding of AI Agents (`li2026aiagentbook`)** — informs programmatic tool calling, context management, and agent harness patterns.
- **Agent-to-Agent Protocol Specification (`google2025a2aspec`)** — informs the structured A2A payload lifecycle (`SEND_MESSAGE`, `TASK_DELEGATION`, `ARTIFACT_UPDATE`, task IDs, and peer coordination; see [Architecture and Extending](https://github.com/elij/macher-agent/wiki/Architecture-and-Extending#point-to-point-a2a-architecture)).

```bibtex
@misc{zhang2026ratchet,
      title={Ratchet: How Reliable Must an LLM Judge Be to Retire a Skill?}, 
      author={Xing Zhang and Yanwei Cui and Guanghui Wang and Ziyuan Li and Wei Qiu and Bing Zhu and Peiyang He},
      year={2026},
      eprint={2605.22148},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2605.22148}
}

@misc{tavakoli2025beyondmilliontokens,
      title={Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs}, 
      author={Mohammad Tavakoli and Alireza Salemi and Carrie Ye and Mohamed Abdalla and Hamed Zamani and J. Ross Mitchell},
      year={2025},
      eprint={2510.27246},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2510.27246}
}

@misc{li2026aiagentbook,
      title={Deep Understanding of AI Agents: Design Principles and Engineering Practice},
      author={Bojie Li},
      year={2026},
      howpublished={\url{https://github.com/bojieli/ai-agent-book}},
      url={https://github.com/bojieli/ai-agent-book}
}

@misc{google2025a2aspec,
      title={Agent-to-Agent (A2A) Protocol Specification},
      author={{Google LLC and Linux Foundation}},
      year={2025},
      howpublished={\url{https://github.com/google/a2a}},
      url={https://github.com/google/a2a}
}
```
