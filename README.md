# Repetition-Delay Spectator Relaxometry for Instant Go/No-Go Checks on Cloud Quantum Jobs

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Quantum Computing](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=quantum-computing)

---

### Why We Invented This Technology
Students, researchers and developers who run circuits on cloud quantum computers (several hundred thousand registered users worldwide, perhaps tens of thousands active in a given week; these are estimates, not checked figures) submit a job, wait minutes to hours in a shared queue, and only then find the result is noise. Typical causes are a circuit too deep for that day's calibration, the wrong qubits chosen, or drift since submission. No plain 'will this run return signal or noise on this device right now?' check exists before the queue slot and per-shot fee are spent. This is not a billion-person problem, but each failure costs hours rather than seconds, wastes scarce public and university hardware time, and falls hardest on learners and low-budget labs who cannot afford paid priority access. If nothing changes, a meaningful share of the world's limited quantum machine time keeps being spent producing junk, and newcomers keep giving up.

### The Innovation
## Abstract
Cloud quantum users cannot tell before queueing whether a circuit will return only noise. This concept uses the idle qubits of every tenant job as "pyranometers". An X pulse placed in the inter-shot repetition delay turns that dead interval into a relaxation measurement, giving minutes-fresh T1 across the unused chip at zero added machine time. A client-side ledger converts the compiled circuit into an additive optical depth in nepers and compares it with the budget implied by the job's own shot count. The result is an instant three-colour verdict whose red tier needs only live T1 and the bound T2 ≤ 2T1. Doomed jobs are stopped before submission or parked unbilled at dequeue.

## Background & Prior Work
Estimated Success Probability (ESP; Nishio et al. 2020) multiplies calibrated gate and readout fidelities, and noise-adaptive compilers (Murali et al. 2019) use the same data. Search found that ESP-threshold screening is already published in a multi-vendor scheduler (arXiv 2611.27927). Qonductor re-estimates fidelity and defers or reassigns jobs at calibration boundaries (arXiv 2408.04312). Ravi et al. report that roughly one job in five runs under a newer calibration than it was compiled against (arXiv 2203.13121). Spectator qubits have been proposed for real-time correction of coherent errors (Majumder et al., arXiv 1907.03864).

These approaches rely on calibration snapshots, while T1 fluctuates between snapshots (Klimov et al. 2018). They also give point estimates, not one-sided doom criteria. The present concept differs in its data source (relaxometry harvested from idle qubits during tenant jobs) and in its criterion (a T1-only dissipation floor). ESP thresholding itself is not claimed.

## Competitive Landscape & Strategic Edge
IBM, AWS Braket, Azure Quantum, IonQ, Quantinuum and Rigetti publish calibration tables, and tools such as mapomatic and Q-CTRL Fire Opal rank layouts or suppress errors. To my knowledge none issues a verdict tied to the user's shot count. The blind spot is that calibration is treated as a scheduled, exclusive activity. Meanwhile typical cloud circuits occupy only a few tens of qubits and leave much of the chip unused (Tan et al. 2025). That idle qubit-time is unharvested insolation. A provider adopting this scheme gains continuous coherence telemetry without giving up any queue time, and users gain a verdict that reflects the device's state now, not at the last calibration.

## Core Concept
The system has three layers, each passive in the control-theoretic sense: it observes or withholds, and never injects control into a tenant's circuit. Layer 1 (provider) measures dissipation on idle qubits. Layer 2 (client) is a dissipation ledger. Signal contrast is treated as a storage function that unitaries conserve, noise only drains and only state preparation supplies, so cascaded elements add in nepers and one linear pass suffices. Layer 3 (scheduler) is a bypass that can skip a job but never alter it.

**Layer 1, spectator relaxometry.** For a job with active qubit set A, the spectators S are all qubits at coupling-graph distance ≥ 2 from A.
- Spectators are excluded from reset.
- After the readout of shot k, each spectator receives one X pulse (20–60 ns) inside the repetition delay.
- On even shots the pulse is early, just after resonator ring-down, giving free evolution t_L ≈ rep_delay + t_circ.
- On odd shots the pulse is late, giving t_S ≈ t_L − 150 µs.
- With repetition delays of order 100–500 µs (estimate), both intervals are comparable to T1.
- No spectator pulse falls in the tenant's gate window.
- Spectators are read out with the tenant's final multiplexed measurement, so each shot yields one bit s_k per spectator at zero added time.

**Estimator.** Conditioning on s_k = 0 (X prepares |1⟩) gives survival frequencies a_L and a_S. Conditioning on s_k = 1 at the early offset (X prepares |0⟩) gives the false-one baseline b. Then

T1 = (t_L − t_S) / ln[(a_S − b)/(a_L − b)].

Readout visibility cancels in the ratio, just as the instrument constant cancels in a solar Langley plot taken at two air masses. For a 4,000-shot job with t_L ≈ T1, the binomial error is about 8% per qubit (estimate, assuming ~1,000 samples per arm). An exponentially weighted average across jobs tightens it. The provider publishes a signed feed {qubit, T1_live, σ, timestamp}. Entries older than 30 minutes revert to scheduled calibration values.

**Layer 2, the nepers ledger.** After transpilation and scheduling, the client makes one reverse sweep to find the backward light cone of the measured qubits. It prunes idle time before each qubit's first non-virtual gate, because |0⟩ does not relax. The circuit is then stored as a sparse admittance vector a with three kinds of entry:
- n_g, the count of each native gate instance in the cone;
- t_q, the total in-cone time of qubit q, with idle part t_q^idle;
- m_q, a flag for each measured qubit.

The device is stored as an optical-depth vector:
- τ_g = −ln(1 − ((d+1)/d)·ε_g), converting average gate infidelity ε_g to process infidelity (d = 2 or 4);
- idle rate γ_q = 1/(4T1) + 1/(2T2), the first-order Pauli-twirled error rate;
- readout depth τ_ro,q = −ln(1 − ε_ro,q) for bitstring tasks, or −ln(1 − 2ε_ro,q) for parity observables.

Live T1 updates each gate entry by t_g·Σ_q[1/(2T1_live) − 1/(2T1_cal)]. Two dot products follow:

τ_est = Σ n_g τ_g + Σ t_q^idle γ_q + Σ m_q τ_ro,q
τ_floor = Σ_q t_q / (2·T1_live,q)

Because T2 ≤ 2T1, γ_q ≥ 1/(2T1). So τ_floor is the smallest dissipation the schedule can incur, whatever the gate calibration or dynamical decoupling.

**Verdict.** A job with N shots resolves a contrast C at z standard errors only if C·Δ ≥ z/√N, where Δ ≤ 1 is the ideal signal magnitude (default 1, the most generous). Its budget is therefore B = ½ ln N − ln z + ln Δ nepers.
- RED: τ_floor > B. The job is doomed even at the T1 limit.
- AMBER: τ_est > B ≥ τ_floor. The job is doomed at current measured errors.
- GREEN: τ_est ≤ B − h, with hysteresis h = 0.2.
- MARGINAL: anything in between, flagged with the margin B − τ_est.

The client also reports N_req = z²·e^{2τ_est}/Δ² and the "knee" layer where cumulative depth crosses B.

Worked example, with N = 4,096 and z = 3, so B = 3.06. Take ten qubits, 3,000 CZ gates at an assumed ε = 2.5×10⁻³ and T1 = 250 µs.
- Run as 600 parallel 70 ns layers (42 µs): τ_est ≈ 9.4, AMBER, N_req ≈ 1.3×10⁹; τ_floor = 0.84.
- Run serially (210 µs): τ_floor = 4.2, RED from T1 alone.

**Layer 3, armed bypass.** The job envelope carries a and B. At the head of the queue the scheduler recomputes B − a·τ(t) from the current feed, a sparse dot product taking microseconds. A RED job is parked unbilled with its priority retained, like a bypass diode shunting a shaded cell. It is released when the margin exceeds h, or rerouted or cancelled according to user policy.

## Physics & Logical Feasibility
The ledger rests on four facts.
- T2 ≤ 2T1 holds for any qubit.
- Twirled amplitude and phase damping over time t has total Pauli error probability (1 − e^{−t/T1})/4 + (1 − e^{−t/T2})/2.
- Independent stochastic faults give zero-fault probability e^{−τ}, with τ additive.
- An N-shot estimate of a ±1 observable has standard error ≤ 1/√N.

Relaxometry adds no wall-clock time, because spectator pulses sit in the existing repetition delay and readout is already multiplexed.

Critical assumptions:
- Readout is approximately QND, so that s_k is the post-measurement state.
- Spectator T1 is Markovian over one shot period.
- Any fault inside the light cone destroys the signal ("full-support" model).

The last is an assumption, not a theorem. Circuits whose back-propagated observable stays narrow can beat e^{−τ}. Exact Pauli tracking for Clifford circuits is an optional refinement. RED is therefore "certain under the stated model", not unconditionally proven.

## Implementation Readiness & Key Constraints
Months 0–3: an open-source client that computes a, B and the verdict from today's published calibration. Layers 2–3 work immediately, with stale T1.

Months 3–9: demonstrate Layer 1 on a research device. A circuit-level emulation appears possible where a platform exposes no-reset and repetition-delay options. To my recollection IBM's runtime has offered init_qubits and rep_delay settings, but this needs verification. The emulation would use a mid-circuit measurement followed by X for the early offset, and X at circuit start for the late offset.

Months 9–24: provider integration, covering spectator selection, the signed feed and the scheduler hook.

Constraints:
- Provider cooperation is required for Layer 1.
- Readout-crosstalk limits cap the number of spectators per feedline.
- Spectators must be reset at job boundaries.
- Heavily used qubits are rarely idle, so their telemetry falls back to calibration.

Estimated cost is low single-digit millions of dollars (an estimate), far below the ceiling.

## Utility & Purpose
The check replaces "queue, pay, discover noise" with a sub-second verdict in the notebook before submission. It states how many shots would be needed, where in the circuit the signal dies, and whether a different layout or device clears the budget. Students get a physical explanation, a neper budget, in place of a silent failure. Providers recover machine time now spent on jobs that cannot succeed, and gain continuous T1 surveillance that flags degraded qubits between calibrations. Immediate users are university courses, hackathons and research groups working under metered access.

## Potential Applications & Impact
The live T1 feed has uses beyond the verdict.
- Transpilers can avoid qubits degraded since the last calibration.
- Error-mitigation services can size sampling overhead from current dissipation.
- Schedulers can route by margin across devices.
- Hardware teams obtain long, dense T1 time series for studying relaxation fluctuations at no machine-time cost.

The admittance-vector format makes any circuit comparable against any device or calibration epoch with one dot product. This could serve as a neutral interchange record for cross-vendor brokers.

In the longer term, treating idle qubit-time as a measurement resource generalises. Echo or Ramsey spectators could extend the feed to dephasing. This is an optional embodiment with a real risk: its final pulse lands near the tenant's gate window and may introduce drive crosstalk. The same ledger also extends to trapped-ion and neutral-atom platforms using their dominant dissipation channels.

## Market/Adoption Feasibility (If Applicable)
Adoption is staged. The client library needs no permission and works with existing calibration APIs. The provider layer is a control-software change using existing pulses, readout and reset controls, with no new hardware. Providers have an incentive because parked and withdrawn jobs free capacity and reduce support load. The main barriers are validating that spectators do not perturb tenant results and the conservatism of billing systems. Publishing the feed as a signed, versioned record lets third-party SDKs and brokers adopt the verdict without vendor lock-in.

## Risk & Counterarguments
- **Limited reach of RED.** For short, parallel circuits the T1 floor is loose, as the worked example shows. Most rejections will be AMBER, which rests on ESP-style estimates with known blind spots such as crosstalk (arXiv 2609.09980).
- **False RED.** The full-support assumption can wrongly condemn structured circuits.
- **Tenant disturbance.** Extra readout tones may add crosstalk to tenant measurements.
- **Side channel.** Spectator signals can reveal activity elsewhere on a chip (arXiv 2605.14325). Only fused, delayed T1 values should be published.
- **Estimator bias.** Non-QND readout or leakage biases the T1 estimate.
- **Paternalism.** Parking jobs could seem heavy-handed, so users must be able to override it.

## Open Questions & Future Research Directions
- How well does spectator T1 at distance ≥ 2 predict the dissipation active qubits will see minutes later?
- What spectator density per feedline keeps tenant readout fidelity unchanged?
- Can a rigorous one-sided bound replace the full-support model, for example through operator-support tracking or entropy-contraction arguments?
- How should feed entries be age-weighted, given measured T1 fluctuation statistics?
- Can two-qubit dissipation be sensed passively, for instance with spectator pairs running echoed entangling gates far from tenants?
- How should error mitigation's exponential sampling overhead enter the budget?
- Should billing follow delivered margin instead of shots?

## Novelty Threshold Justification
**Medium Novelty.** Search showed that calibration-based ESP threshold screening (arXiv 2611.27927) and re-estimation with deferral at calibration boundaries (arXiv 2408.04312) are published, so the claim was narrowed away from them. What appears new:
1. Using the repetition delay of tenant jobs as the free-evolution interval for two-offset, SPAM-cancelling T1 measurement on idle qubits. The closest spectator work targets coherent errors for feedback (arXiv 1907.03864), and a returned real-time T1-tracking paper (arXiv 2506.09576) could not be confirmed to use idle qubits.
2. A one-sided verdict that needs only live T1 through T2 ≤ 2T1.
3. A portable admittance vector evaluated against a live feed.

Three searches cannot establish absence of prior art.

## References & Prior Art Checks
From recall:
- Nishio et al., "Extracting success from IBM's 20-qubit machines using error-aware compilation" (2020).
- Murali et al., "Noise-adaptive compiler mappings" (ASPLOS 2019).
- Klimov et al., "Fluctuations of energy-relaxation times in superconducting qubits" (PRL 2018).

Found by search:
- [Majumder et al., spectator qubits](https://arxiv.org/abs/1907.03864)
- [Real-time adaptive T1 tracking](https://arxiv.org/pdf/2506.09576)
- [Tan et al., readout crosstalk](http://caslab.io/publications/tan2025know.pdf)
- [Toward Covert Quantum Computing](https://arxiv.org/html/2605.14325)
- [Transpilation-aware multi-vendor scheduling](https://arxiv.org/pdf/2611.27927v1)
- [Fidelity-aware multi-QPU scheduling](https://arxiv.org/pdf/2609.09980)
- [Ravi et al., job and machine characteristics](https://arxiv.org/pdf/2203.13121)
- [Qonductor](https://arxiv.org/pdf/2408.04312)

**Prior art searched:**
1. `idle "spectator qubits" concurrent T1 relaxation monitoring during user jobs cloud quantum processor real-time drift tracking unused qubits`. Used: arXiv 1907.03864, arXiv 2506.09576, Tan et al. 2025, arXiv 2605.14325. No result described concurrent idle-qubit T1 measurement during user jobs.
2. `pre-execution quantum circuit fidelity prediction from calibration data "estimated success probability" threshold reject job before submission queue`. Used: arXiv 2611.27927, arXiv 2609.09980.
3. `quantum cloud job scheduling calibration drift fidelity threshold defer or skip job at execution time stale calibration "calibration crossover"`. Used: arXiv 2203.13121, arXiv 2408.04312.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/repetition-delay-spectator-relaxometry-for-instant-go-no-go-checks-on-cloud-quantum-jobs)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-repetition-delay-spectator-relaxometry-for-instant-go-no-go-checks-on-cloud-quantum-jobs)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-repetition-delay-spectator-relaxometry-for-instant-go-no-go-checks-on-cloud-quantum-jobs)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Repetition-Delay-Spectator-Relaxometry-for-Instant-GoNo-Go-Checks-on-Cloud-Quantum-Jobs.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Repetition-Delay-Spectator-Relaxometry-for-Instant-GoNo-Go-Checks-on-C.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Repetition-Delay-Spectator-Relaxometry-for-Instant-GoNo-Go-Checks-on.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/KUO6HxENLTiRwEO6zmrA0G54TDriwq94-oKEEfLaGj8)
- [View Implementation Guide on Arweave](https://arweave.net/Ef0LLvixzv-Lce9mFZZs01H2A84LkOTR5aEGfkLIzk4)

**Suggested Citation:**
> Unpatentable.org (2026). *Repetition-Delay Spectator Relaxometry for Instant Go/No-Go Checks on Cloud Quantum Jobs.* Defensive Publication Series.
> https://unpatentable.org/innovation/repetition-delay-spectator-relaxometry-for-instant-go-no-go-checks-on-cloud-quantum-jobs

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Quantum Computing",
  "published": "2026-12-12",
  "arweave_main_tx": "KUO6HxENLTiRwEO6zmrA0G54TDriwq94-oKEEfLaGj8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Ef0LLvixzv-Lce9mFZZs01H2A84LkOTR5aEGfkLIzk4",
  "value_unlocked": "$11.2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
