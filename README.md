# Qiskit Fall Fest PNC 2026 - Project Submission

## Project Information

**Project Title:** Watching a Quantum Phase Transition: Simulating the Transverse-Field Ising Model with VQE, Trotter Circuits and Error Mitigation in Qiskit

**Name:** Ayush Singh

**Participation Mode:** Online

---

## Project Description

Magnets are made of tiny spins. In the **Transverse-Field Ising Model (TFIM)**, neighbouring spins want to point the same way (up or down along *z*), while an external magnetic field *h* pushes every spin sideways (along *x*). Even at zero temperature these two effects compete, so the system can be in two different **phases**:

- **ordered** (ferromagnet, *h* < *J*): all spins agree, up or down
- **disordered** (paramagnet, *h* > *J*): every spin points along the field

The switch between them happens at *h* = *J*. This is a **quantum phase transition**: quantum fluctuations drive it, not heat.

$$
H \;=\; -J\sum_{i=0}^{n-2} Z_i Z_{i+1} \;-\; h\sum_{i=0}^{n-1} X_i
$$

**Why use a quantum computer?** To describe *n* spins exactly, a classical computer stores 2ⁿ complex numbers. We hit this ourselves: diagonalizing *H* took 0.1 s for 6 spins and 31 s for 10 spins. Storing the state of 50 spins would need about 18 petabytes. A quantum computer stores the state of *n* spins in *n* qubits. This is Feynman's original reason for building quantum computers: *simulate quantum physics with quantum hardware*. The TFIM is the standard first test model, and IBM's well-known 127-qubit "utility" experiment (Kim et al., *Nature* 2023) simulated exactly this kind of model.

In this project I build the full workflow on a 6-qubit chain in Qiskit. I find the ground state with **VQE** and watch the phase transition appear. I simulate the spins evolving in time with **Trotter circuits**. Then I add realistic **noise** and recover accuracy with **readout mitigation** and **Zero-Noise Extrapolation (ZNE)**. Every quantum result is checked against an exact classical answer.

## Objectives

1. Write the TFIM Hamiltonian and its physical observables as Qiskit `SparsePauliOp`s.
2. Compute an exact classical reference (exact diagonalization) and show how its cost grows as 2ⁿ.
3. Use **VQE** with a physics-inspired ansatz to prepare the ground state for field values 0.1 ≤ *h* ≤ 3, and detect the phase transition from the measured order parameter.
4. Simulate the **real-time dynamics** after a sudden quench with Trotterized circuits, and measure how the Trotter error depends on the number of steps.
5. Study how **hardware noise** (depolarizing + readout errors) corrupts the results, and how far **readout mitigation + ZNE** can correct them.

## Methodology

- **Quantum algorithm used:**
  - Variational Quantum Eigensolver (VQE) with a Hamiltonian-Variational Ansatz (HVA)
  - first-order Lie–Trotter time evolution
  - readout-error mitigation and Zero-Noise Extrapolation (unitary folding + polynomial extrapolation)
- **Qiskit tools and libraries:**
  - `qiskit` 2.x: `QuantumCircuit`, `ParameterVector`, `SparsePauliOp`, `Statevector`, `transpile`
  - `qiskit-aer`: `EstimatorV2`, `AerSimulator` (statevector and density-matrix), `NoiseModel`, `depolarizing_error`, `ReadoutError`
  - NumPy / SciPy for exact diagonalization, `expm` and the classical optimizers (L-BFGS-B, COBYLA)
  - Matplotlib for the plots
- **Simulation or hardware used:** Qiskit Aer simulators (ideal and noisy). Qiskit 2.6.2 and qiskit-aer 0.18.4, Python 3.12.
- **Approach and implementation:**

### Step 1: Exact reference (notebook Part 1)
`SparsePauliOp.to_matrix()` turns *H* into a 2ⁿ × 2ⁿ matrix, and `numpy.linalg.eigh` gives the ground state |ψ₀⟩. We measure three things:
- **order parameter** ⟨M_z²⟩ = (1/n²) Σᵢⱼ ⟨ZᵢZⱼ⟩
- **transverse magnetization** ⟨M_x⟩ = (1/n) Σ ⟨Xᵢ⟩
- **energy gap** E₁ − E₀

These are computed for n = 4, 6, 8, 10.

> *Why M_z² and not M_z?* In a finite chain the ground state is the symmetric "cat state" (|↑↑…↑⟩ + |↓↓…↓⟩)/√2, so ⟨M_z⟩ = 0 always. ⟨M_z²⟩ ≈ 1 when the spins are ordered and ≈ 1/n when they are disordered.

### Step 2: VQE ground states (notebook Part 2)
The **variational principle** says E(θ) = ⟨ψ(θ)|H|ψ(θ)⟩ ≥ E₀. So we minimize E(θ) over the circuit parameters θ:

1. **Ansatz (HVA):** start in |+⟩^⊗6, which is the exact ground state when h → ∞. Then repeat 3 layers of `RZZ(θ)` on every bond, followed by `RX(φ)` on every qubit. The circuit is built from the same two pieces as *H*. That gives 33 parameters and 30 CNOTs.
2. **Quantum part:** Aer `EstimatorV2` measures ⟨H⟩.
3. **Gradient:** the **parameter-shift rule**, ∂E/∂θₖ = ½[E(θ + π/2 eₖ) − E(θ − π/2 eₖ)]. All 67 shifted circuits go to Aer in **one batched Estimator call**.
4. **Classical part:** SciPy L-BFGS-B updates θ.
5. **Warm start:** sweep *h* from 3.0 down to 0.1. Each VQE starts from the previous optimum, so the state is carried smoothly across the transition. After the first point, VQE needs only about 30–270 iterations per *h*.
6. **Ablation:** I compare against a "shared-angle" HVA with only 2 parameters per layer.

### Step 3: Quench dynamics (notebook Part 3)
Start with all spins up, |000000⟩, then let the state evolve: |ψ(t)⟩ = e^{−iHt}|000000⟩. The ZZ and X parts of *H* do not commute, so we use the Trotter product formula:

$$
e^{-iHt} \approx \Big(e^{+iJ\,\delta t\sum Z_iZ_{i+1}}\; e^{+ih\,\delta t\sum X_i}\Big)^r = \Big(\textstyle\prod \mathrm{RZZ}(-2J\delta t)\,\prod \mathrm{RX}(-2h\delta t)\Big)^r,\qquad \delta t = t/r
$$

We track ⟨M_z⟩(t) for h = 0.5, 1, 2 and compare against the exact `scipy.linalg.expm`. We also measure the error versus the number of Trotter steps *r*.

### Step 4: Noise and error mitigation (notebook Part 4)
The h = 2 quench uses 4 Trotter steps, which is 40 CNOTs. It is transpiled to IBM-style gates (`rz, sx, x, cx`) and run on a noisy `AerSimulator` with:
- 0.1% depolarizing error on 1-qubit gates
- **1% depolarizing error on CNOTs**
- **2% readout error**
- 20,000 shots

Then two mitigation steps:
1. **Readout mitigation:** prepare |000000⟩ and |111111⟩, learn each qubit's 2×2 confusion matrix *M*, and apply *M*⁻¹ to the measured probabilities.
2. **ZNE:** replace the circuit *U* by U(U†U)ᵏ. The ideal result is unchanged, but the noise is multiplied by λ = 1, 3, 5. Fit ⟨M_z⟩(λ) with a line or parabola and read off λ = 0.

Finally, sweep the CNOT error rate from 0.2% to 3%.

### Repository structure
```
├── TFIM_notebook.ipynb   # the whole project: maths explanations + code + results, run cell by cell
├── requirements.txt      # Python packages needed
├── README.md             # this file
└── results/              # figures saved by the notebook (shown below)
```
The notebook is self-contained: no other code files are needed. It is saved **with all outputs**, so every result, printout and plot can be read on GitHub without running anything.

### How to run
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows PowerShell  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```
Then open **`TFIM_notebook.ipynb`** in VS Code (choose the `.venv` Python as the kernel) or run `jupyter notebook`, and run the cells from top to bottom (Shift + Enter). A full run takes about 3 minutes on a laptop: the 10-spin exact diagonalization (~30 s) and the VQE sweep (~1 min) are the slowest cells.

All randomness is seeded (`SEED = 1234` in the first code cell), so the numbers below reproduce exactly. The figures are written to `results/`.

## Results and Discussion

### 1. The phase transition, exactly
![exact](results/01_exact_phase_diagram.png)

The order parameter drops from 1 to about 1/n, and ⟨M_x⟩ rises toward 1. The drop gets **sharper as the chain grows** (n = 4 → 10) and is centred near h = J. This is how a real phase transition shows up in finite systems. The gap E₁ − E₀ is almost zero in the ordered phase, where the two "all up / all down" states are nearly degenerate, and opens up linearly once h > J. The cost doubles with every spin: 0.1 s for n = 6, 31 s for n = 10.

### 2. VQE reproduces the phase diagram
![ansatz](results/02_ansatz_circuit.png)
![vqe](results/02_vqe_phase_diagram.png)

| h / J | E_VQE | E_exact | ⟨M_z²⟩ VQE | ⟨M_z²⟩ exact | ⟨Z₀Z₅⟩ VQE |
|---|---|---|---|---|---|
| 0.5 (ordered) | −5.52200 | −5.52203 | 0.8714 | 0.8715 | 0.728 |
| 1.0 (critical) | −7.29618 | −7.29623 | 0.4821 | 0.4824 | 0.152 |
| 2.0 (disordered) | −12.63093 | −12.63096 | 0.2671 | 0.2674 | 0.006 |

Across all 30 field values, the **largest energy error is 9.7 × 10⁻⁵** and the **lowest state fidelity is 0.99998**. The end-to-end correlation ⟨Z₀Z₅⟩ shows the physics clearly. In the ordered phase, spins 0 and 5 are strongly correlated even though they never interact directly. In the disordered phase that long-range order is gone.

![vqe-conv](results/02_vqe_convergence.png)

From a random start at the critical point h = J, the hybrid loop converges to within 8 × 10⁻⁴ of the exact energy in about 340 iterations. Warm-starting across the sweep is what brings every point below 10⁻⁴.

**Ansatz design matters (ablation).** The "shared-angle" HVA has only 2 parameters per layer, and it fails exactly where the physics is interesting:

| h / J | error, shared angles | error, one angle per gate |
|---|---|---|
| 2.0 | 6.9 × 10⁻³ | 3.6 × 10⁻⁵ |
| 1.0 | 6.0 × 10⁻² | 4.8 × 10⁻⁵ |
| 0.5 | 2.7 × 10⁻¹ | 2.9 × 10⁻⁵ |
| 0.2 | 5.7 × 10⁻¹ | 2.8 × 10⁻⁷ |

The reason is that an *open* chain is not translation-invariant: the two end spins have only one neighbour. Giving every gate its own angle lets the circuit adapt to the edges. Both ansätze keep the model's Z₂ symmetry (Π Xᵢ commutes with every gate), so VQE lands in the correct symmetric ground state rather than a mixture.

### 3. Dynamics: Trotter circuits vs exact evolution
![quench](results/03_quench_dynamics.png)

After the quench, the field decides the behaviour:
- at h = 0.5 the magnetization **survives** at about 0.75
- at h = 1 it decays to zero
- at h = 2 it **oscillates through zero**

The Trotter circuits (dt = 0.2) agree with the exact evolution to within 0.007, 0.013 and 0.035 respectively.

![trotter-error](results/03_trotter_error.png)

The Trotter error at t = 2 falls as **1/r^2.08**. That is faster than the textbook worst-case 1/r bound, because that bound is loose for a local observable like ⟨M_z⟩. The trade-off is that every extra step costs 10 more CNOTs, and each CNOT adds noise on real hardware.

### 4. Noise and error mitigation
![noisy](results/04_noisy_quench.png)

| method | mean absolute error vs noise-free circuit |
|---|---|
| noisy, raw | 0.040 |
| + readout mitigation | 0.029 |
| + readout mitigation + ZNE (linear) | 0.010 |
| + readout mitigation + ZNE (quadratic) | **0.004** |

Noise **shrinks** the signal toward zero, because depolarizing noise pushes the state toward the maximally mixed state where ⟨M_z⟩ = 0. Readout mitigation fixes the 2% measurement error. For example, at t = 0 the value goes from 0.959 back to 0.998. ZNE then removes most of the gate error, giving **10× lower error overall**.

> Note: the gap between the dashed "noise-free Trotter" line and the black "exact" line at late times is **Trotter error**, not noise. With only 4 steps, dt reaches 0.5 at t = 2. Error mitigation can only recover the *circuit's* ideal answer, not fix the algorithm.

![zne](results/04_zne_explained.png)

At t = 0.8, the folded circuits (40, 120 and 200 CNOTs) give ⟨M_z⟩ = −0.513, −0.389 and −0.300. A parabola through these points extrapolates to **−0.587**, which matches the noise-free value of −0.587.

![sweep](results/04_noise_sweep.png)

ZNE reduces the error about **8×** at p₂ = 0.2%, but only about **1.6×** at p₂ = 3%. At the λ = 5 scale the circuit has 200 noisy CNOTs, the signal is almost gone, and the extrapolation becomes unreliable. Error mitigation therefore works best on hardware that is already fairly good.

## Conclusion

**Achieved:**
- An end-to-end quantum simulation of a quantum phase transition in Qiskit, verified against an exact classical reference at every step.
- **VQE** with a symmetry-preserving, physics-inspired ansatz finds the 6-spin ground state to within 10⁻⁴ across the whole phase diagram. The order parameter and correlations it measures clearly show the transition near h = J.
- **Trotter circuits** reproduce the quench dynamics on both sides of the transition, with a measured error scaling of 1/r².
- On a realistic noisy simulator, **readout mitigation + ZNE** cut the error 10×, from 0.040 to 0.004. The results also show where this stops working.

**Limitations:**
- Everything ran on a *simulator* with 6 qubits. At this size a laptop solves the problem exactly, so this is a **proof of workflow, not a quantum advantage**.
- The noise model (depolarizing + readout) is simpler than real hardware. Real hardware adds crosstalk, T1/T2 relaxation and coherent errors, plus limited qubit connectivity.
- VQE used exact expectation values (no shot noise). With finite shots it would need many more measurements.
- ZNE amplifies statistical noise and gets worse as the circuit gets deeper.

**Possible future improvements:**
- Run the noisy Trotter experiment on real IBM Quantum hardware with `qiskit-ibm-runtime`, using its built-in TREX / ZNE / dynamical decoupling options.
- Use second-order (Suzuki) Trotter formulas to get the same accuracy with fewer steps.
- Go to larger chains (12–20 qubits) with matrix-product-state simulation in Aer, and do finite-size scaling to estimate the critical point and exponents.
- Add a longitudinal field or a second-neighbour coupling (non-integrable models), where classical methods get harder.

## Project Repository

https://github.com/YOUR-USERNAME/qiskit-tfim-phase-transition  ← *replace with your repo link*

## References

1. Qiskit documentation: https://docs.quantum.ibm.com/ (`SparsePauliOp`, Estimator primitives, transpiler)
2. Qiskit Aer: https://github.com/Qiskit/qiskit-aer (`AerSimulator`, `EstimatorV2`, noise models)
3. IBM Quantum, *Error mitigation and suppression techniques*: https://quantum.cloud.ibm.com/docs/en/guides/error-mitigation-and-suppression-techniques
4. P. Pfeuty, "The one-dimensional Ising model with a transverse field," *Annals of Physics* 57, 79 (1970)
5. S. Sachdev, *Quantum Phase Transitions*, 2nd ed., Cambridge University Press (2011)
6. A. Peruzzo *et al.*, "A variational eigenvalue solver on a photonic quantum processor," *Nature Communications* 5, 4213 (2014)
7. R. Wiersema *et al.*, "Exploring entanglement and optimization within the Hamiltonian Variational Ansatz," *PRX Quantum* 1, 020319 (2020)
8. S. Lloyd, "Universal quantum simulators," *Science* 273, 1073 (1996)
9. K. Temme, S. Bravyi, J. Gambetta, "Error mitigation for short-depth quantum circuits," *Phys. Rev. Lett.* 119, 180509 (2017)
10. T. Giurgica-Tiron *et al.*, "Digital zero noise extrapolation for quantum error mitigation," *IEEE QCE* (2020)
11. Y. Kim *et al.*, "Evidence for the utility of quantum computing before fault tolerance," *Nature* 618, 500 (2023)
12. M. Schuld, V. Bergholm *et al.*, "Evaluating analytic gradients on quantum hardware" (parameter-shift rule), *Phys. Rev. A* 99, 032331 (2019)
13. Qiskit Fall Fest PNC 2026 lecture slides: Day 3 (noise models), Day 4 (error mitigation), Day 6 (VQE & QAOA)
