# llm-inference-lab

LLM inference optimization — speculative decoding, model compression, efficiency tools

## Projects

| Project | Description |
|---------|-------------|
| [domain-split-calc](domain-split-calc/) | Training domain-specialized models requires choosing compute allocation between pretraining and continued pretraining... |
| [efficiency-guard](efficiency-guard/) | 23.5% of functionally correct LLM code translations have severe efficiency regressions that standard tests miss, but ... |
| [model-domain-splitter](model-domain-splitter/) | Continued pretraining on specialized domains wastes compute because there's no principled way to allocate budget betw... |
| [paste-speculative-tools](paste-speculative-tools/) | LLM agents waste 50%+ latency waiting for sequential tool execution when call patterns are predictable. |
| [reasoning-xray](reasoning-xray/) | Multi-pass LLM reasoning produces implicit control-flow patterns (pruning, lock-in, backtracking) that are invisible ... |
| [speculative-tool-exec](speculative-tool-exec/) | LLM agents waste latency waiting for sequential tool calls when many follow predictable patterns. |

## Stats

- **6 projects** merged into this monorepo
- Each project lives in its own subdirectory with full source code

## License

MIT
