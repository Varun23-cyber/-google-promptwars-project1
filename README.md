# Superdense Coding Protocol — Quantum Computing Internship Project

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Varun23-cyber/1M1B_Quantum_Computing_Internship_Project/blob/main/1M1B_Internship_project.ipynb)

An end-to-end implementation and verification of the **Superdense Coding Protocol** using **Qiskit SDK v2** (`StatevectorSampler`). This project demonstrates how two parties (Alice and Bob) sharing an entangled Bell pair can transmit **two classical bits of information (`00`, `01`, `10`, `11`) by physically sending only a single qubit**[cite: 14, 15].

---

## Quantum Mechanics & Protocol Overview

Without pre-shared entanglement, Holevo's bound restricts a single qubit to carrying at most 1 bit of readable classical information[cite: 40]. Superdense coding bypasses this limit using three stages:

1. **Entanglement Distribution (`create_bell_pair`):**
   Prepares the maximally entangled $\vert{}\Phi^+\rangle$ Bell state between Alice ($q_0$) and Bob ($q_1$) using a Hadamard ($H$) gate followed by a Controlled-NOT ($CX$) gate[cite: 14, 42]:
   $$\vert{}\Phi^+\rangle = \frac{1}{\sqrt{2}}(\vert{}00\rangle + \vert{}11\rangle)$$

2. **Local Pauli Encoding (`encode_message`):**
   Alice applies local single-qubit gates exclusively to her qubit ($q_0$) to map her 2-bit classical message onto one of four orthogonal Bell states (aligned with Qiskit's little-endian $\vert{}q_1 q_0\rangle$ ordering)[cite: 40, 41, 182]:

   | Classical Message | Gate Applied to Alice's Qubit ($q_0$) | Resulting Entangled Bell State | Bob's Decoded Output (1,024 Shots) |
   | :---: | :---: | :---: | :---: |
   | **`00`** | $I$ (Identity) | $\Vert{}\Phi^+\rangle = \frac{1}{\sqrt{2}}(\Vert{}00\rangle + \Vert{}11\rangle)$ | **`{'00': 1024}` (100%)** |
   | **`01`** | $Z$ (Phase-Flip) | $\Vert{}\Phi^-\rangle = \frac{1}{\sqrt{2}}(\Vert{}00\rangle - \Vert{}11\rangle)$ | **`{'01': 1024}` (100%)** |
   | **`10`** | $X$ (Bit-Flip) | $\Vert{}\Psi^+\rangle = \frac{1}{\sqrt{2}}(\Vert{}01\rangle + \Vert{}10\rangle)$ | **`{'10': 1024}` (100%)** |
   | **`11`** | $X$ followed by $Z$ | $\Vert{}\Psi^-\rangle = \frac{1}{\sqrt{2}}(\Vert{}01\rangle - \Vert{}10\rangle)$ | **`{'11': 1024}` (100%)** |

3. **Bell-Basis Decoding (`decode_message`):**
   Upon receiving Alice's qubit, Bob applies $CX(0, 1)$ followed by $H(0)$ and measures both qubits in the computational basis to deterministically recover both classical bits[cite: 15, 182].

---

##References & Acknowledgments 

**1. Qiskit Textbook — Superdense Coding (superdense-coding.ipynb):**  Reference for Bell-state encoding and decoding protocol design.   

**2. IBM Quantum Documentation & Tutorials:**  Reference for Qiskit SDK v2.x QuantumCircuit, StatevectorSampler, and plot_histogram APIs.

**3. Bennett, C. H., & Wiesner, S. J. (1992):** Communication via one- and two-particle operators on Einstein-Podolsky-Rosen states, Physical Review Letters, 69(20), 2881–2884.

**4. AI Tool Acknowledgment:** Google Gemini was consulted for project planning, debugging Qiskit v2 StatevectorSampler and Matplotlib syntax, and structuring documentation. All source code, input validation logic, simulations, and outputs were written and executed independently by the author.

---

## Repository Structure

```text
1M1B_Quantum_Computing_Internship_Project/
├── <YOUR_NOTEBOOK_NAME>.ipynb   # Complete Qiskit v2 implementation & 2x2 histogram test bench
├── README.md                     # Project documentation, math formulation, and references
└── assets/                       # Circuit diagrams and simulation output plots (optional)
