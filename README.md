# Quantum Coin Flip – Quantum Random Bit and Number Generator

## Project Overview
This project demonstrates how quantum computing can generate random bits and numbers using Qiskit and a quantum simulator.

## Objectives
- Create a one-qubit quantum coin flip.
- Use the Hadamard (H) gate to create superposition.
- Measure the qubit to obtain 0 or 1.
- Extend the circuit to four qubits to generate numbers from 0 to 15.

## Technologies Used
- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Implementation
1. Created a quantum circuit with one qubit and one classical bit.
2. Applied the Hadamard gate.
3. Measured the qubit.
4. Simulated 1,000 measurements.
5. Extended the circuit to four qubits.
6. Converted binary outcomes into decimal numbers.
7. Visualized the results using bar graphs.

## Results
- Single-qubit simulation: 504 zeros and 496 ones.
- Four-qubit simulation: Generated all 16 possible outcomes (0–15).
- Total measurements: 1,000.
- Testing confirmed that all 16 outcomes were generated.

## How to Run
1. Open the `Quantum_Coin_Flip_Project.ipynb` notebook.
2. Open it in Google Colab.
3. Run the cells from top to bottom.
4. View the outputs and graphs.

## Limitation
This project uses a quantum simulator, not a physical quantum computer. Actual quantum hardware may produce different results due to noise and measurement errors.
