# Week 9: BERT vs GPT-2 Attention Visualization

A Jupyter notebook (`week9.ipynb`) that loads two pretrained transformer models, **BERT** (`bert-base-uncased`) and **GPT-2** (`gpt2`), runs a sentence through both, and plots the real post-softmax attention weights as heatmaps so the two architectures can be compared side by side.

## What it demonstrates

| | BERT | GPT-2 |
|---|---|---|
| Architecture | Encoder (bidirectional) | Decoder (causal / autoregressive) |
| Attention pattern | Each token can attend to tokens on **both sides** | Each token can attend only to **previous tokens and itself** |
| Heatmap shape | Full matrix | Lower-triangular matrix |

The heatmaps use the actual attention matrices returned by the models (not approximations). Each row sums to 1, because it is the output of a softmax.

## Requirements

- Python 3.9+
- `torch`
- `transformers`
- `matplotlib`
- `seaborn`

Install with:

```bash
pip install torch transformers matplotlib seaborn
```

An internet connection is needed the first time to download the model weights from the Hugging Face Hub (about 440 MB for BERT and 548 MB for GPT-2). They are cached afterwards. Setting an `HF_TOKEN` environment variable is optional; it only avoids the "unauthenticated requests" warning and gives higher rate limits.

## How to run

1. Open `week9.ipynb` in Jupyter, JupyterLab, VS Code, or Google Colab.
2. Run the notebook cell that contains the program.
3. When prompted, type a sentence and press Enter.
4. Two heatmaps are displayed: BERT first, then GPT-2.

Example input used in the saved run:

```
Sai Saranya will complete the project documentation by Friday.
```

## What the program does

1. **`load_model(model_name)`** loads the tokenizer and model. It uses `attn_implementation="eager"` so the attention matrices are actually returned, and puts the model in eval mode.
2. **`get_attention(tokenizer, model, sentence)`** tokenizes the sentence, runs the model with `output_attentions=True` under `torch.no_grad()`, and returns the tokens plus the attention tensor of the chosen layer with shape `(heads, seq_len, seq_len)`.
3. **`plot_attention(attention, tokens, model_name, head_index)`** draws a seaborn heatmap (`YlGnBu`, values annotated to 2 decimals, scale fixed to 0–1) with query tokens on the y-axis and key tokens on the x-axis.
4. **`main()`** ties it together: reads the sentence, loads both models, prints the tokens and tensor shapes, shows both heatmaps, and prints a short list of classroom observations.

## Configuration

Set at the top of the program:

| Variable | Default | Meaning |
|---|---|---|
| `BERT_NAME` | `"bert-base-uncased"` | BERT checkpoint to load |
| `GPT2_NAME` | `"gpt2"` | GPT-2 checkpoint to load |
| `LAYER_INDEX` | `-1` | Which layer to visualize (`-1` = last layer) |
| `HEAD_INDEX` | `0` | Which attention head to visualize (0–11 for both models) |

Change `LAYER_INDEX` and `HEAD_INDEX` to see how different layers and heads behave.

## Sample output

For the example sentence above:

- **BERT tokens** (13): `[CLS] sai sara ##nya will complete the project documentation by friday . [SEP]`
- **GPT-2 tokens** (12): `S ai ĠSar anya Ġwill Ġcomplete Ġthe Ġproject Ġdocumentation Ġby ĠFriday .`
- **Attention tensor shapes:** BERT `(12, 13, 13)`, GPT-2 `(12, 12, 12)`, which is 12 heads for each model.

Notes on the tokens:

- BERT lowercases the text and adds the special `[CLS]` and `[SEP]` tokens. Words outside its vocabulary are split into word pieces (`##nya`).
- GPT-2 uses byte-pair encoding. `Ġ` marks a token that starts with a space, and no special tokens are added.

## Key observations

1. BERT can attend to tokens on both sides.
2. GPT-2 can attend only to previous tokens and itself (hence the triangular heatmap).
3. Every row of attention weights sums to 1.
4. Different attention heads learn different patterns, so changing `HEAD_INDEX` changes the picture.

## Known issue

The program uses `DEFAULT_SENTENCE` when the input is left empty, but that variable is never defined in the code. Pressing Enter without typing a sentence will raise a `NameError`. To fix it, add this line near the other settings at the top:

```python
DEFAULT_SENTENCE = "The quick brown fox jumps over the lazy dog."
```

## Project structure

```
.
├── week9.ipynb   # notebook with the attention visualization program
└── README.md     # this file
```
