# Agent-Venus-Strata

Experimental, unofficial conversion recipe for running Agent-Venus-35BA3B IQ2_XS on Strata with a single NVIDIA CMP 90HX (10 GiB VRAM).

| Metric | Observed |
|---|---:|
| Configured context | 131,072 tokens |
| Peak fresh prefill (prefix-cached request) | 1,194 tokens/s |
| Long-prompt decode | 72–100 tokens/s |
| Harbor core pilot | 2/3 passed |

## Environment
Strata 0.1.89, SM86, Linux VM with 15 GiB RAM, 8 GiB swap, 12 vCPUs on Xeon E5-2640 v4, NVMe storage. Bartowski IQ2_XS, Q4_0 KV, one request slot, no active MTP drafting. Harbor 0.31.0 and OpenCode 2.6.4.

## Status
The manual conversion and serving experiment succeeded. Reconstructed automation requires clean end-to-end validation. Long-context retrieval quality and cold full-context throughput are not established. No model weights or engine binaries are distributed here.

## Upstream
- [Original Agent-Venus](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B)
- [Bartowski GGUF](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF)

Not affiliated with upstream developers. Redistribution terms and expert-profile provenance must be checked before publishing converted weights.
