## Independent lab: learning on real edge hardware

I study on-chip learning, closed-loop control and heterogeneous inference on BrainChip's AKD1500, Jetson Orin Nano and Apple's Neural Engine. I publish what ran, which work happened on the host or chip, and where the evidence stops.

**[Lab notebook](https://midasmulli.github.io/lab-notebook/)** · **[Atom feed](https://midasmulli.github.io/lab-notebook/feed.xml)** · **[X @NickLo641579](https://x.com/NickLo641579)**

### Latest from the notebook

<a href="https://midasmulli.github.io/lab-notebook/entries/2026-12-20-akd1500-flies-our-x500-through-my-home-with-the-nano-alongside/"><img src="https://midasmulli.github.io/lab-notebook/assets/2026-12-20-akd1500-flies-our-x500-through-my-home-with-the-nano-alongside/card.jpg" width="460" alt="An X500 drone flying through a photoreal render of a living room and kitchen, with blue camera-view lines and green downward sensor lines"></a>

The AKD1500 flew the pilot trained on a simulated X500 (its weight, size and handling, and the OAK-D Pro camera's field of view) through a photoreal simulation of a room in my home with GPS off, every one of 2,306 decisions equal to an exact software copy, while the Jetson Orin Nano's GPU described all 30 room photos and flagged the person on all 6 patrols she was there, with no false alarms in 24 views without her.

- **[The AKD1500 flies the pilot trained on a simulated X500 through a simulation of my home, with the Nano alongside (2026-12-20)](https://midasmulli.github.io/lab-notebook/entries/2026-12-20-akd1500-flies-our-x500-through-my-home-with-the-nano-alongside/):** ten patrols on optical flow, a downward range sensor, a barometer and motion sensors, 10 of 10 finished on the chip, 2,306 of 2,306 decisions exact, inside the loop's designed timing (transport median 0.42 ms, p99 1.02 ms), with the Nano's GPU checking every room beside it (person alerts 6 of 6, false alarms 0 of 24). Simulation; no depth-camera noise model yet.
- **[Meta Ray-Ban Display lab cockpit and measured capability map (2026-12-19)](https://midasmulli.github.io/lab-notebook/entries/2026-12-19-meta-ray-ban-display-lab-os-and-capability-map/):** live 4-host WebSocket telemetry, honest standby for the ordered X500 and simulated 3D view of the fitted DE25-Nano mesh, plus a public-safe breakdown of the `60 / 56 / 50 of 60` simulated patrol robustness line visible in the capture.
- **[DE25-Nano Agilex 5 host-free 8-core emergent plastic mesh (2026-12-19)](https://midasmulli.github.io/lab-notebook/entries/2026-12-19-de25-nano-emergent-8core-plastic-mesh-quartus-fit/):** real Quartus Prime Pro 26.1.0 Final fits on `A5EB013BB23BE4SCS` (233.64 MHz single-core, 147.23 MHz 8-core Avalon-MM, 21.9% ALMs, 16 of 358 M20K, 0 DSPs, 197 ns), 1,000 of 1,000 bit-exact RTL parity, 7.0x hidden-context and 63x continual-learning wins, and an honest linear FP64 RLS win on smooth PX4 kinematics. Board ordered, not yet on bench.
- **[Local-relaxation predictive coding vs Backprop + SIGReg (2026-12-19)](https://midasmulli.github.io/lab-notebook/entries/2026-12-19-local-relaxation-world-model-vs-sigreg/):** RTX 2080 Ti benchmark on noisy nonlinear dynamics: grounded PC avoids collapse without SIGReg (13.65 vs 10.58 effective rank; ungrounded PC collapses to 2.5% MPC) and 4 competing experts cut 4-room drift MSE by 20%, while 2-layer Backprop+SIGReg still wins rollout and MPC accuracy (0.0264 vs 0.1020; 87.5% vs 67.5%) and K=15 settling incurs a 19 to 27x GPU latency penalty.
- **[SkyWater SKY130 130 nm local plasticity core RTL-to-GDSII dry run (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-sky130-plastic-cell-rtl-to-gdsii/):** 4-slot self-gated associative plasticity cell compiled locally through LibreLane 3.0.17 (161 x 111.52 um tile, 767 logic cells, 54.1% stdcell core utilization, 150,755 flattened GDS polygons, 0 DRC, 0 LVS, 0 antenna, 1,027 of 1,027 bit-exact cycles). Dry run only, not submitted to a shuttle.
- **[What two months on a physical AKD1500 actually showed (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-akd1500-what-two-months-on-silicon-showed/):** cross-arc synthesis separating proven autonomous on-chip learning mechanisms, simulated closed-loop flight gains, documented misses, steady timing under GPU load, and where an idle Jetson CPU core still wins raw latency.
- **[Two room-specific learning memories in simulated house sentry flight (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-akd1500-two-room-memories-in-flight/):** one program held the sentry pilot and two isolated room memories (dining and living); across 20 simulated PX4 houses with room-dependent drift (physical chip in the loop, no real aircraft), patrol completion rose from 1 of 60 (0.017) to 17 of 60 (0.283) (paired +0.267, 11 better, 9 tied, 0 worse), with all 45,276 pilot outputs and 1,561 learning steps exact.
- **[X500 drone for the AKD1500, checked before the parts arrive (2026-12-18)](https://midasmulli.github.io/lab-notebook/entries/2026-12-18-x500-drone-for-the-akd1500-checked-before-the-parts-arrive/):** parts ordered for a real indoor drone; wiring, power, weight and balance checked against the makers' documents; nothing built or flown yet.
- **[Sentry patrol to Meta Ray-Ban Display glasses (2026-12-17)](https://midasmulli.github.io/lab-notebook/entries/2026-12-17-akd1500-flies-a-sentry-patrol-to-meta-glasses/):** the AKD1500 steered a simulated sentry drone along a route drawn from the floor plan alone: 59 of 60 patrols over four chip sessions, all 33,616 decisions equal to an exact software copy; with a woman in the living room on 6 of 10 patrols, the Nano's vision model raised an alert on all 6 and on none of the 44 views without her. Simulation, at a tenth of the simulator's standard sensor noise.

Browse **[all 35 notebook entries](https://midasmulli.github.io/lab-notebook/)**, or jump straight to an arc: **[Flight & PX4](https://midasmulli.github.io/lab-notebook/?arc=flight)** · **[Camera & vision](https://midasmulli.github.io/lab-notebook/?arc=camera)** · **[Concurrency & scale](https://midasmulli.github.io/lab-notebook/?arc=concurrency)** · **[On-chip learning](https://midasmulli.github.io/lab-notebook/?arc=learning)** · **[Custom silicon & FPGA](https://midasmulli.github.io/lab-notebook/?arc=silicon)** · **[Glasses](https://midasmulli.github.io/lab-notebook/?arc=glasses)** · **[Neural Engine](https://midasmulli.github.io/lab-notebook/?arc=ane)**.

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
