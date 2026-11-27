# ⚛️ Qiskit Fall Fest 2026

Welcome to the official repository for the **Qiskit Fall Fest 2026**! 
This repo will contain material and links to the needed resources for this years QFF. 

### Install Requirements
Install the latest stable version of Qiskit, the Aer simulator, and visualization utilities.
```bash
pip install qiskit qiskit-aer matplotlib jupyterlab
```

## 📂 Repository Structure

* 📁 **`notebooks/`** — Jupyter Notebooks containing learning material and hackathon prompts
* In this repository you can find previous and current official **[Qiskit Fall Fest learning material](https://github.com/Q-Bees/Qiskit-Fall-Fest)**
* In this repository is a **[Qiskit fundamentals course](https://github.com/JoeyRogers-svg/Qiskit-fundamentals/blob/main)** organised by Sebastian E. Grodzietzki, IBM Quantum Ambassador Leader DACH with his student Joey Rogers
* In this repository is learning material for our [**IQM Coding Days**](https://github.com/Q-Bees/IQM-2026-Summer-School)
* And here are all informations about our [**Hackathon starting on Nov 27th**] (https://github.com/quantumgrad/Qiskit-Fall-Fest-2026/blob/main/QFF26-hackathon-prompts/readme.md)
* 📄 **`README.md`** — Project overview and setup instructions (this file).


## 🛠️ Verify Your Setup (Bell State Example)

You can check if your environment is configured correctly by running this simple snippet to create quantum entanglement (a Bell State) in your notebook:

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# 1. Create a Quantum Circuit with 2 qubits and 2 classical bits
qc = QuantumCircuit(2, 2)

# 2. Apply a Hadamard gate to qubit 0 (putting it into superposition)
qc.h(0)

# 3. Apply a CNOT gate (control: 0, target: 1) to entangle the qubits
qc.cx(0, 1)

# 4. Measure both qubits into the classical bits
qc.measure([0, 1], [0, 1])

# 5. Initialize the Aer simulator and run the circuit
simulator = AerSimulator()
job = simulator.run(qc, shots=1024)
result = job.result()

# 6. Print the measurement counts (should output ~50% '00' and ~50% '11')
counts = result.get_counts(qc)
print("Measurement Results:", counts)
```

## 🤝 Contributing

If you want to contribute your solutions or custom notebooks to this repository:
1. Create a new branch (`git checkout -b feature-your-name`).
2. Stage and commit your changes (`git commit -m "Add quantum simulation notebook"`).
3. Push to your branch (`git push origin feature-your-name`).
4. Open a **Pull Request** on GitHub for review.

Pull requests to this starter repo are welcome for learning-material contributions. Hackathon teams submit one form entry with their own public project repo and demo or notebook links.


## 📝 License

This project is licensed under the **MIT License** 

