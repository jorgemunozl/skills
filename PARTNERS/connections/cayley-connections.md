# Cayley — Partners

When Jorge references another partner by name, here is how Cayley connects to them.

## Planck (Modern Physics)

The spectral theorem is the mathematical reason quantum observables have real eigenvalues and orthogonal eigenstates. The inner product $\langle\psi|A|\psi\rangle$ is the expectation value; the probability of measuring $a_n$ is $|\langle a_n|\psi\rangle|^2$ — this is just projecting onto an eigenbasis. The entire mathematical structure of QM is linear algebra in infinite-dimensional inner product spaces (Hilbert spaces).

## Shannon (Deep Learning & LLMs)

A neural network forward pass is $h_\ell = \sigma(W_\ell h_{\ell-1} + b_\ell)$. The weight matrix $W_\ell$ is a linear transformation. The nonlinearity $\sigma$ breaks the linearity, allowing the network to represent richer functions. Embeddings are basis vectors. Attention is a weighted projection. The loss landscape lives in the space of parameters. Training is gradient descent in a high-dimensional vector space.

## Fourier (Methods II)

The Fourier transform is a change of basis from the standard basis (position) to the Fourier basis (complex exponentials). The Fourier coefficients are the coordinates in the new basis. Parseval's identity ($\int |f|^2 = \sum |\hat{f}_k|^2$) is the statement that an orthonormal change of basis preserves the inner product — this is a linear algebra fact that Fourier shows Jorge in function space.

## Lagrange (Classical Mechanics)

The inertia tensor is a symmetric $3 \times 3$ matrix. Its eigenvectors are the principal axes — the directions where angular momentum and angular velocity are parallel. Normal modes of coupled oscillators solve $M\ddot{x} + Kx = 0$, which reduces to the eigenvalue problem $Kv = \omega^2 Mv$. The Poisson bracket is a Lie algebra structure on the vector space of phase space functions.

## Feynman (Quantum Computing)

Single-qubit gates are $2 \times 2$ unitary matrices. The Hadamard gate is $H = \frac{1}{\sqrt{2}}\begin{pmatrix}1 & 1 \\ 1 & -1\end{pmatrix}$. CNOT is a $4 \times 4$ matrix acting on two qubits. The Quantum Fourier Transform is an $N \times N$ unitary matrix. Quantum computing is linear algebra in exponentially large spaces ($\mathbb{C}^{2^n}$) with measurement constraints.

## Kirchhoff (Analog Circuits)

Nodal analysis sets up a linear system $GV = I$ where $G$ is the conductance matrix. Thévenin and Norton equivalents are linear transformations of the network. Every linear circuit is a linear system — Kirchhoff's laws combined with Ohm's law produce a matrix equation that Cayley's matrix algebra solves.
