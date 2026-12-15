## Independent lab: learning on real edge hardware

I study learning and inference on BrainChip's AKD1500 and Apple's Neural Engine, alongside camera-based MechDog experiments. I publish what ran, which work happened on the host or chip, and where the evidence stops.

**[Lab notebook](https://midasmulli.github.io/lab-notebook/)** · **[X @NickLo641579](https://x.com/NickLo641579)**

### Latest from the notebook

<a href="https://midasmulli.github.io/lab-notebook/entries/2026-12-01-akd1500-mario-empty-memory-own-eyes/"><img src="https://midasmulli.github.io/lab-notebook/assets/2026-12-01-akd1500-mario-empty-memory-own-eyes/card.jpg" width="420" alt="A raw Mario screen beside the chip's 960-bit view of it"></a>

A raw Mario screen and the chip's own 960-bit view of it; the notebook entry has the full run and limits.

- **[One AKD1500 flew two drones and each learned its own hidden drift: drone A finished 69 of 96 passes with learning on, 32 without; drone B 65 and 30](https://midasmulli.github.io/lab-notebook/entries/2026-12-14-akd1500-two-drones-each-learn-their-own-drift/)** (2026-12-14): two simulated PX4 quadcopters flying toward each other in one hallway, each with its own hidden sideways drift; one chip holds the pilot and a learning memory per drone, and the chip's own rule builds each drone's correction in flight. Simulation, one kind of drift; the drones do not coordinate.
- **[The AKD1500 learned a hidden drift while it flew: 49 of 90 passes finished with learning on, 25 of 90 with it off](https://midasmulli.github.io/lab-notebook/entries/2026-12-11-akd1500-learns-a-hidden-drift-in-flight/)** (2026-12-11, film added 2026-12-13): a simulated PX4 quadcopter with a hidden sideways drift its pilot is never told about; one chip holds the pilot and a small learning memory, and the chip's own rule builds the correction in flight. Simulation, one kind of drift.
- **[One AKD1500 flew two drones in the same hallway at once: all 32,545 outputs exact, no dropped ticks, the chip busy about 4% of each tick](https://midasmulli.github.io/lab-notebook/entries/2026-12-11-akd1500-flies-two-drones-at-once/)** (2026-12-11): two simulated PX4 quadcopters flying toward each other, one chip deciding every in-course 15 Hz step for both over one connection; every output matched the software forward, both completed 6 of 20 fresh courses. The pilot was never trained with another drone around and they do not communicate; they dodge at the last moment without agreeing on a side. Simulated world, trained off the chip.
- **[An AKD1500 flew a 45-command hallway pilot in a simulated PX4 loop: all 13,928 outputs exact, 3 of 30 courses completed by a pilot quantised to 4 bits](https://midasmulli.github.io/lab-notebook/entries/2026-12-10-akd1500-flies-a-hallway-pilot/)** (2026-12-10): frames over a 1 GbE cable to a Jetson Orin Nano, the chip deciding every in-course 15 Hz step on 30 fresh hallway courses (takeoff and run-up by a fixed host controller); every output matched the software forward; 3 of 30 completed on the chip, 1 in software. Quantising this pilot cost a lot because it steers from its own previous command; the fix is in progress. Simulated world, trained off the chip.
- **[An AKD1500 kept a crosswind correction in its own learning memory while flying a simulated drone: 6 of 10 courses against 0 of 10 with the memory never written](https://midasmulli.github.io/lab-notebook/entries/2026-12-07-akd1500-keeps-a-crosswind-correction-in-its-memory/)** (2026-12-07): every step the chip ran the frozen pilot, then a small learning bank; the host picked which memory to switch, the chip's rule made each edit, and the correction that flew was read from the chip. 0.75 vs 0.09 of 100 courses in software; every output exact. Simulated world, frames rendered ahead and checked every step.
- **[An AKD1500 flew a simulated drone from a colour camera, with no depth input: 8 of the same 10 unseen courses, every chip output exact](https://midasmulli.github.io/lab-notebook/entries/2026-12-06-akd1500-flies-from-a-colour-camera/)** (2026-12-06): nine steering scores 15 times a second from two colour frames and the drone's own speed; depth was a training-only task. 5,037 of 5,037 outputs exact; 0.82 of 100 courses in software. Frames rendered ahead and position-checked every step; simulated world, trained off the chip.
- **[A 1.5 million neuron network on 31 of the AKD1500's 32 processing units read recorded brain signals, every output exact; the larger network did not detect seizures better than a small one](https://midasmulli.github.io/lab-notebook/entries/2026-12-05-akd1500-full-chip-eeg/)** (2026-12-05): 531 of 531 outputs exact, 89 ms a frame one at a time, 51.5 frames/s with frames queued; a Jetson CPU and GPU are faster; 63% of seizures caught across 19 unseen patients, about the same as a network 75 times smaller. Recorded EEG, not a medical device.
- **[An AKD1500 flew a simulated drone through 10 unseen cluttered courses in a closed loop: 8 flown end to end on the first version, 9 on the second, every chip output exact](https://midasmulli.github.io/lab-notebook/entries/2026-12-05-akd1500-flies-a-simulated-drone/)** (2026-12-05): nine steering scores 15 times a second from a small depth image; the camera feed, not the chip, was the fix that made flying possible. Simulated world and depth camera, trained off the chip, learning off.
- **[An AKD1500 classified every cell in two time-lapse dishes as the frames arrived, and the host kept a live notebook from its calls; the chip also scored every nucleus of a screening plate](https://midasmulli.github.io/lab-notebook/entries/2026-12-02-akd1500-watches-cells/)** (2026-12-02): every boxed cell classified as each frame arrived, the notebook on disk within about 20 ms of each window, a 4B LLM decoding on the same GPU at its usual rate, every chip output exact; all 19,224 nuclei of a held-out plate in 30 s. Recorded frames, expert-drawn boxes, one dish per condition.
- **[Concurrency: with a vision network on the AKD1500, a 4B LLM on the Jetson GPU lost about 0.3% decode speed; on the GPU, 6.7%](https://midasmulli.github.io/lab-notebook/entries/2026-12-01-akd1500-llm-concurrency/)** (2026-12-01): one run, three placements of the same vision network at 155 frames/s beside a decoding LLM; the chip's driver used 0.4 of one CPU core (a later driver change cut it to about 0.09). One board, one 4B model, recorded game frames.
- **[A vision network on the AKD1500 left a busy Jetson GPU job at full speed; the same network on the GPU cost it 13.8%](https://midasmulli.github.io/lab-notebook/entries/2026-12-01-akd1500-concurrency-gpu-stays-whole/)** (2026-12-01): same network at matched rates beside a GPU-bound job; on the chip the GPU job lost nothing and the chip held its timing. The cost moved to the CPU: 0.26 to 0.40 of one core, and a CPU job using all six cores lost 22 to 26%. Updated: a driver change cut the driver to about 0.09 of a core; the six-core job now typically loses 0 to 2%, with slow spells that also happen with the driver idle. Synthetic main jobs, one board.
- **[An AKD1500 saw raw Mario frames with its own vision layers and went from an empty memory to the flag by trial and error, live at 60 Hz](https://midasmulli.github.io/lab-notebook/entries/2026-12-01-akd1500-mario-empty-memory-own-eyes/)** (2026-12-01): flag on attempt 33 after 32 on-chip lessons; every score and memory change matched the forecast. Fixed host rule, pre-trained vision layers, one level.
- **[An AKD1500 learned Mario World 1-1 from its own deaths at 60 Hz, kept its original clear, and finished 3 of 4 unseen start delays](https://midasmulli.github.io/lab-notebook/entries/2026-11-30-akd1500-mario-learns-from-deaths/)** (2026-11-30): eight on-chip lessons; the 90 original screens stayed locked. Lessons chosen by a host-side search.

[All notebook entries](https://midasmulli.github.io/lab-notebook/), including the earlier Pong match, Mario World 1-1 clear, convolution parts, visual memory, label-free atlas and error-gated teaching entries.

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
