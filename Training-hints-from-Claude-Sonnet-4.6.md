## Training hints from Claude Sonnet 4.6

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