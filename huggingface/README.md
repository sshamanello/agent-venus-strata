---
license: apache-2.0
base_model: inclusionAI/Agent-Venus-35BA3B
tags:
- gguf
- strata
- quantized
- moe
- experimental
---
# Agent-Venus-35BA3B-IQ2_XS-Strata

Draft model card for an unofficial Strata conversion of [Bartowski IQ2_XS](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF). Intended for Strata 0.1.89, not a standalone llama.cpp model pack. Text-only serving was tested; multimodal and MTP operation were not verified.

Observed on CMP 90HX 10 GiB: configured context 131,072; 72–100 decode tokens/s in long-prompt smoke tests; 2/3 Harbor tasks passed with OpenCode 2.6.4. Long-context accuracy and cold full-context throughput remain unverified. Conversion includes rounded compatibility BF16 tensors.

Expected release contents: normalized original GGUF (required for PLE), split trunk GGUF, pack directory, checksums and reproduction instructions. A compatible expert profile is required; redistribution is pending review. Do not publish this draft as a downloadable model until artifacts, notices, provenance and clean reproduction are verified.
