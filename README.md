# FYS-STK4155 – Project 3

**Applied Data Analysis and Machine Learning**  
*Anvendt dataanalyse og maskinlæring*

University of Oslo (UiO) — Autumn 2026

## Project Overview

**Project title: Quantum Tunneling Using Numerical Methods and Physics-Informed Neural Networks**

This repository contains our group submission for Project 3 in FYS-STK4155 at the University of Oslo.

The project follows **Path A: Solving Differential Equations with Neural Networks** and investigates quantum tunneling through a one-dimensional rectangular potential barrier by solving the time-dependent Schrödinger equation.

The study considers the following approaches:

- Semi-analytical solution using eigenfunction expansion.
- Classical numerical methods.
- Neural networks with hard-constrained conditions.
- Physics-informed neural networks (PINNs).

The performance of the different approaches is evaluated through wavefunction accuracy, probability densities, numerical errors, and probability evolution.

The project also investigates the influence of neural network architecture, activation functions, collocation points, optimization algorithms, learning rates, and loss-function penalty weights.

## Group Members

- Paula Solange Gund
- Elia Sundström
- Raji Youssef

## Repository Contents

- `Code/` — Python source files and Jupyter Notebooks for reproducing the project results.
- `requirements.txt` — Required Python packages.
- `README.md` — Project documentation and instructions.
- Final project report in PDF format.
- Supporting figures and numerical results, where applicable.

## Programming Language and Tools

- Python
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- JAX

## Dependencies and Installation

The required Python packages are listed in `requirements.txt`.

To install all dependencies, run the following command from the root directory of the repository:

```bash
pip install -r requirements.txt
```

To launch Jupyter Notebook, run:

```bash
jupyter notebook
```

## Code and Notebook Descriptions

The computational implementation is located in the `Code/` directory.

| File | Description | Results Produced |
|---|---|---|
| `Project3_final.ipynb` | Semi-analytical, numerical, hard-constrained neural network and PINN solutions of the quantum tunneling problem. | Wavefunction evolution, probability densities, error analysis, training losses, hyperparameter studies, and scientific figures. |

## Reproducing the Results

1. Clone or download this repository.
2. Install the required Python packages using `requirements.txt`.
3. Launch Jupyter Notebook.
4. Navigate to the `Code/` directory.
5. Open `Project3_final.ipynb`.
6. Restart the kernel and execute all cells sequentially.

Fixed random seeds are used where applicable to support the reproducibility of the numerical experiments and neural network training.

Some neural network training experiments may require substantial computational time.

## Project Report

The final scientific report will be available as a PDF file in the root directory of this repository.

The report presents the theoretical background, computational methodology, numerical experiments, results, discussion, and conclusions.

## Purpose

This repository serves as a collaborative workspace for the development, documentation, reproducibility, and academic evaluation of Project 3 in FYS-STK4155.
