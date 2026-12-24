# Multi-Layer Perceptron for Non-Linear XOR Classification

From-scratch 2-2-1 Multi-Layer Perceptron (MLP) implemented in NumPy to solve the non-linearly separable XOR problem with analytical backpropagation and batch gradient descent.

## Contents

- [main.ipynb](main.ipynb) — Contains:
  1. Single-sample analytical verification for $x = [1, 0]$, $y = 1$.
  2. Vectorized `XorMlp` class implementing sigmoid activations, half-MSE loss, chain-rule gradients, and XOR convergence tracking.

## Architecture and Gradients

Topology: 2 input features $\rightarrow$ 2 hidden sigmoid neurons $\rightarrow$ 1 output sigmoid neuron.

**Forward pass:**
- $z^{(1)} = x W^{(1)} + b^{(1)}$, $a^{(1)} = \sigma(z^{(1)})$
- $z^{(2)} = a^{(1)} W^{(2)} + b^{(2)}$, $\hat{y} = \sigma(z^{(2)})$
- $L = \frac{1}{2}(\hat{y} - y)^2$

**Backward pass:**
- $\delta^{(2)} = (\hat{y} - y) \cdot \hat{y}(1 - \hat{y})$
- $\delta^{(1)} = \left(\delta^{(2)} (W^{(2)})^T\right) \odot a^{(1)}(1 - a^{(1)})$
- $\nabla_{W^{(2)}} L = (a^{(1)})^T \delta^{(2)}$, $\nabla_{b^{(2)}} L = \delta^{(2)}$
- $\nabla_{W^{(1)}} L = x^T \delta^{(1)}$, $\nabla_{b^{(1)}} L = \delta^{(1)}$
- $\theta \leftarrow \theta - \eta \cdot \nabla_{\theta} L$

## XOR Convergence (10,000 Iterations, $\eta = 1.0$)

| $x_1$ | $x_2$ | Target $y$ | Predicted $\hat{y}$ | Decision ($\hat{y} \ge 0.5$) |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0.0526 | 0 |
| 0 | 1 | 1 | 0.9490 | 1 |
| 1 | 0 | 1 | 0.9490 | 1 |
| 1 | 1 | 0 | 0.0566 | 0 |

## Running the Notebook

```bash
pip install numpy pandas jupyter
cd lab02_xor_mlp
jupyter notebook main.ipynb
```
