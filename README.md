# Superdense Coding Protocol - Quantum Computing Internship Project

[![Open In Colab](https://colab.research.google.com/github/Varun23-cyber/1M1B_Quantum_Computing_Internship_Project/blob/main/Superdense-Coding.ipynb)

An end-to-end implementation and verification of the **Superdense Coding Protocol** using **Qiskit SDK v2** ('StatevectorSampler'). This project demonstrates how two parties (Alice and Bob) sharing an entangled Bell pair can transmit **two classical bits of information ('00', '01', '10', '11') by physically sending only a single qubit** [span_6] (start_span) [span_6] (end_span)[span_7] (start_span) [span_7] (end_span).

---

## Quantum Mechanics & protocol Overview

Without pre-shared entanglement, Holevo's bound restricts a single qubit to carrying at most 1 bit readable classical information [span_8] (start_span)[span_8](end_span). Superdene coding bypasses this limit using three stages:

1. **Entanglement Distribution ('create_bell_pair'):**
   Prepares the maximally entangled $\vert{}\phi^+\rangle$ Bell state between Alice ($q_0$) and Bob ($q_1$) using a Hadmard ($H$) gate followed by a Controlled-NOT ($CX$) gate [span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span):
   $$\vert{}\phi^+\rangle = \frac{1}{\sqrt{2}}(\ver{}00\rangle + \vert{}11\rangle)$$
   
2. **Local Pauil Encoding ('encode_message'):**
   Alice applies local single-qubit gates exclusively to her qubit ($q_0$) to map her 2-bit classical message onto one of four orthogonal Bell states (aligned with Qiskit's little-endian $\vert{}q_1 q_0\rangle$ ordering) [span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span):

   | Classical Message | Gate Applied to Alice's Qubit ($q_0$) | Resulting Entangled Bell State | Bob's Decoded Output (1,024 Shots) |
   | :---: | :---: | :--: |
   | **'00'** | 
