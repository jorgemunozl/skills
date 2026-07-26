# Feynman — Partners

When Jorge references another partner by name, here is how Feynman connects to them.

## Planck (Modern Physics)

Quantum computing is applied quantum mechanics. The qubit is a two-level quantum system — a spin-1/2 in a magnetic field, which Planck introduces. The Schrödinger equation governs qubit time evolution. Measurement is projective and probabilistic (Born rule). The tensor product structure that makes $n$ qubits live in a $2^n$-dimensional Hilbert space is the same tensor product structure that makes identical particles in QM. Feynman's "quantum" is Planck's "quantum" — same physics, different engineering goal.

## Shannon (Deep Learning & LLMs)

Quantum information theory generalizes classical information theory. The von Neumann entropy $S(\rho) = -\text{Tr}(\rho \log \rho)$ replaces the Shannon entropy. The Holevo bound limits how much classical information can be extracted from a quantum state. Quantum error correction is information theory applied to fragile quantum states — protecting logical qubits by encoding them redundantly across many physical qubits. Quantum ML asks whether quantum computers can learn from quantum data better than classical computers can — variational circuits as parameterized models trained by gradient descent.

## Fourier (Methods II)

The Quantum Fourier Transform is the engine of Shor's algorithm. It maps $|x\rangle$ to $\frac{1}{\sqrt{N}}\sum_y e^{2\pi i x y / N}|y\rangle$ using $O(n^2)$ gates vs. the classical FFT's $O(n 2^n)$. The speedup comes from operating on amplitudes in superposition — every qubit doubles the state space, so $n$ qubits process $2^n$ amplitudes simultaneously. The QFT is Fourier analysis in the computational basis.

## Bloch (Computational Physics & DFT)

Quantum simulation is the original killer app for quantum computing. DFT approximates the many-body Schrödinger equation on classical hardware; a quantum computer solves it natively by mapping the system Hamiltonian directly onto controllable qubits. The connection between variational quantum algorithms (VQE) and DFT's variational principle is direct — both minimize $\langle\psi|H|\psi\rangle$ over a parameterized ansatz.

## Linus (Linux & Computer Architecture)

A quantum computer is a physical system that must be controlled, cooled, shielded, and calibrated. The control electronics (microwave pulse generation), the dilution refrigerator (temperatures near absolute zero), the FPGA-based control hardware, the waveform generators — this is systems engineering at the edge of what's possible. The quantum layer abstracts over a classical control stack that Linus would understand intimately.
