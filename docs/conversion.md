# Conversion notes — 2026-12-27

1. Sakura IQ2_XS loaded in llama.cpp, but partial long prefill reached only ~333–340 t/s. Strata failed on a shared expert projection even with --native. Exact kernel limitation was not isolated.
2. Switch to Bartowski IQ2_XS. Split merged tensors with qwen4_split_gguf.py: 1,021 trunk tensors, 320 splits; MTP and per-layer token embedding excluded from trunk.
3. Match trunk ranks to a known-good Qwen4 reference by removing trailing singleton dimensions, preserving element counts, offsets, types, payload sizes and data start. Normalize the original GGUF ranks separately for PLE loading; retain per_layer_token_embd.weight.
4. iq_pack.py --compat-bf16: 901 indexed tensors, 253 native, 0.72 GiB arena, 381 conversions (140 exact, 241 rounded, reported max absolute error 0.0155), 0.64 GiB compatibility BF16. Expert and PLE table bytes unchanged according to packer output. Not lossless overall.
5. Use normalized original for --ple-gguf and trunk for --native and --native-dense-gguf. Reuse an existing compatible Qwen4 expert profile for verification; no resident-experts flag. Observed expert cache: 7,217 experts, 6.11 GiB. Profile provenance and redistribution rights remain unverified.
6. 130,027 prompt tokens accepted with 50,994 cached. No cold full-128K timing or retrieval accuracy claim. The 32K test contained unrelated magic-square reasoning; the longest English prompt received a semantically correct Chinese summary.
7. Harbor passed cancel-async-tasks and multi-source-data-merger; failed log-summary-date-ranges. Failure cause unknown. Total wall time 8m45s, no exceptions, 390,382 input, 349,998 cached and 6,600 output tokens. Qwen4 comparison is limited to one overlapping task; no superiority claim.

## Release gates
Capture upstream revisions, original SHA256 and profile provenance. Re-run conversion on a clean copy and compare tensor directories and payload hashes. Verify redistribution terms and notices before distributing weights or profiles.
