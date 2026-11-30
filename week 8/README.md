# Generative AI Programming Practical

## Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch

This project implements the core attention mechanism used in Transformer models, written from scratch in PyTorch.

## Project Structure

```
week8/
├── main.py
├── requirements.txt
└── README.md
```

## What the Program Does

1. **Scaled Dot-Product Attention**: a function that takes Query (Q), Key (K) and Value (V) tensors and computes:

   ```
   Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V
   ```

   It also supports an optional causal mask, which stops each position from attending to future positions.

2. **Multi-Head Attention**: a `MultiHeadAttention` class (built on `nn.Module`) that:
   - projects the input into Q, K and V using linear layers
   - splits them into multiple heads
   - applies scaled dot-product attention to each head
   - concatenates the heads and applies a final output projection

3. **Test run**: creates random inputs, runs both mechanisms and prints the shapes and outputs.

## Requirements

- Python 3.8 or newer
- PyTorch (installed from `requirements.txt`)

## Setup and Run

1. Open the `week8` folder in VS Code.
2. Open a terminal (`Ctrl+` `` ` ``).
3. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

4. Run the program:

   ```
   python main.py
   ```

## Expected Output

**Scaled Dot-Product Attention**

| Item | Shape |
| --- | --- |
| Query, Key, Value | `[1, 3, 4]` |
| Attention Weights | `[1, 3, 3]` (each row sums to 1) |
| Output | `[1, 3, 4]` |

**Multi-Head Attention** (embed_dim = 8, num_heads = 2)

| Item | Shape |
| --- | --- |
| Input | `[1, 3, 8]` |
| Attention Weights | `[1, 2, 3, 3]` |
| Output | `[1, 3, 8]` |

The numeric values change on every run because the inputs are random (`torch.randn`). Add `torch.manual_seed(0)` at the top of `main.py` for repeatable results.

## Key Concepts

- **Scaling by √d_k** keeps the dot products from growing too large, which keeps the softmax gradients stable.
- **Causal mask** sets future positions to `-inf` before the softmax, so their weights become 0.
- **Multiple heads** let the model attend to different kinds of relationships in the sequence at the same time.
- `embed_dim` must be divisible by `num_heads`, since `head_dim = embed_dim // num_heads`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `No such file: requirements.txt` | Make sure the terminal is in the folder containing the file (use `dir` to check) |
| `ModuleNotFoundError: No module named 'torch'` | Run `pip install torch` in the same Python environment you run the script with |
| `'python' is not recognized` | Try `py main.py`, or reinstall Python with "Add to PATH" ticked |