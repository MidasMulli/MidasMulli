## Independent lab: learning on real edge hardware

I study learning and inference on BrainChip's AKD1500 and Apple's Neural Engine, alongside camera-based MechDog experiments. I publish what ran, which work happened on the host or chip, and where the evidence stops.

**[Lab notebook](https://midasmulli.github.io/lab-notebook/)** · **[X @NickLo641579](https://x.com/NickLo641579)**

### Latest from the notebook

<a href="https://midasmulli.github.io/lab-notebook/entries/2026-11-29-akd1500-visual-memory-mug/"><img src="https://midasmulli.github.io/lab-notebook/assets/visual-memory/mug-crop.jpg" width="420" alt="The mug is misclassified, 25 stored connections are replaced, then another view is recognized"></a>

Two moments from the film; the notebook entry has the full panels and limits.

- **[Two AKD1500 cores played Pong at 60 Hz, then a paddle learned from its own misses](https://midasmulli.github.io/lab-notebook/entries/2026-11-30-akd1500-pong-match-and-live-learning/)** (2026-11-30): 188 of 188 paired decisions on time in a frozen match; live paddles returned 16 of 16 and 8 of 8 first serves versus 0 for learning-off shams. Designed cues, host-computed labels.
- **[An AKD1500 cleared Mario World 1-1 at 60 Hz with host-installed examples and no learning](https://midasmulli.github.io/lab-notebook/entries/2026-11-29-akd1500-mario-world-1-1-60hz/)** (2026-11-29): 90 of 90 decisions on time, flag on tick 1,078. One standard start.
- **[An AKD1500 learned two filter parts. Teaching their spatial relationship remains open](https://midasmulli.github.io/lab-notebook/entries/2026-11-29-akd1500-convolution-parts-relation-open/)** (2026-11-29): both parts learned; a host-installed filter scored 7 of 7 and 0 of 37; two attempts to teach the relation did not capture it.
- **[An AKD1500 replaced 25 connections to learn a mug it had misclassified](https://midasmulli.github.io/lab-notebook/entries/2026-11-29-akd1500-visual-memory-mug/)** (2026-11-29): 25 connections replaced after a host-supplied label; same-session recall 80 of 120, below its 70% bar.

[All notebook entries](https://midasmulli.github.io/lab-notebook/), including the earlier AKD1500 label-free atlas and error-gated teaching entries (2026-11-16).

The aim is useful capability with inspectable evidence: matched controls, stated conditions, preserved failures and a clear line between measurements and the next idea.

### Native learning and predictive memory

- [akd1500-lab](https://github.com/MidasMulli/akd1500-lab): native learning, connected memory and an interactive Network Explorer. Recent work connects AKD memory to a frozen world model on the Nano. Repeated-context corrections work; generalization and native memory allocation remain open. Recorded data, controls, videos and limits are indexed in the repo.

### Apple Neural Engine: internals and instruments

- [beefface](https://github.com/MidasMulli/beefface): compiled-container specification, hardware-checked binary patching and a deterministic lookup-table fingerprint.
- [ane-toolkit](https://github.com/MidasMulli/ane-toolkit): PWL activation-table tools and custom activation deployment.
- [ane-perf](https://github.com/MidasMulli/ane-perf): IOReport bandwidth measurement and SRAM/dispatch characterization. Conditions and shared prior art are stated in the repo.
- [ane-dispatch](https://github.com/MidasMulli/ane-dispatch) and [ane-compiler](https://github.com/MidasMulli/ane-compiler): private dispatch and MIL compilation tools. These use Apple's private/CoreML paths, not a CoreML bypass.
- [ane-mutable-adapters](https://github.com/MidasMulli/ane-mutable-adapters): mutable LoRA adapters over a frozen resident base.
- [kev-ane](https://github.com/MidasMulli/kev-ane): a small decision model on the ANE, with the gates used to verify it.

### Inference, memory and hardware behavior

- [ngram-engine](https://github.com/MidasMulli/ngram-engine): MLX speculative-decoding server with an N-gram drafter and prefix KV cache.
- [inference-across-metal](https://github.com/MidasMulli/inference-across-metal): model streaming and custom Metal kernels on a memory-limited Mac.
- [dual-path-inference](https://github.com/MidasMulli/dual-path-inference), [apple-slc-cache-hints](https://github.com/MidasMulli/apple-slc-cache-hints) and [gdn-coreml](https://github.com/MidasMulli/gdn-coreml): heterogeneous execution, cache hints and a converter with its negative measured result preserved.
- [subconscious](https://github.com/MidasMulli/subconscious), [cognitive-stack-ane (Orion)](https://github.com/MidasMulli/cognitive-stack-ane) and [phantom-memory](https://github.com/MidasMulli/phantom-memory): local-agent memory systems and experiments.
- [drift-probe-cpu](https://github.com/MidasMulli/drift-probe-cpu): induced/out-of-distribution hidden-state drift detection, not a claim to detect organic hallucinations.
- [tcprobe](https://github.com/MidasMulli/tcprobe): NVIDIA GB10 tensor-core instruction probes. Read its corrections before interpreting historical rates.

### Weight-space research and historical work

- [gradient-bridges](https://github.com/MidasMulli/gradient-bridges): candidate LoRA construction from other task adapters plus one gradient. One lab; external replication remains open.
- [four-path-mlx](https://github.com/MidasMulli/four-path-mlx): archived heterogeneous speculative-decoding experiments. Historical measurements remain available.

Start with the pinned projects or browse the full repository list. Corrections and independent replications are welcome.
