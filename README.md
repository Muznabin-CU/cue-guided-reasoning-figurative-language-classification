# Thesis: Cue-Guided Reasoning Framework for Figurative Language Classification

Code and results for four models that classify English sentences as **sarcasm, metaphor, idiom or simile**,
trained and tested on the [FLUTE](https://github.com/tuhinjubcse/model-in-the-loop-fig-lang) dataset.

| Model | Input to the BERT classifier | Role |
|---|---|---|
| **A** | Text only | Baseline |
| **B** | Text + linguistic cues | Baseline (cue-based) |
| **C** | Text + reasoning from FLAN-T5 (unguided) | Baseline (reasoning-based) |
| **D** | Text + cues + **cue-guided** reasoning from FLAN-T5 | **Proposed model** |

All four models use the same data, the same training settings and the same random seeds.
The only difference is the input.

## Results (v2)

Test set: 500 FLUTE gold test sentences (125 per class). Classifier: `bert-base-uncased`, seed 42.

| Model | Accuracy | Macro-F1 | F1 sarcasm | F1 metaphor | F1 idiom | F1 simile |
|---|---|---|---|---|---|---|
| A: Text only | 0.934 | 0.933 | 0.980 | 0.913 | 0.879 | 0.961 |
| B: Text + Cue | 0.938 | 0.938 | 0.976 | 0.913 | 0.893 | 0.969 |
| C: Text + Reasoning | 0.922 | 0.922 | 0.980 | 0.888 | 0.857 | 0.961 |
| **D: Text + Cue-Guided Reasoning** | **0.940** | **0.940** | 0.968 | **0.918** | **0.908** | 0.965 |

> **Read with care:** these numbers come from **one** random seed. On 500 test sentences, one sentence is 0.002,
> so A, B and D differ by only 1–3 sentences. Run the notebook with `SEEDS = [42, 43, 44]` (the default)
> and report the mean ± standard deviation before drawing conclusions. See `docs/CHANGES.md`, "Limitations".

The first prototype (v1, 100 training sentences per class, 3 epochs) scored 0.60–0.68; see `results/v1_original_quick_run/`.

## How to run

1. Open `notebooks/02_improved_models_A_B_C_D.ipynb` in Google Colab
   (*File → Open notebook → GitHub*, or upload the file).
2. *Runtime → Change runtime type → **T4 GPU***.
3. *Runtime → Run all*. It takes about 45–60 minutes. FLUTE and the MAGPIE idiom dictionary download automatically.
4. Save the `outputs/` folder with the last two cells (zip download or Google Drive).

Settings such as the sample sizes, seeds, classifier (`bert-base-uncased` / `roberta-base`) and reasoning model
(`google/flan-t5-large` / `google/flan-t5-xl`) are in **Step 2** of the notebook.

## Repository layout

```
notebooks/
  01_original_models_A_B_C_D.ipynb   first prototype (v1)
  02_improved_models_A_B_C_D.ipynb   current version (v2), run this one
results/
  v1_original_quick_run/             v1 results: table, chart, confusion matrices, predictions
  v2_improved/                       v2 results: table (with per-class F1), chart, cues and reasoning for every test sentence
docs/
  CHANGES.md                         what changed from v1 to v2 and why, plus limitations
requirements.txt                     libraries for running outside Colab
```

## Data and resources

* **FLUTE**: Chakrabarty et al. (2022), *FLUTE: Figurative Language Understanding through Textual Explanations*.
* **MAGPIE** idiom dictionary: Haagsma et al. (2020), *MAGPIE: A Large Corpus of Potentially Idiomatic Expressions*.
* **VADER** sentiment lexicon: Hutto & Gilbert (2014).
* Models: `bert-base-uncased`, `google/flan-t5-large` (Hugging Face).

The datasets are not stored in this repository; the notebook downloads them from their original sources.
