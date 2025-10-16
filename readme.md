# 🧠 Neural ODE – Simple PyTorch Example

This project shows a **minimal working example** of a **Neural Ordinary Differential Equation (Neural ODE)** implemented in PyTorch using the [`torchdiffeq`](https://github.com/rtqichen/torchdiffeq) library.

---

## 📘 What Is a Neural ODE?

A **Neural ODE** replaces the usual stack of neural network layers (like in ResNets) with a **continuous transformation** over time.  
Instead of applying a fixed number of layers, the model learns how the hidden state **changes continuously**, described by a differential equation:

\[
\frac{dy}{dt} = f(y, t, \theta)
\]

The function \( f \) is parameterized by a neural network.  
We then use an **ODE solver** to integrate this function and find the output after some time \( t \).

---

## ⚙️ Requirements

Install dependencies first:

```bash
pip install torch torchdiffeq matplotlib
