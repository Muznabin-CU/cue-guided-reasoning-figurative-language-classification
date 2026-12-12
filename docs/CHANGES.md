# Changes from v1 to v2

v1 = `notebooks/01_original_models_A_B_C_D.ipynb` (first prototype).
v2 = `notebooks/02_improved_models_A_B_C_D.ipynb`.

Every change applies to **all four models** equally. No setting was tuned on the test set.

## Results before and after

| Model | v1 Accuracy | v1 Macro-F1 | v2 Accuracy | v2 Macro-F1 |
|---|---|---|---|---|
| A: Text only | 0.650 | 0.601 | 0.934 | 0.933 |
| B: Text + Cue | 0.600 | 0.537 | 0.938 | 0.938 |
| C: Text + Reasoning | 0.615 | 0.580 | 0.922 | 0.922 |
| D: Text + Cue-Guided Reasoning | 0.680 | 0.645 | 0.940 | 0.940 |

v1 numbers are from a CPU run with 100 training and 50 test sentences per class.
v2 numbers are from a CPU run with 600 training and 125 test sentences per class, seed 42.

## 1. Data

| | v1 | v2 | Why |
|---|---|---|---|
| Training sentences per class | 400 (100 in the CPU test run) | 600 | More data was the biggest single gain: Model A alone went from 0.65 to 0.93. |
| Test sentences per class | 100 | 125 | 125 is all of FLUTE's idiom, metaphor and simile test data, so results are less noisy. |

FLUTE stores every figurative sentence twice (once per premise), so after removing duplicates there are
884 idiom, 621 metaphor, 625 simile and 2,212 sarcasm training sentences.

## 2. Training

| | v1 | v2 | Why |
|---|---|---|---|
| Epochs | 3 | 5 | As in thesis Table 4.5. Models were still improving after 3 epochs. |
| Choosing the final model | last epoch | best epoch on a **validation set** (10% of the training data) | Standard practice; the test set is never used for any decision. |
| Padding | every input padded to 256 tokens | each batch padded to its longest input | Same results, much faster. |
| Gradient clipping | none | max norm 1.0 | Standard for BERT fine-tuning; more stable. |
| Seeds | 1 | 3 (42, 43, 44), mean ± std reported | So that differences between models are not down to luck. |

## 3. Linguistic cues (Models B and D)

| Cue | v1 | v2 |
|---|---|---|
| Idiom | ~100 hand-written idioms, exact match | **MAGPIE** dictionary (1,756 idioms), lemma match, up to 2 extra words allowed inside the idiom, "someone/one's" treated as wildcards |
| Sarcasm | sentiment contradiction | sentiment contradiction **+ exaggerated praise** (positive word with an intensifier like *so, really, amazing*) |
| Comparison | *like, as…as, as if, as though, resembles, similar to* | same plus *sort of like, than a, the way a* |
| Cue text | long, inconsistent | short, always in the same order: `sentiment clash: yes/no; exaggerated praise: yes/no; comparison: …; idiom: …; figurative word: …` |

Effect on the training data (how often each cue fires for its own class):

| | v1 | v2 |
|---|---|---|
| Idiom cue on idiom sentences | 7% | **88%** (and under 3% on the other classes) |
| Comparison cue on simile sentences | 97% | 97% |

## 4. Reasoning (Models C and D)

| | v1 | v2 | Why |
|---|---|---|---|
| Model | FLAN-T5-base | **FLAN-T5-large** | Base answered "sarcasm" for everything; large is better at instructions. |
| Prompt | one long "explain step by step" question | **three short questions**: real meaning (one sentence), opposite of literal (yes/no), type (one of four) | Small models answer short, specific questions much better. |
| Repetition | not blocked: outputs repeated the sentence 5–6 times | `no_repeat_ngram_size=3`, `repetition_penalty=1.3` | v1 reasoning was mostly copies of the input sentence. |
| Cue guidance (D only) | raw cue string pasted into the prompt | plain-English description of the cues that fired, e.g. *"Cues: it contains the known idiom 'at the drop of a hat'."* | With the raw cue string, FLAN-T5 often copied it ("meaning: no") instead of answering. |
| Precision on GPU | float16 | float32 | T5 models can produce NaNs in float16. |

## Limitations (important for the thesis)

1. **The FLAN-T5 reasoning is still weak.** Its "likely type" answer is right for only about 37% of test sentences,
   with or without cues. The cue-guided prompt does **not** make the reasoning itself more accurate yet.
   Model D's small lead comes from the combination of cues and reasoning in the classifier input, not from better reasoning.
2. **Differences between A, B and D are small.** 0.934 vs 0.938 vs 0.940 is 2–3 sentences out of 500, from a single seed.
   Report the 3-seed mean ± std from the notebook. If the standard deviations overlap, say that the models perform similarly.
3. **The idiom dictionary carries much of the cue signal.** The six cue flags alone (logistic regression, no BERT) reach 0.81 accuracy.
4. FLUTE sentences were written for an entailment task, and sarcasm is taken only from *Contradiction* pairs. **[GUESS]**

## Suggested next steps

1. Few-shot prompts for FLAN-T5 (one definition and one training example per class).
2. Score the four type labels by likelihood instead of generating text (removes "unknown" answers, gives a confidence).
3. `REASONER_NAME = "google/flan-t5-xl"` on Colab (still FLAN-T5, much stronger).
4. Fine-tune FLAN-T5 on FLUTE's human-written training explanations, using cross-fitting so that training-set reasoning
   comes from a model that never saw those sentences.
5. Try `CLASSIFIER_NAME = "roberta-base"`.
