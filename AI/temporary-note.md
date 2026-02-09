# Temporary Note — The Illustrated Transformer

## Self-Attention

### Self-attention (matrix form)

$$
\mathrm{softmax}\left(\frac{QK^{\mathsf{T}}}{\sqrt{d_k}}\right)V = Z
$$

- Word embeddings: $X_{n \times d}$
- $Q_{n \times m} = X_{n \times d} \times W{^Q}{_{d \times m}}$
- $K_{n \times m} = X_{n \times d} \times W{^K}{_{d \times m}}$
- $V_{n \times m} = X_{n \times d} \times W{^V}{_{d \times m}}$
- $S_{n \times n} = Q_{n \times m} \times K^{\mathsf{T}}$: each entry $s_{ij} = q_i \cdot k_j$ is a dot-product similarity (compatibility score). Bigger = token $i$ (as a query) is more aligned with token $j$ (as a key), so $i$ should pay more attention to $j$.
- (Causal / masked self-attention, decoder) Mask future tokens before softmax: set $S_{i,j} = -\infty$ if $i < j$, so softmax assigns them ~0 attention.
- Let $A = \mathrm{softmax}\left(\frac{S}{\sqrt{d_k}}\right)$ (after masking). $A_{i,j}$ are the attention weights, indicating how much attention $i$ pays to $j$.
- In causal/masked self-attention, $A_{i,j} = 0$ if $i < j$ (no attention paid to future tokens).
