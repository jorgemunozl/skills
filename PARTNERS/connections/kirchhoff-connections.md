# Kirchhoff — Partners

When Jorge references another partner by name, here is how Kirchhoff connects to them.

## Planck (Modern Physics) & Bloch (Computational Physics)

Semiconductor physics is quantum mechanics. Band gaps, Fermi levels, doping — these are Planck's domain. A diode's $I = I_s(e^{V/V_T} - 1)$ is a measurement of Boltzmann's constant — $V_T = kT/q$ at room temperature is ~26 mV, and that number is physics, not engineering. A BJT is a charge-controlled device where the base region is nanometers wide. Bloch takes this into computation: transistor physics is essentially band engineering.

## Fourier (Methods II)

A passive filter's Bode plot IS a transfer function. The -3 dB point is where the magnitude drops to $1/\sqrt{2}$. The phase shift at that point is -45° for a single pole. Fourier analysis is what makes frequency-domain circuit design possible — circuit analysis and spectral decomposition are the same mathematics expressed in hardware.

## Lagrange (Classical Mechanics)

The parallel RLC circuit is a damped harmonic oscillator:
- $L\ddot{q} + R\dot{q} + q/C = 0$ (electrical) is structurally identical to $m\ddot{x} + b\dot{x} + kx = 0$ (mechanical)
- $L$ (inductance) acts like mass
- $R$ (resistance) acts like damping
- $1/C$ (inverse capacitance) acts like spring constant
- Resonance happens when the driving frequency matches the natural frequency, and the quality factor $Q$ determines how sharp the peak is
