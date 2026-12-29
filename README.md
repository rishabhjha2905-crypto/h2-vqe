# H₂ ground-state energy with a simulated VQE

A Variational Quantum Eigensolver (VQE) for the hydrogen molecule, with the qubit simulator written from scratch in NumPy. It finds the lowest energy of H₂ at 14 distances between the atoms.

![H₂ energy curve](h2_energy_curve.png)

**This runs on an ordinary computer.** The qubits and their measurements are simulated. The method is the one you would use on a quantum computer.

## Results

| | This project | Reference |
|---|---|---|
| Lowest energy at 0.735 Å | about −1.137 Hartree | −1.1373 Hartree (exact for this model) |
| Bond length | about 0.74 Å | about 0.74 Å (measured) |

- Near the bond length, the best state is about 99% "both electrons in the low level" and 1% "both in the high level".
- At 2.5 Å that second part grows to about 41%.
- Without entanglement (dashed line), the energy is about 0.23 Hartree too high at 2.5 Å.

## How it works

1. **Get the numbers for H₂.** PySCF calculates the electron energies at each distance. These become the coefficients of a two-qubit Hamiltonian:

   `H = c0 − c1 (Z1 + Z2) + c2 Z1Z2 + c3 X1X2 + proton repulsion`

2. **Make a guess.** A rotation by an angle θ and a CNOT gate create the state `cos(θ/2)|00⟩ + sin(θ/2)|11⟩`. Here 00 means both electrons are in the low level, and 11 means both are in the high level.
3. **Measure the energy.** The Z terms come from a normal measurement. The X1X2 term needs a Hadamard gate on both qubits first. Each energy uses 10,000 simulated shots.
4. **Step downhill.** The parameter-shift rule gives the slope from two more energies, and gradient descent updates θ.

## Run it

Open the notebook in Google Colab and run the cells in order, or:

```
pip install -r requirements.txt
```

## Limits

- The STO-3G basis gives the electrons only two levels, so energies are exact for that model but not for real H₂.
- The simulator includes random measurement noise, but not the gate errors of real quantum hardware.
- There is no speed advantage for a molecule this small. An ordinary computer solves it instantly.

## Credits

- Molecular calculations: [PySCF](https://pyscf.org)
- Built in collaboration with Claude (Anthropic).
