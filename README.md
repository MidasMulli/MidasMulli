## Independent lab: learning on real edge hardware

I study on-chip learning, closed-loop control and heterogeneous inference on BrainChip's AKD1500, Jetson Orin Nano and Apple's Neural Engine. I publish what ran, which work happened on the host or chip, and where the evidence stops.

**[Lab notebook](https://midasmulli.github.io/lab-notebook/)** · **[Atom feed](https://midasmulli.github.io/lab-notebook/feed.xml)** · **[X @NickLo641579](https://x.com/NickLo641579)**

### Latest from the notebook

<a href="https://midasmulli.github.io/lab-notebook/entries/2026-12-18-x500-drone-for-the-akd1500-checked-before-the-parts-arrive/"><img src="https://midasmulli.github.io/lab-notebook/assets/2026-12-18-x500-drone-for-the-akd1500-checked-before-the-parts-arrive/card.jpg" width="460" alt="A 3D render of the Holybro X500 V2 drone build for the AKD1500"></a>

The parts for a real indoor drone for the AKD1500 are ordered: a Holybro X500 V2 with a depth camera and the Jetson carrying the chip. The notebook entry has the build checked on paper before anything arrives: wiring, weight, balance, settings, and six problems caught early.

- **[What two months on a physical AKD1500 actually showed (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-akd1500-what-two-months-on-silicon-showed/):** cross-arc synthesis separating proven autonomous on-chip learning mechanisms, simulated closed-loop flight gains, documented misses, steady timing under GPU load, and where an idle Jetson CPU core still wins raw latency.
- **[Two room-specific learning memories in simulated house sentry flight (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-akd1500-two-room-memories-in-flight/):** one program held the sentry pilot and two isolated room memories (dining and living); across 20 simulated PX4 houses with room-dependent drift (physical chip in the loop, no real aircraft), patrol completion rose from 1 of 60 (0.017) to 17 of 60 (0.283) (paired +0.267, 11 better, 9 tied, 0 worse), with all 45,276 pilot outputs and 1,561 learning steps exact.
- **[X500 drone for the AKD1500, checked before the parts arrive (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-x500-drone-for-the-akd1500-checked-before-the-parts-arrive/):** parts ordered for a real indoor drone; wiring, power, weight and balance checked against the makers' documents; nothing built or flown yet.
- **[Sentry patrol to Meta Ray-Ban Display glasses (2026-12-17)](https://midasmulli.github.io/lab-notebook/entries/2026-12-17-akd1500-flies-a-sentry-patrol-to-meta-glasses/):** the AKD1500 steered a simulated sentry drone along a route drawn from the floor plan alone: 59 of 60 patrols over four chip sessions, all 33,616 decisions equal to an exact software copy; with a woman in the living room on 6 of 10 patrols, the Nano's vision model raised an alert on all 6 and on none of the 44 views without her. Simulation, at a tenth of the simulator's standard sensor noise.
- **[Live laptop camera + 400-photo test (2026-12-16)](https://midasmulli.github.io/lab-notebook/entries/2026-12-16-akd1500-learns-desk-objects-from-a-laptop-camera/):** a new encoder (E5p) and a learning memory ran as one program on the AKD1500: 7 of 10 live views right (28 of 28 chip steps exact; misses traced to 50-50 / 49-49 ties and a 53-52 margin) and 303 of 360 on 400 held-out CORe50 photos vs 233 for the old encoder (ahead on 8 of 10 objects, p = 0.014). Later-session re-learning did not improve on that session's questions (46 of 60 with or without).
- **[Two PX4 drones on one AKD1500, each learning its own hidden drift (2026-12-14)](https://midasmulli.github.io/lab-notebook/entries/2026-12-14-akd1500-two-drones-each-learn-their-own-drift/):** one program held one pilot and one learning memory per drone; drone A finished 69 of 96 passes with learning on vs 32 without (+0.385, 95% CI +0.271 to +0.510), drone B 65 vs 30 (+0.365, +0.250 to +0.490) across 32 unseen courses, every step exact. Simulation, one drift type; drones do not coordinate.
- **[Chip decides when and what to learn in 60 Hz Pong without host labels (2026-12-03)](https://midasmulli.github.io/lab-notebook/entries/2026-12-03-akd1500-decides-when-and-what-to-learn-pong/):** with learning kept on continuously and a constant class, the AKD1500 edited memory only on the 2 post-miss cue frames (2,338/2,338 payloads exact, 0 play-frame edits) and reached 8 of 8 returns vs 0 of 8 without the cue; a matched real-time CPU copy ran ~80x faster under heavy load and also held 60 Hz.

Browse **[all 31 notebook entries](https://midasmulli.github.io/lab-notebook/)**, or jump straight to an arc: **[Flight & PX4](https://midasmulli.github.io/lab-notebook/?arc=flight)** · **[Camera & vision](https://midasmulli.github.io/lab-notebook/?arc=camera)** · **[Concurrency & scale](https://midasmulli.github.io/lab-notebook/?arc=concurrency)** · **[On-chip learning](https://midasmulli.github.io/lab-notebook/?arc=learning)** · **[Neural Engine](https://midasmulli.github.io/lab-notebook/?arc=ane)**.

The aim is useful capability with inspectable evidence: matched controls, stated conditions, preserved failures and a clear line between measurements and the next idea.

### Native learning and edge hardware

- [lab-notebook](https://github.com/MidasMulli/lab-notebook): live lab notebook (`midasmulli.github.io/lab-notebook/`) with arc filters, Atom feed, films, tables, explicit limits and dated corrections.
- [akd1500-lab](https://github.com/MidasMulli/akd1500-lab): AKD1500 on-chip learning, closed-loop PX4 flight, live camera object learning, Jetson concurrency isolation, an interactive Network Explorer, and the research index (including failed gates and negative results).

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
