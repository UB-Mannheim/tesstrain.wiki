## Training hints from Claude Sonnet 4.6

Q: I'd like to run a new training which uses dropout with the updated code. Which model architecture would you suggest?

A: Now I have a clear picture of the network description language. Here's my recommendation:

---

## Suggested Model Architecture with Dropout

### The `Do<rate>` spec

The network builder already parses dropout via `ParseD()`:
```
Do0.5   →  Dropout layer with 50% rate
Do0.25  →  Dropout layer with 25% rate
```

---

### Recommended architecture

For a **standard Tesseract OCR training** (based on the existing `lstm` model family), here is a solid baseline with dropout added in the right places:

```
[1,36,0,1 Ct5,5,16 Mp3,3 Lfx96 Do0.25 Lfx96 Do0.25 O1c105]
```

**Layer by layer:**

| Spec | Layer | Purpose |
|---|---|---|
| `1,36,0,1` | Input | Batch=1, height=36, width=variable, depth=1 (greyscale) |
| `Ct5,5,16` | Conv (tanh) 5×5, 16 features | Local feature extraction |
| `Mp3,3` | MaxPool 3×3 | Spatial downsampling |
| `Lfx96` | Bidirectional LSTM, 96 units | Sequence modelling, left-to-right |
| `Do0.25` | **Dropout 25%** | Regularise after first LSTM |
| `Lfx96` | Bidirectional LSTM, 96 units | Deeper sequence modelling |
| `Do0.25` | **Dropout 25%** | Regularise after second LSTM |
| `O1c105` | Softmax output | CTC output (replace 105 with your charset size) |

---

### Placement rationale

- **After LSTM layers, not before**: Dropout on LSTM outputs is the most effective placement; applying it to the input of an LSTM is less standard and can destabilise training.
- **Not on the final output layer**: Dropout before softmax/CTC would corrupt the label distributions.
- **Not on the convolution input**: The convolutional front-end has few parameters; dropout there rarely helps and can harm early feature learning.

### Dropout rate guidance

| Rate | Recommendation |
|---|---|
| `Do0.1–0.2` | Small datasets, conservative regularisation |
| `Do0.25–Do0.3` | **Good general starting point** |
| `Do0.5` | Large datasets only; can be too aggressive for OCR |

Start with **`Do0.25`**. If validation loss is still overfitting after a few thousand iterations, increase to `Do0.3` or `Do0.35`.

---

### Training command

```bash
lstmtraining \
  --model_output output/mymodel \
  --traineddata path/to/lang.traineddata \
  --train_listfile train.list \
  --eval_listfile eval.list \
  --net_spec '[1,36,0,1 Ct5,5,16 Mp3,3 Lfx96 Do0.25 Lfx96 Do0.25 O1c105]' \
  --learning_rate 1e-4 \
  --max_iterations 50000
```

> **Note**: Replace `O1c105` with `O1c<N>` where `N` matches the number of characters in your UNICHARSET (you can check with `unicharset_extractor`). The `lstmtraining` tool will also print a warning and auto-correct the number if it doesn't match.

Q: In a previous training (still without dropout) I used `--net_spec '[1,48,0,1Ct3,3,16Mp3,3Lfys64Lfx96Lrx96Lfx384O1c###]'`.

A: Good — that's a well-known Tesseract architecture. Let me break it down and then suggest where to insert dropout:

### Your existing spec, annotated

| Spec | Layer |
|---|---|
| `1,48,0,1` | Input — height=48, variable width, greyscale |
| `Ct3,3,16` | Conv (tanh) 3×3, 16 features |
| `Mp3,3` | MaxPool 3×3 |
| `Lfys64` | LSTM forward, **y-direction, summarising** — collapses height to 1 |
| `Lfx96` | LSTM forward, x-direction, 96 units |
| `Lrx96` | LSTM reverse, x-direction, 96 units |
| `Lfx384` | LSTM forward, x-direction, 384 units (the heavy lifter) |
| `O1c###` | CTC Softmax output |

`Lfx96` + `Lrx96` together form a manual bidirectional pair (equivalent to `Lbx96`). The large `Lfx384` then aggregates their outputs.

---

### Suggested spec with dropout

```
[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lfx96 Lrx96 Do0.25 Lfx384 Do0.25 O1c###]
```

**Why these two positions specifically:**

1. **`Do0.25` after `Lrx96`** — regularises the output of the bidirectional pair before the large aggregating LSTM sees it. This is the most impactful position: `Lfx384` has by far the most parameters and benefits most from seeing regularised inputs.

2. **`Do0.25` after `Lfx384`** — regularises the final LSTM representation just before the output layer, preventing the last layer from over-relying on specific features.

**Why not elsewhere:**
- `Lfys64` collapses the spatial y-dimension — it's a structural layer; dropout there can discard spatial information you can't recover later.
- Between `Lfx96` and `Lrx96` would break the logical bidirectional pair.
- On the conv/pool front-end — too few parameters to need regularisation.

---

### Fine-tuning from your existing model

If you want to **start from your existing checkpoint** rather than train from scratch, use `--append_index` to graft the new layers on:

```bash
lstmtraining \
  --continue_from output/previous_model.checkpoint \
  --model_output output/mymodel_dropout \
  --traineddata path/to/lang.traineddata \
  --train_listfile train.list \
  --eval_listfile eval.list \
  --append_index 5 \
  --net_spec '[Do0.25 Lfx384 Do0.25 O1c###]' \
  --learning_rate 1e-4
```

`--append_index 5` keeps layers 0–5 (`Input` through `Lrx96`) from the existing model and appends the new spec. The `Lfx384` weights will be re-initialised, but the conv and bidirectional LSTM weights are warm-started — significantly faster convergence than training from scratch.

Q: Which spec would you suggest for a training from scratch with a huge amount of training data? The model will be used for Latin script, but ideally should cover Greek script, too. What advantages or disadvantages do the different options have?

A: Great context. A few key factors shape the recommendation for this scenario:

- **Huge training data** → the model can carry significantly more parameters without overfitting; dropout rates can be lower since the data itself regularises
- **Latin + Greek** → both are left-to-right, share many visual features (especially uppercase), moderate combined charset (~200–500 chars depending on coverage of extended Latin + polytonic Greek)
- **From scratch** → no warm-starting constraints; architecture can be chosen freely

---

## The options

### Option A — Scale up your existing proven spec
```
[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lfx128 Lrx128 Do0.15 Lfx512 Do0.15 O1c###]
```
Direct evolution of your previous model: wider LSTM units, low dropout.

| | |
|---|---|
| ✅ | Architecture already proven in your hands; easy to reason about |
| ✅ | Fast to iterate; well-understood convergence behaviour |
| ✅ | The large `Lfx512` gives strong final-stage sequence modelling |
| ❌ | `Lfx128 + Lrx128` is a manual bidirectional pair — asymmetric (the reverse path has no large aggregating LSTM) |
| ❌ | Single conv layer may underfit visually complex Greek characters (diacritics, polytonic marks) |

---

### Option B — Stacked true bidirectional LSTMs
```
[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lbx128 Do0.2 Lbx256 Do0.2 O1c###]
```
Two `Lbx` layers (each internally forward + reverse) replace the asymmetric triple.

| | |
|---|---|
| ✅ | Fully symmetric bidirectional context at every stage — important for scripts where letter shapes depend heavily on neighbours |
| ✅ | Cleaner, more principled architecture |
| ✅ | `Lbx256` gives 512 total units of output (256 forward + 256 reverse), comparable capacity to `Lfx512` but with richer context |
| ❌ | `Lbx` = 2× parameters of `Lfx` for the same stated unit count — slower training and inference |
| ❌ | No large forward-only aggregation stage; may be slightly weaker on very long lines |

---

### Option C — Richer convolutional front-end + bidirectional LSTMs
```
[1,48,0,1 Ct3,3,16 Mp3,3 Ct3,3,64 Lfys64 Lbx128 Do0.2 Lfx512 Do0.2 O1c###]
```
Adds a second conv layer before the LSTM stack.

| | |
|---|---|
| ✅ | Two conv stages extract richer local features — especially valuable for Greek diacritics, accents, and breathings which are small and visually subtle |
| ✅ | Combines the symmetry of `Lbx` with the aggregation power of `Lfx512` |
| ✅ | With huge training data, the deeper conv will actually learn rather than overfit |
| ❌ | Largest model of the three — slowest training, highest memory usage |
| ❌ | More hyperparameters to tune (second conv kernel, depth) |

---

### Option D — Increased input height + scaled summariser
```
[1,64,0,1 Ct3,3,32 Mp3,3 Lfys96 Lbx128 Do0.2 Lfx512 Do0.2 O1c###]
```
Increases input height from 48→64, widens the first conv, and scales the y-summarising LSTM.

| | |
|---|---|
| ✅ | Height 64 gives more vertical resolution — matters for polytonic Greek (stacked diacritics: ᾧ, ᾗ, etc.) |
| ✅ | `Lfys96` (vs 64) handles the taller input better before collapsing to 1-D |
| ✅ | Good balance of front-end and sequence capacity |
| ❌ | Input height must match your training image generation (line normalisation); requires regenerating training data at height 64 if you used 48 before |
| ❌ | Slower than options A/B due to larger input |

---

## Comparison summary

| | Parameters | Training speed | Visual feature richness | Bidirectional symmetry | Greek diacritic handling |
|---|---|---|---|---|---|
| **A** | Medium | Fast | Low | Asymmetric | Adequate |
| **B** | Medium-high | Medium | Low | Full | Adequate |
| **C** | High | Slow | **High** | Partial | **Good** |
| **D** | High | Slow | High | Partial | **Best** |

---

## Recommendation

With a **huge dataset**, **Latin + Greek**, and **training from scratch**, the best choice is **Option C**:

```
[1,48,0,1 Ct3,3,16 Mp3,3 Ct3,3,64 Lfys64 Lbx128 Do0.2 Lfx512 Do0.2 O1c###]
```

The second conv layer pays its cost in training speed but genuinely improves recognition of the visually dense diacritic marks in Greek. The `Lbx128` gives symmetric context which helps with the many Greek letter shapes that look like Latin but are different characters (e.g. `Α/A`, `Β/B`, `Ρ/P` — context is essential for disambiguation). The large `Lfx512` preserves the strong final-stage sequence aggregation from your previous architecture.

Use **Option D** instead if you can afford to regenerate training data at height 64 and have the compute budget — polytonic Greek in particular benefits noticeably from the extra vertical resolution.

For the dropout rate with a large dataset, **`Do0.15`–`Do0.2`** is appropriate — lower than you'd use for a small dataset since the volume of data already provides substantial regularisation.